---
title: Uncovering Hidden TCP Throttling in the Linux Kernel
link: https://www.cdn77.com/blog/debugging-nginx-linux-contribution
source: hnrss-org
published: 2026-11-30T13:15:32Z
updated: 2026-11-30T13:15:32Z
first_seen: 2026-12-01T03:02:15.347658538Z
authors:
- josefinaspidlen
content: extracted
html: 2026-11-30-uncovering-hidden-tcp-throttling-in-the-linux-kernel.html
remote_preview:
  url: https://images.prismic.io/cdn77-blog/sKgtw9P7RKYTqoid_CDN77-download-speed-graph_miniatura_4.jpg?auto=format,compress&rect=0,53,2048,1072&w=1200&h=628
---

**Disclaimer: No AI was used for writing this blog. Enjoy a humanly engineered piece.**

One day, a customer was complaining about slow download speeds from one of our edge servers. Since the internet is full of unpredictability, complaints like that occasionally happen, but this time, there were no error codes. We couldn't reproduce the issue. The only thing we could see was lower traffic on the network interface. The strangest part was that it happened randomly, recovered on its own, and it didn't affect all clients connected to that server.

CDNs are usually built in a multi-layer setup. When a client requests content, the closest edge node serves it from its cache. If the content isn't there, the edge fetches it from an upper layer. The request can travel further up until it reaches a shield node, which finally fetches the content from the customer's origin. At CDN77, all these layers run heavily modified nginx. As we would eventually discover, nginx was an important part of this story.

![](https://images.prismic.io/cdn77-blog/FW32k7i6AZRBxaCn_nginx-cdn.png?auto=format%2Ccompress&width=3840)

Here's what we could see internally about the complaint: The download speed would collapse for certain connections, stay low for hours, and then recover without anyone touching anything. In one instance, it dropped just before 3 a.m., stayed flat for five hours, and returned to normal around 8 a.m. Nothing told us why.

![](https://images.prismic.io/cdn77-blog/dcGgHIhMioygXBQU_CDN77-download-speed-graph.jpg?auto=format%2Ccompress&width=3840)

So we started with the usual suspects: Maybe it was an ISP, peering, or transit issue; some network problem outside our infrastructure. Maybe one of the kernel's TCP settings was misconfigured - the well-known **tcp\_rmem**, **tcp\_wmem**, or **tcp\_mem**. Or perhaps something in the nginx configuration, like proxy buffering. We also considered disk I/O stalling the cache, CPU or memory saturation, something hidden in the kernel logs, or a particular kernel version.

All reasonable possibilities. And every one of them led to a dead end. Over time, the issue appeared in multiple regions, ruling out a specific ISP or network path. The sysctl settings and nginx configuration were identical to those on healthy neighboring servers. So were the nginx and kernel versions. CPU utilization, memory usage, and kernel logs showed no discrepancies either.

But we noticed something interesting: **The issue only appeared on HTTP cache misses**. So, when the bug was happening and actively throttling, we launched a **curl** command on that server to test the download speed. But it was working; only nginx downloaded it slowly. We also noticed that rebooting the server fixed the issue for quite some time. Until, of course, it happened again. At this point, we had a pretty strange combination of symptoms. The problem was:

- Dynamic,
- Self-healing,
- Affected only nginx processes,
- Appeared on cache-miss connections.

Static config reviews weren't getting us anywhere. We needed to see what was actually happening.

### Going further down the rabbit hole

Since only nginx seemed to be affected, we were suspicious of userspace. Maybe nginx was delaying its read syscalls. Maybe it wasn't reading enough bytes per call. We were even desperate enough to suspect that **epoll** itself was broken. We hooked into the entry and exit points of the **read** and **epoll** related syscalls, capturing function arguments, return codes, and syscall durations. If nginx was spending too much time waiting, or doing something strange while reading data, we should have been able to see it. But the experiments showed no anomalies whatsoever. Nginx wasn't delaying its read syscalls. It was issuing them as fast as possible. Was it reading too few bytes? No. It was reading everything available until it hit **EAGAIN**, exactly as expected.

So userspace probably wasn't the culprit.

Time to look into the kernel.

What if... the bug was in the kernel?

We hooked a kprobe into **tcp\_rcv\_established** using **bpftrace** and started printing fields from **struct tcp\_sock** that could plausibly explain a throughput collapse. Fields like **rcv\_ssthresh**, the advertised maximum segment size, the send congestion window, **app\_limited**, the receive window, etc. (Note: The receive window was our main suspect.)

```
struct tcp_sock {
...
    u32    window_clamp;   /* Maximal window to advertise */
    u32    rcv_ssthresh;    /* Current window clamp */
...
    u16    advmss;          /* Advertised MSS */
    u32    snd_cwnd;        /* Sending congestion window */
...
    u32    app_limited;     /* limited until "delivered" reaches this val */
...
    u32    rcv_wnd;         /* Current receiver window */
...
};
```

And finally, we started seeing a pattern. The value of **rcv\_ssthresh** was tiny. **Exactly four times the advertised maximum segment size**. And that value is only ever written by **tcp\_adjust\_rcv\_ssthresh()**. In our case, the only viable path leading to that function was through **tcp\_grow\_window()**, but only when **tcp\_under\_memory\_pressure()** returned true.

```
/* Check #1 */
if (!tcp_under_memory_pressure(sk)) {
    unsigned int truesize = truesize_adjust(adjust, skb);
    int incr;

    /* Check #2. Increase window, if skb with such overhead
     * will fit to rcvbuf in future.
     */
    if (tcp_win_from_space(sk, truesize) <= skb->len)
        incr = 2 * tp->advmss;
    else
        incr = __tcp_grow_window(sk, skb, truesize);

    if (incr) {
        incr = max_t(int, incr, 2 * skb->len);
        tp->rcv_ssthresh += min(room, incr);
        inet_csk(sk)->icsk_ack.quick |= 1;
    }
} else {
    /* Under pressure:
     * Adjust rcv_ssthresh according to reserved mem
     */
    tcp_adjust_rcv_ssthresh(sk);
}
```

But that was suspicious. Earlier in our debugging, we'd checked the SNMP counters and they reported zero memory pressure, none whatsoever. And yet, **tcp\_under\_memory\_pressure()** was returning true. Something didn't add up.

```
$ nstat -z | grep Pressure
TcpExtTCPMemoryPressures        0                  0.0
TcpExtTCPMemoryPressuresChrono  0                  0.0
```

## Finding the hidden rabbit

It turns out that the TCP variant of the memory pressure check is implemented differently from others. **Besides checking global TCP memory pressure, it also checks whether the socket's cgroup is under memory pressure**. This additional check happens when the cgroup memory controller is loaded, which it is by default on most distributions.

```
/* optimized version of sk_under_memory_pressure() for TCP sockets */
static inline bool tcp_under_memory_pressure(const struct sock *sk)
{
    if (mem_cgroup_sockets_enabled && sk->sk_memcg &&
        mem_cgroup_under_socket_pressure(sk->sk_memcg))
        return true;

    return READ_ONCE(tcp_memory_pressure);
}
```

And then it clicked. It was the cgroup memory controller all along. We launch nginx as a systemd service, and systemd places each service into its own cgroup and sets default controllers, like the already mentioned memory controller. The memory controller helps you set limits for the maximum memory consumption of a service, which we are actually not using. It's the well-known **memory.high, memory.max**, etc. But the memory controller has an undocumented feature, which activates when the controller is only loaded.

The next diagram summarises what was happening. There's a flag which is set per cgroup, not per socket. So one reclaim shortfall throttles every connection nginx owns. When there's memory pressure inside a cgroup, reclaim falls short, and it sets a pressure flag on the **memcg**, which is a cgroup-wide option that shrinks every socket buffer, basically collapsing all the throughput. Once the pressure clears, it gets back to the normal state.

![](https://images.prismic.io/cdn77-blog/SqwYTW-C42md-9Mr_nginx-issue.png?auto=format%2Ccompress&width=3840)

The pressure is raised through the **vmpressure()** function, which returns immediately for the root cgroup. So it only does anything for non-root cgroups. If the level rises above low, it writes **jiffies + HZ** into the memcg socket pressure, and every socket in that cgroup is throttled for at least one second.

```
void vmpressure(gfp_t gfp, struct mem_cgroup *memcg, bool tree,
        unsigned long scanned, unsigned long reclaimed)
{
    ...
    if (!memcg || mem_cgroup_is_root(memcg))
        return;

    ...

    if (level > VMPRESSURE_LOW) {
        ...
        WRITE_ONCE(memcg->socket_pressure, jiffies + HZ);
    }
    ...
}
```

You might be asking, what actually raised that pressure?

Memory reclaim reports how many pages it scanned and how many it managed to free per cgroup. Once roughly two megabytes' worth of pages have been scanned, the kernel turns that into a ratio. If it freed less than about 40% of what it walked, that counts as memory pressure, and every socket in the cgroup gets throttled for that one second. **What's NOT in the formula is how much free memory the machine has**. It's purely a measure of reclaim efficiency over a tiny two-megabyte window. So a cache-heavy server where reclaim keeps walking pages fails constantly, even though it has hundreds of gigabytes of free RAM. The two-megabyte window was a hardcoded constant in the kernel version we were debugging, with a TODO: in the kernel asking it to scale with the machine size.

```
/*
* TODO: Make the window size depend on machine size, as we do for vmstat
* thresholds. Currently we set it to 512 pages (2MB for 4KB pages).
*/
static const unsigned long vmpressure_win = SWAP_CLUSTER_MAX * 16;
```

## Patching the rabbit hole

So, our temporary fix. Remember that **vmpressure()** returns immediately for the root cgroup? We moved the nginx processes into the root cgroup. No more socket pressure from a reclaim shortfall on a few pages. Also no out-of-memory kills. So even the throttling wasn't justified.

```
void vmpressure(gfp_t gfp, struct mem_cgroup *memcg, bool tree,
        unsigned long scanned, unsigned long reclaimed)
{
    ...
    if (!memcg || mem_cgroup_is_root(memcg))
        return;

    ...

    if (level > VMPRESSURE_LOW) {
        ...
        WRITE_ONCE(memcg->socket_pressure, jiffies + HZ);
    }
    ...
}
```

We reported this upstream, because at the time there was no way to even observe this pressure, no counter for it anywhere. With help from the Linux memory subsystem maintainers, we contributed a patch. **Since Linux 6.19, there's a new counter in the memory.events file for sockets throttled by this mechanism.**

```
$ cat /sys/fs/cgroup/**/memory.events
...
sock_throttled 0
```

**P.S. The added counter is nice, but we'll share a proper fix. Stay tuned.**
