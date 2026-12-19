---
title: What code looks like when you're blind
link: https://quin.fyi/posts/what-code-looks-like.html
source: lobste-rs
published: 2026-12-18T23:15:58Z
updated: 2026-12-18T23:15:58Z
first_seen: 2026-12-19T14:33:10.559674040Z
authors:
- quin.fyi by Quin
labels:
- a11y
summary: Comments
content: extracted
html: 2026-12-18-what-code-looks-like-when-you-re-blind.html
---

Someone on Lobsters [suggested I write a post about my programming setup](https://lobste.rs/c/guyvsu), in the thread about how I [rewrote Paperback in Rust](https://quin.fyi/posts/paperback-rust.html). I'm completely blind, and I suspect they were expecting something a little more interesting than Notepad2 and a command prompt.

I got as far as explaining how I have my screen reader configured before it occurred to me that I'd spent a fair bit of time thinking about what code sounds like and very little thinking about what it looks like. Which is a shame, because it turns out I have some fairly strong opinions about what it looks like for someone who's never seen a line of it.

## What I hear

Here's a line of C++ from that post.

```
data->doc = doc.get();
```

On Windows I use [NVDA](https://www.nvaccess.org/) with a speech synthesizer called Eloquence, at about 910 words a minute and a pitch of 55, a little lower than most people seem to like it. On the Mac I use VoiceOver with Alex at God knows what rate, but it sounds about the same to me.

NVDA has a setting for how much punctuation you want it to read. You can also go in and change the level at which it'll read an individual symbol, and what it'll say when it encounters one. This is the part where I suspect a few of the blind programmers reading this are going to think I'm nuts. I have mine set to "some", with one concession to the fact that I write software for a living. I've told it to read braces.

Take the `get()` in that line of C++. I know `doc` is a `std::unique_ptr`, I know `get` is a method, and I've called the damn thing often enough that I don't need to hear "left paren right paren" to know how to spell it. My brain fills in the punctuation automagically as I'm reading. If I want to find out what I actually typed, which occasionally bears some resemblance to what I meant to type, I can arrow through it a character at a time.

## Hearing indentation

There's one bit of formatting I do want to hear, and I want to hear it on pretty much every line. Take this extremely useful Rust program that prints the even numbers from 0 through 8.

```
fn main() {
    for i in 0..10 {
        if i % 2 == 0 {
            println!("{i}");
        }
    }
}
```

As I arrow down through that, NVDA reads each line and plays a tone whose pitch depends on how far indented the line is. The `println!` gets the highest pitch, and the closing braces walk back down through the same pitches I heard on the way up. The tone plays *while* NVDA's speaking the line, which is a fairly important detail if you'd like this to sound even remotely pleasant.

A few people asked what all of this actually sounds like, so here's a couple of minutes of me going through an `fmt::Debug` impl in [libhlp](https://github.com/accessware/libhlp), at two different speech rates, and explaining a couple of things along the way:

If the player doesn't work for you, you can [download the recording](https://quin.fyi/audio/what-code-sounds-like.mp3) instead.

## What I see

If I stop and picture `doc.get()` in my head, it's in braille. I do the same thing with math. You can read me an equation over the phone and I'll sit there working it out in braille in my head, despite neither of us having touched a piece of braille in the process.

For the braille nerds among you, it's six-dot braille, mostly English Braille, American Edition (EBAE) and Nemeth, with Unified English Braille (UEB) parentheses, square brackets, and braces. For everyone else, I should probably explain how I managed to need three braille codes to call a function that takes no arguments.

A braille cell has two columns of three dots each. Any given dot can be raised or flat, so we have 64 possible combinations to play with, assuming we're feeling generous and counting the one where we haven't bothered to raise any of them. That's a space.

Let's say we'd like to represent the uppercase and lowercase letters of the English alphabet and the digits 0 through 9. That's 62. Throw in the space and we've got one left. I'm going to use it for a semicolon, since I'd like to finish that line of C++ at some point.

Fortunately, nobody put me in charge of designing English braille. In actual English braille, a lowercase `a` is a single dot in the upper left corner of the cell. Put a dot in the bottom right corner of the cell *before* it and you've got a capital `A`. Put a numeric indicator before the lowercase `a` instead and you've got the number 1. The same trick works for `b` through `j`, giving you 2 through 9 and 0.

The numeric indicator puts you in what's called numeric mode, so you only need one of them to write an entire number. `123` is `⠼⠁⠃⠉`, or a numeric indicator followed by the letters `abc`. This does raise the slightly inconvenient question of how you're supposed to write `1abc`. The answer is `⠼⠁⠰⠁⠃⠉`. That extra `⠰` is a grade 1 indicator, which in this case gets us back out of numeric mode. (EBAE calls the same cell a letter sign.) You don't need one to write `1xyz`, since we've conveniently run out of digits by the time we get to `x`.

Nemeth, a braille code for mathematics and science, uses the same basic patterns for its digits, but shifted down a row. These are generally referred to as dropped numbers. So where a 1 in UEB is dot 1, a 1 in Nemeth is dot 2, which also happens to be a comma in literary braille. Context is doing a fair bit of heavy lifting here.

I always picture numbers in code as dropped numbers. The operators are all Nemeth as well. A plus sign is `⠬`, dots 346, a minus sign is `⠤`, dots 36, and an equals sign is `⠨⠅`, dots 46 followed by dots 13. This is all perfectly reasonable so far, given that Nemeth is how I learned math.

Then we get to the brackets.

In EBAE, the old American literary braille code, the opening and closing parentheses are both `⠶`, dots 2356. UEB has distinct opening and closing parentheses, `⠐⠣` and `⠐⠜`. Square brackets are `⠨⠣` and `⠨⠜`, and braces are `⠸⠣` and `⠸⠜`. The first cell tells you what kind of bracket you're dealing with, and the second tells you which direction it's facing.

I quite like that system. Apparently enough to have adopted it independently of most of the rest of UEB.

So if I'm thinking about something as mundane as `array[i + 1]`, the square brackets are UEB, the plus sign is Nemeth, and the 1 is a dropped number. I don't consciously translate any of this, any more than I imagine a sighted programmer has to stop and decide what font to think in.

There's also eight-dot computer braille, which gives you 256 possible combinations and makes it quite easy to have a one-to-one mapping between ASCII characters and braille cells. Given that I spend a good chunk of my waking life writing software, you'd think that'd be what I picture in my head. I suspect the explanation is simply that I learned to read and write braille as a little kid, long before I had any particularly pressing need to represent all 95 printable ASCII characters.

I've spent a fairly ridiculous amount of time lately working on [MathBridge](https://accessware.org/mb), a library that, among other things, translates math into Nemeth and UEB. I have several hundred test cases for the two of them. If somebody opened an issue tomorrow with a sample of the braille I use in my head, the first thing I'd ask them is what the hell they had their translator set to.

## Actually getting some work done

I've used Notepad2 on Windows for about as long as I've been writing code. On the Mac I used TextMate for years and eventually switched to CotEditor. I don't use autocomplete, and as you can probably imagine, I'm not terribly picky about my syntax highlighting.

I use [xplorer²](https://www.zabkat.com/) as my file manager on Windows, and [ripgrep](https://github.com/BurntSushi/ripgrep) to find things. If I wanted to find the function that line of C++ came from, for instance, I'd check out an old copy of Paperback and run

```
rg -n 'main_window::open_document'
```

That gets me a filename and a line number. I open the file in Notepad2, hit Ctrl+G, and type in the line number. To find the call sites, I leave off the class name and search for just the function name.

```
rg -n open_document
```

In the case of `data->doc = doc.get();`, I'd saved a pointer to the document in a tab that was going to stick around until somebody closed it. The `unique_ptr` that owned the document was a local variable, so the document stuck around until the end of `open_document`.

I've given NVDA explicit instructions to read braces to me. It told me, out loud, exactly where the document was going to be freed, and I went ahead and shipped it anyway.
