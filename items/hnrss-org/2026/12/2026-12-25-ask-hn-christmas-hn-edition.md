---
title: 'Ask HN: Christmas HN Edition?'
link: https://news.ycombinator.com/item?id=51050983
source: hnrss-org
published: 2026-12-25T16:21:43Z
updated: 2026-12-25T16:21:43Z
first_seen: 2026-12-25T22:08:52.996267505Z
authors:
- hmokiguess
summary: 'I noticed the numbers on HN are alternating red and green, is it just me? Love these Easter eggs. Wishing all much joy and love today, may you also appreciate life for the little things. Comments URL: https://news.ycombinator.com/item?id=51050983 Points: 121 # Comments: 49'
content: extracted
html: 2026-12-25-ask-hn-christmas-hn-edition.html
---

![](https://news.ycombinator.com/s.gif)

I love the fact that they change the colors when Christmas actually starts, rather than beforehand like many other commercial entities. Thank you HN team!

![](https://news.ycombinator.com/s.gif)

In the UK we have Halloween in October, then Bonfire Night in November (whether we're celebrating that Guy Fawkes tried to blow up the houses of parliment, or that he was caught and unsuccessful I've always been a little hazy on) and only after that do we start on Christmas stuff.

Moving outside the UK the progression was much more direct. The local shops had a lot of halloween plastic-tat and then immediately switched to selling fairy-lights, santa-stuff, and other Christmas rubbish.

I genuinely miss Bonfire night (which is traditionally celebrated with large firework displays, and children begging for cash donations for their effigies, which are then burned on large bonfires). I guess they became a little more known after "V For Vendetta", but due to the nature of the occasion it is a uniquely British celebration:

[https://en.wikipedia.org/wiki/Guy_Fawkes_Night](https://en.wikipedia.org/wiki/Guy_Fawkes_Night)

![](https://news.ycombinator.com/s.gif)

*whether we're celebrating that Guy Fawkes tried to blow up the houses of parliment, or that he was caught and unsuccessful I've always been a little hazy on*

The fact that Guy is ceremonially burned suggests that his efforts were not appreciated. (That said, I think the attempt to assassinate the King may have been more of a concern than the attempted destruction of the Houses of Parliament.)

![](https://news.ycombinator.com/s.gif)

On the one hand I agree with your assessment, on the other hand the Brits really do have a soft-spot for the underdog.

The whole religious aspect to the plot, and the related politics, is essentially abstract to us these days, so I do think there's a bit of celebration of the audacity of the plan .. of course that's easy to say now, since it failed.

![](https://news.ycombinator.com/s.gif)

In the US we used to go from Halloween to Thanksgiving (near the end of November) to Christmas, but Thanksgiving has been disappearing with Christmas stuff appearing earlier and earlier.

![](https://news.ycombinator.com/s.gif)

Always nice to see a name I recognise here.

I do feel exactly the same. For rather obvious reasons they don't celebrate this in Ireland and so my kids are not getting this growing up. Need to see if I can take them to Scotland one year to experience it.

![](https://news.ycombinator.com/s.gif)

In Australia, we learnt about Guy Fawkes as kids (many years ago, so it may have changed), but we never celebrated it.

![](https://news.ycombinator.com/s.gif)

Seems to be less of a thing every year tbh :(

![](https://news.ycombinator.com/s.gif)

That's a shame. I remember being a kid an wheeling out "A Guy" in wheelbarrow, before hoiking it into the bonfire.

I know that a lot of local councils try to organize big displays every year, although recently budgets have been cut. I always had the best time when one of my uncles would drive us to the race-track and we'd see official fireworks, and then light our own.. I have vivid childhood memories of six+ kids in the back of a van, trying to hold onto something as it sped around, and thermos flasks of hot tomato soup.

![](https://news.ycombinator.com/s.gif)

This happens every year on HN :) Merry Christmas!

![](https://news.ycombinator.com/s.gif)

Yup! This has been Christmas event for a great many years. But it's subtle enough that people may not have noticed.

![](https://news.ycombinator.com/s.gif)

I'm slightly red-green color deficient, so I don't think I would have noticed this in a million years. I'm glad they called attention to it!

![](https://news.ycombinator.com/s.gif)

You are new here. Oh well I remember my newbie posts. Fond memories, it is 14 years on HN now for me.

![](https://news.ycombinator.com/s.gif)

```
    ;;; An R4RS Christmas

    (define tannenbaum
      '(;                                                                                                                                                                                                                                                                       
          (@)
          (*)
         (***)
        (**O**)
       (*******)
      (******o**)
           !
         (< >)
                 ))
    
    (define (items-width items)
      (if (null? items)
          0
          (+ (string-length (symbol->string (car items)))
             (if (null? (cdr items))
                 0
                 (+ 1 (items-width (cdr items)))))))
    
    (define (row-width row)
      (if (pair? row)
          (+ 2 (items-width row)) ; Include the parentheses                                                                                                                                                                                                                     
          (string-length (symbol->string row))))
    
    (define (widest-row rows)
      (if (null? rows)
          0
          (max (row-width (car rows))
               (widest-row (cdr rows)))))
    
    (define (print-spaces count)
      (if (> count 0)
          (begin
            (display " ")
            (print-spaces (- count 1)))))
    
    (define (print-items items)
      (if (not (null? items))
          (begin
            (display (symbol->string (car items)))
            (if (not (null? (cdr items)))
                (display " "))
            (print-items (cdr items)))))

    (define (print-row row)
      (if (pair? row)
          (begin
            (display "(")
            (print-items row)
            (display ")"))
          (display (symbol->string row))))
    
    (define (print-tannenbaum rows)
      (newline)
      (newline)
      (let ((width (widest-row rows)))
        (let loop ((remaining rows))
          (if (not (null? remaining))
              (let ((row (car remaining)))
                (print-spaces
                 (quotient (- width (row-width row)) 2))
                (print-row row)
                (newline)
                (loop (cdr remaining)))))))
    
    (print-tannenbaum tannenbaum)
```

![](https://news.ycombinator.com/s.gif)

My first program was one I entered at Radio Shack on a TRS-80 Model I in the '70s, it printed a Christmas tree using BASIC. My friend had to help me calculate the spacing. I still needed help in 2026, this time from an advanced AI. But I came up with the idea, and coded the tree as a Lisp tree. I'm still a leet ha>\<or :)

![](https://news.ycombinator.com/s.gif)

The black text on the dark red background at the header is a bit hard to read for me, though. I wish they consider changing the text color to white for this.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

It looks so out of place from what I'm used to for the last decade but I think it is better!

![](https://news.ycombinator.com/s.gif)

Much better imho, thank you so much :)

![](https://news.ycombinator.com/s.gif)

It's less legible for me. I think either bright white or black would work better than light grey.

![](https://news.ycombinator.com/s.gif)

Any better now?

![](https://news.ycombinator.com/s.gif)

Yes, thanks.

![](https://news.ycombinator.com/s.gif)

You can change the background colour in your profile settings.

![](https://news.ycombinator.com/s.gif)

For some reason I don’t see that option

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I only have 250 :(

![](https://news.ycombinator.com/s.gif)

Hopefully gave you number 251

![](https://news.ycombinator.com/s.gif)

This is a hilarious setting to karma-lock

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

I wonder who uses such a bright green (the second color) lol

![](https://news.ycombinator.com/s.gif)

It's simply to ensure HN controls what colors are emitted on your screen until proven karma-worthy.

Personally, I mail Paul swatches of my wall colors for approval before I paint.

![](https://news.ycombinator.com/s.gif)

This is for the users own protection. I wouldn't want my grandma to accidentally set alpha=0 on all elements. This is why HN has a $5 trillion market cap and lobste.rs doesn't.

![](https://news.ycombinator.com/s.gif)

Here's some karma for you, hope you can change the color of the banner!

![](https://news.ycombinator.com/s.gif)

thanks, I just need about 80 more!

![](https://news.ycombinator.com/s.gif)

topcolor?

![](https://news.ycombinator.com/s.gif)

Add something like

```
  news.ycombinator.com##td[bgcolor="#cc1010"] span.pagetop:style(color: white !important)
  news.ycombinator.com##td[bgcolor="#cc1010"] a:style(color: white !important)
```

to your uBlock extension.

![](https://news.ycombinator.com/s.gif)

Hn community have an aversion to UX practices

![](https://news.ycombinator.com/s.gif)

yup, pretty much unreadable

![](https://news.ycombinator.com/s.gif)

It should be alabaster gleam, to match my beige pants and shoes! Beige, the colour of the gods, and I take extra special care to pair both with black socks.

Ah, the style of kings.

![](https://news.ycombinator.com/s.gif)

Looks like "alabaster gleam" is #F0DEBD. I like that - it's a bit softer. Thanks!

![](https://news.ycombinator.com/s.gif)

```
             * 
            /|\                  
           /*|O\
          /*/|\*\
         /X/O|*\X\
        /*/X/|\X\*\
       /O/*/X|*\O\X\             
      /*/O/X/|\X\O\*\
     /X/O/*/X|O\X\*\O\
    /O/X/*/O/|\X\*\O\X\
            |X|      
            |X|
```

![](https://news.ycombinator.com/s.gif)

Reminds me of Usenet and the many elaborate sigs.

![](https://news.ycombinator.com/s.gif)

![](https://news.ycombinator.com/s.gif)

The people that serve to oppress me and the people like me really hate this so I support it.

![](https://news.ycombinator.com/s.gif)

Merry Christmas! Not just you, it's been like this for a while, you are one of today's lucky 10,000! :)

(obligatory XKCD [https://xkcd.com/1053](https://xkcd.com/1053))

![](https://news.ycombinator.com/s.gif)

Dude, merry Christmas this XKCD is apt here.

Fun part is our accounts here are from the same month!

OP is a newbie winth account since 2025 ;)

![](https://news.ycombinator.com/s.gif)

numbers alternating red and green caught me off guard too lol. tiny change but somehow makes the whole front page feel festive. merry christmas btw

![](https://news.ycombinator.com/s.gif)

Can do this, but no dark mode. Make it make sense.

Yes, I'm aware this Christmas mode been a tradition for many years.

![](https://news.ycombinator.com/s.gif)

It’s Christmas. Can’t we be nice on Christmas?
