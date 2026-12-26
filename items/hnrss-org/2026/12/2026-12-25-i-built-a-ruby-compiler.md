---
title: I Built a Ruby Compiler
link: https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/
source: hnrss-org
published: 2026-12-25T20:05:39Z
updated: 2026-12-25T20:05:39Z
first_seen: 2026-12-26T02:35:40.767901197Z
authors:
- azhenley
content: extracted
html: 2026-12-25-i-built-a-ruby-compiler.html
---

Dec 25, 2026 · 1364 words · 7 minute read

***TL;DR:** For 6 years, I, along with many [contributors](https://natalie-lang.org/contributors), worked on [Natalie](https://natalie-lang.org/), an ahead-of-time Ruby compiler. Progress was slow, but fun, until Claude happened. Then I got my mojo back and set [GPT-6](https://en.wikipedia.org/wiki/GPT-6) to the task, rewrote it in Rust, and improved compatibility and performance. Now Natalie is nearing something I’d consider using to ship software.*

**No AI** was used to write these words. They’re my own. :-)

It’s been more than four years since I last talked about Natalie here: [I Built a Ruby Compiler](https://mpov.timmorgan.org/i-built-a-ruby-compiler). That’s crazy! It’s the project I just keep coming back to.

## A Brief History

In late 2019, I started Natalie as a “for fun” project. At some point I remember [watching Andreas Kling](https://www.youtube.com/@awesomekling) build SerenityOS and was inspired – you don’t need a better reason to create something. I fielded many questions from the HN crowd and people in the Ruby community, at conferences, weird looks, derisive questions. I kept going anyway. [justforfunnoreally.dev](https://justforfunnoreally.dev/) was born out of that frustration. (Which reminds me, I need to update the site for modern times – its manifesto is no less true today than it was back then, but it could use some updating.)

Inspired by Andreas, I recorded some of my coding sessions and uploaded them to [my YouTube channel](https://www.youtube.com/@TimMorgan). I had a feeling my grandkids might want to know what programming was like in the 2020s – little did I know that it wouldn’t take a full generation to vastly alter the landscape!

Many people dropped in… CompSci students, language experts, hackers. Natalie has close to 50 contributors! It’s the most collaborative project I’ve ever built. ❤️ I made many friends along the way, and if that were all, it would still be worth it.

From 2019 to 2025, Natalie was my main spare-time project. It’s what I hacked on while casually watching TV, or sitting with my morning coffee. I thought *this is it*. I’m coding for fun, and no one can take this away from me.

But, as with many other hackers, Claude stole that obsession from me.

## Claudepocalypse

[James Randall](https://www.jamesdrandall.com/posts/the_thing_i_loved_has_changed/) wrote about this feeling more eloquently than I can, so I’ll be brief. We started using Claude at my day job late in 2025 and it gave me an existential panic attack. My superpower has always been persistence and excellent debugging skills and understanding *more* of the stack than many care to – but now Claude can do it faster and more thoroughly. I started to feel like a relic of the past.

I took a break from Natalie for most of 2026 and focused on my photography hobby instead.

## Driving vs Flying

I have never traveled outside of the United States. I find that the states offer enough variety (for me), and my wife and I still want to visit all 50. The journeys are part of the experience, and we can drive for most, seeing lots of little things along the way.

It was that way with Natalie for many years – I was happy with progress made, going slow, and seeing all the little things. I learned how to write a garbage collector. I learned how to make a hash map data structure. I [learned](https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/i-built-a-ruby-parser/) how to make a Pratt parser. And so much more.

But at my day job, we started going faster and farther. It’s like flying to every destination. *I got to see Europe, metaphorically.* And I realized there is fun to be had in larger trips, getting more software written at a time. Shipping more features per day.

I still miss the old days, of course. I remember an old programmer once telling me about how good he used to be at writing assembly language, and that he missed it. I appreciated his story, but I didn’t understand it until recently. This is *my assembly story* – I can tell my grandkids I used to write code by hand. :-) But like him, I can also appreciate that those days are long gone, and this new way is objectively *better* if our goal is to ship software that people use.

## The Rewrite

I took a brief side quest, which you can read about here: [I Built a Ruby Interpreter](https://mpov.timmorgan.org/i-built-a-ruby-interpreter). That was fun and instructive. But it was a separate project because I held up the Natalie codebase as something beautiful, and I didn’t want to contaminate it with AI.

Then, I was talking with a friend one day recently, and he asked me if anyone will still be using Ruby in a few years. I said, “I’m not sure; I think Ruby will have to adapt.” Then he asked about my Ruby compiler, and why not release it?

Something in me clicked: *No one cares about the painstakingly hand-written code in Natalie if no one is using it.*

I went home that day and tasked Codex – I like the GPT models better than Claude – with rewriting the project in Rust. I wanted to see all the places where my C++ code was doing unsafe/undefined stuff. It turns out my C++ code is not the city on a hill I romanticized it as. GPT-6 fixed *numerous* bugs, both in correctness and in performance, and **made the project objectively better in every way.**

(Writing that last sentence is hard, but I have to get over my ego if I want to have a place in this industry.)

And today Natalie is an ahead-of-time Ruby compiler that can load RubyGems, Bundler, Rack, Sinatra, ActiveSupport, Nokogiri, and many other gems. And the list is growing.

I even briefly compiled the [Natalie website](https://natalie-lang.org) into an executable and deployed it, which was really really cool, but I had second thoughts last-minute and switched it to CRuby in case Natalie has any RCE vulnerabilities. I need to get my hands on an open-weights LLM that is good at security hacking, because the OpenAI and Anthropic models refuse to help me with that. *Shakes fist!*

## Ruby’s Future

**Ruby is a dynamic language, but it can also be AOT compiled.** For things like runtime `eval` and dynamic `require`, there are solutions. Natalie provides [gem patches](https://github.com/natalie-lang/gem-patches) for common gems.

A compiled Natalie program starts faster than CRuby. It also runs faster than CRuby+YJIT in some CPU-intensive, multi-threaded workloads, because Natalie has true OS-level threads without a global interpreter lock.

| Workload                                                                                 | Threads | CRuby    | CRuby + YJIT | Natalie    |
| ---------------------------------------------------------------------------------------- | ------- | -------- | ------------ | ---------- |
| [Hello world](https://mpov.timmorgan.org/benchmarks/natalie/hello.rb)                   | 1       | 37.8 ms  | 38.0 ms      | **5.9 ms** |
| [Count primes below 2 million](https://mpov.timmorgan.org/benchmarks/natalie/primes.rb) | 1       | 2,466 ms | **341 ms**   | 824 ms     |
| Count primes below 2 million                                                             | 12      | 2,517 ms | 357 ms       | **119 ms** |
| [Recursive fib(30) × 24](https://mpov.timmorgan.org/benchmarks/natalie/fib.rb)          | 1       | 1,438 ms | **212 ms**   | 2,870 ms   |
| Recursive fib(30) × 24                                                                   | 12      | 1,443 ms | **227 ms**   | 1,525 ms   |

*AMD Ryzen 9 5900X (12 cores), Linux, CRuby 4.0.10.*

*I’m leaving that recursive fib counterexample in there to show that we still have work to do – every compiled method invocation gets a unique return target, and all 12 threads are fighting to increment [the same atomic counter](https://github.com/natalie-lang/natalie/issues/3072), but we can fix that too!*

The runtime has the potential to be faster in single-threaded execution, too.

And the deployment story is pretty nifty – compile your Ruby application into a binary, and ship it in a container without the Ruby runtime.

There are still many bugs and plenty of performance gains to be had, and compilation takes longer than I’d like. We can get there.

As I write this, Ruby 4.1.0 has just been [released](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/), which includes many performance improvements and new features! I have hope that the community will continue to invest in Ruby for years to come.

I want Ruby to be used for a long time because it’s still the most readable programming language ever invented. If Natalie can inspire some new exploration, then I will feel good about my part.

## What’s Next

If you read this far, thank you! You probably know me personally. Hi friend!

Life is good. Even with all the changes, I’m still [building castles in the air](https://softwarequotes.com/quote/the-programmer--like-the-poet--works-only-slightly). I’ll keep hacking on Natalie because it makes me happy.

If you’re inspired, I’d love the company – find me on X at [x.com/timmrgn](https://x.com/timmrgn). Reach out!
