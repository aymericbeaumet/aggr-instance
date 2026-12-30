---
title: The next wave of software innovation will come from removing layers
link: https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers
source: hnrss-org
published: 2026-12-29T15:33:56Z
updated: 2026-12-29T15:33:56Z
first_seen: 2026-12-30T07:07:45.574221954Z
authors:
- theanonymousone
content: extracted
html: 2026-12-29-the-next-wave-of-software-innovation-will-come-from.html
remote_preview:
  url: https://serce.me/images/removing-layers/stability-preview.png
---

Since the earliest days of programming, we've faced the challenge of creating larger and larger software systems, and the only way we've managed to get this far is by adding layer upon layer of abstraction.

> Any problem in computer science can be solved with another level of indirection.

— David Wheeler

As software systems have grown in complexity, and in the pursuit of making writing software easier and cheaper, the number of abstraction layers has only been increasing. It's no surprise that a popular corollary is mentioned just as often.

> … except for the problem of too many levels of indirection.

Fundamentally, the need to create ever higher levels of abstraction has always been driven by the limitations of our brains. These abstractions have made innovation possible by helping us to wrangle the complexity. With the advent of AI agents, I expect this dynamic to change and the next wave of software innovation to come from removing layers instead. Let me elaborate.

## The abstractions we build

Consider the application below. In just a few lines of code, we've managed to launch an HTTP endpoint that queries a SQL database and returns the total value of all paid orders for a given customer in Kotlin using the popular Spring Boot framework.

```kotlin
@Entity(name = "orders")
data class Order(@Id val id: Long,
                 val customerId: Long,
                 val paid: Boolean,
                 val total: BigDecimal)

interface Orders : JpaRepository<Order, Long> {
  fun findByCustomerIdAndPaidTrue(id: Long): List<Order>
}

@RestController
class OrderController(val orders: Orders) {
  @GetMapping("/total/{id}")
  fun total(@PathVariable id: Long) =
    orders.findByCustomerIdAndPaidTrue(id)
        .sumOf { it.total }
}
```

An engineer (or an agent) that's given the framework can output a usable application very quickly, yet to fully understand what happens when this code executes, they'd need to understand at least the following:

1. How Spring Data JPA parses `findByCustomerIdAndPaidTrue` and derives a query from the method name.
2. How Hibernate, the underlying ORM, translates that query into SQL and maps the resulting rows back to objects.
3. How Spring MVC interprets the annotations to route HTTP requests and serialise the return values into HTTP responses.

Yet the layers of abstraction don't stop there. We can zoom in on the HTTP protocol and the underlying network communication, the JVM and the way it (JIT)compiles the bytecode produced by the Kotlin compiler, which system calls the app makes to do IO and how it interacts with the operating system.

Then there is a whole separate database world, from the way the SQL query is executed through JDBC to how the database's query optimiser chooses an execution plan, which can be traced all the way down to the individual disk reads it'll perform.

The "Nebraska" tower of abstractions

Abstractions do more than reduce the amount of code that needs to be written. They also provide a consistent interface to different underlying implementations, making it possible to use the same code to interface with all of them.

That's especially valuable as it removes the need to learn a new set of APIs when learning a new technology. For example, the Spring app above can run on multiple operating systems, use many different databases, and even have its HTTP server swapped out without changing the application code.

Yet, abstractions don't come for free as they naturally hide a lot of the information and are rarely perfectly tailored to one's precise needs.

## The abstractions we can now remove

Each level of abstraction comes with a trade-off, and only some trade-offs are worth accepting. A layer of abstraction can not only hurt performance but also hide a number of capabilities, as it often provides a common interface to multiple underlying implementations, reducing that interface to the lowest common denominator. In the Spring example above, using a generic ORM can hide features specific to a particular database, and using a cross-platform runtime can limit our access to OS-specific APIs.

Avoiding the abstractions and (re)building the applications from the lower-level primitives to tailor them to the usecase is nothing new. Exceptional engineers have been able to do it for a long time, producing exceptional products. However, the cost of building a typical project this way would also be exceptionally high.

Today with AI agents, the balance of this previously stable trade-off is changing quite rapidly. Where previously it made pragmatic sense to use a higher-level abstraction, AI now allows us to skip it or build an alternative, tailored, abstraction very cheaply.

We're already starting to see some abstractions used less and less. For a while now, engineers have been replacing large third-party libraries with much smaller pieces of code tailored to the project's needs, and examples like [this one from Redis](https://github.com/redis/redis/pull/14661) are pretty much commonplace. But now there is an increasing number of stories out there of entire runtime layers being removed – GitHub [migrated Copilot runtime from Node to Rust](https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/), then Discord went down a similar path with [Project Phoenix](https://x.com/discord/status/2131136827193229591), and even Bazel has announced plans to [gradually move from Java to Rust](https://github.com/bazelbuild/bazel/issues/32824).

Even more interestingly, [Amazon engineers](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) built cryptographic primitives directly in assembly while formally proving their correctness, which made some optimisations possible that would be incredibly hard to implement otherwise.

## What's next

In 2027, I do expect to see even more established projects start reconsidering the layers of abstraction they've been accumulating over the years, and the rising cost of compute might further accelerate this movement.

It's still unclear to me, though, how far down the abstraction stack most applications will go. While many applications could benefit from replacing heavy third-party libraries with much smaller snippets of code or even replacing an entire runtime, it's unlikely that many would gain much from going all the way down to assembly or running on a custom OS – the further down the stack we go, the more generic the established abstractions become.

Those that can benefit, however, will push the boundaries of what's possible. And now that the trade-offs have changed, that's where I expect the next wave of software innovation to come from.

## Discuss on

- [Lobsters](https://lobste.rs/s/ohjgm2/next_wave_software_innovation_will_come)

## Subscribe

If you liked this post, consider subscribing – I'll be sending an email every time I publish a new post, or [sharing it on Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fserce.me%2Fposts%2F2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers&t=The%20next%20wave%20of%20software%20innovation%20will%20come%20from%20removing%20layers).

Or, subscribe with [RSS](https://serce.me/feed.xml).
