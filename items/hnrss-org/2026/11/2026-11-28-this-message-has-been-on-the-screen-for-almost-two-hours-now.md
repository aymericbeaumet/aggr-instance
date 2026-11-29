---
title: '"This message has been on the screen for almost two hours now."'
link: https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/
source: hnrss-org
published: 2026-11-28T18:57:47Z
updated: 2026-11-28T18:57:47Z
first_seen: 2026-11-29T20:23:41.676140896Z
authors:
- firloop
content: extracted
html: 2026-11-28-this-message-has-been-on-the-screen-for-almost-two-hours-now.html
remote_preview:
  url: https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/ogimage.jpg
---

IBM’s mainframe computers in the 1970s sported particularly distinctive red power buttons:

These were rooted in computers still occasionally being close to industrial machinery – high vacuum, high voltages, memory tanks filled filled to the brim with mercury, punch cards flying through the system with astonishing speeds – but at some point, as we domesticated the machines and put them on our office and home desks, those power toggles became more of a branding element than anything else:

A physical power switch has a problem, however – it cuts off the power immediately and indiscriminately, without giving the system time to cleanly shut everything down, write everything to disk, park its drive heads, and so on.

So, computers slowly migrated to “power-[by-wire](https://en.wikipedia.org/wiki/Fly-by-wire),” if you will. Just like pressing the keys on the keyboard was no longer physically moving the typebars and only sending signals to the CPU, the power button was now also sending just a simple signal, allowing the computer to get ready for the night. It was only after all the necessary clean up that the computer would talk to the power supply and shut itself down to a minimal power state, where the only energy it would be spending was checking for the power button to be pressed again for next morning’s wake up.

![](https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/7.1088w.avif)

Shutting down was now just as much software as it was previously hardware, and we know software has problems. So there had to be a failsafe, and the failsafe was designed this way: if you *held* the power button for 4 seconds, the machine would just shut down at that point. This was still software, but software directly on your motherboard, which was a lot more resilient: it could not fail and ignore your power button the same way Windows could when it was preoccupied dealing with some blue screen or another problem.

I believe that delay grew over time to be about 10 seconds. But more recently, a new state appeared:

![](https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/8.1088w.avif)

In case you cannot read it, it says “Please release the power button. We just need a few more seconds to shut down.”

This is how I understand it: Windows now gets a signal whenever the user holds the power button. It knows that after 10 or however many seconds, the power will be cut off, no negotiation. So if it knows it won’t finish its jobs by ten seconds, it *pleads* with the user to stop pressing the button.

I have seen different explanations for it – some people say it’s only on some machines, or only for developers, to save enough debugging information and perform a clean shutdown.

I’m not sure, because I have also seen a [new failure mode](https://www.justanswer.com/laptop/u3q2t-microsoft-laptop-stuck-shutdown-message.html):

> My Microsoft Laptop is displaying an error that says, “Please release the power button. We need a few more seconds to shut down. 0% complete.” I was attempting a hard reboot because the keyboard wasn’t functioning. That typically resolves the issue, but I couldn’t get it to shut down. I must have held the power button down and then received that message. This message has been on the screen for almost two hours now. How can I resolve this?

The answer is: do not listen to your computer, and keep holding.

I am not sure if I have a point here. I just thought it was a fascinating example of a growing complexity of what once was a simple thing.

I also found the machine saying “please release the power button” to be a wild user interface string. You can find all sorts of photos online of this state – they cannot be screenshots at this point – and they have this positively haunting, almost horror-like quality:

![](https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/9.1088w.avif)

![](https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/10.1088w.avif)

![](https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/11.1088w.avif)

Maybe a potential lesson in here: If at some point you have to add a “please release the power button” function, perhaps it is time to step back and re-think the whole idea.

Personally? I prefer my machines to [go the other way](https://en.wikipedia.org/wiki/Useless_machine).

![](https://unsung.aresluna.org/_media/this-message-has-been-on-the-screen-for-almost-two-hours-now/13.1088w.avif)
