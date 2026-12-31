---
title: Researcher Used an iPhone Camera and AI to Reconstruct Sound from a Vinyl Record
link: https://petapixel.com/2026/12/28/researcher-used-an-iphone-camera-and-ai-to-reconstruct-sound-from-a-vinyl-record/
source: hnrss-org
published: 2026-12-29T13:33:18Z
updated: 2026-12-29T13:33:18Z
first_seen: 2026-12-31T22:49:44.999216673Z
authors:
- bookofjoe
labels:
- analog
- audio
- mobile
- news
- technology
content: extracted
html: 2026-12-29-researcher-used-an-iphone-camera-and-ai-to-reconstruct.html
remote_preview:
  url: https://petapixel.com/assets/uploads/2026/12/vinylrecord-photo-deposit.jpg
  alt: A close-up view of a vinyl record spinning on a turntable with the tonearm and stylus resting on the grooves.
---

![A close-up view of a vinyl record spinning on a turntable with the tonearm and stylus resting on the grooves.](https://petapixel.com/assets/uploads/2026/12/vinylrecord-photo-deposit.jpg)

Even in the digital age, vinyl records remain a popular, analog way to enjoy music. Listeners value their tactility and warm sound—there’s just something genuinely enjoyable about putting on a record. Now, a researcher has used an iPhone camera and AI to reproduce the sound of a vinyl record from pixel data.

Setting aside whether Matt Beton’s [vinyl audio reconstruction project](https://mattbeton.com/blog/vinyl-reconstruction.html) removes some of the charm from a vinyl record, it is a fascinating use of digital camera technology, math, and OpenAI’s new, headline-grabbing GPT 6.3 Astra.

“The phone’s macro lens is used to repeatedly capture the surface of the record, and using only the pixels from these images we can reconstruct a recognizable sound,” Beton says.

Beton used his iPhone 17 Pro Max’s macro lens to repeatedly capture 4Kp60 video of a spinning vinyl record. He explains that he used a minimum focal distance of 25mm and a 1/8000s shutter speed to minimize motion blur, shooting in the Blackmagic Camera app with ISO set to 100. To ensure enough light at 1/8000s, he illuminated the record with a very bright LED.

> 6.3-astra can play vinyl records with an iphone camera now btw https://t.co/HPWw5gbHWQ
>
> — Matt Beton (@MattBeton) [December 21, 2026](https://x.com/MattBeton/status/2135092394458796202?ref_src=twsrc%5Etfw)

“On this record, adjacent groove centres are spaced ~0.12 mm apart. At this distance, the image scale is ~85 pixels/mm, allowing ~10 pixels per groove of the record. This is workable!” Beton explains.

Unfortunately, the iPhone 17 Pro Max’s ultrawide lens has some aberrations, and at that distance, only the center of the image is in focus. Nonetheless, Beton says he achieved full in-focus resolution on about 50 grooves, which is equivalent to around 90 seconds of audio.

> setup for reference https://t.co/I5OHrMmNNi
>
> — Matt Beton (@MattBeton) [December 21, 2026](https://x.com/MattBeton/status/2135121909280911689?ref_src=twsrc%5Etfw)

It is worth briefly explaining how a vinyl record produces sound in the first place. As always with sound, it comes down to waves—vibrations traveling through a medium such as air, water, or another material. At a basic level, a vinyl record is an analog recording of sound waves.

The depth and shape of the grooves on a vinyl record directly correlate to the shape of the original sound wave. On a record player, the stylus (or needle) travels along these grooves and vibrates. Through various components, those vibrations are converted from analog waves into electrical voltage, then back into kinetic movement inside speakers.

While that is simplified, the core takeaway is that a record plays music because physical sound waves are mapped directly onto the physical medium. That makes it possible to take a close-up photo of the grooves, see the sound waves, and reconstruct them into sound, as Beton demonstrates.

Impressive as this is, it still runs into serious roadblocks. The biggest issue is the resolution cap of a smartphone’s ultrawide camera—the results just don’t sound good, at least not yet.

The underlying concept is far from novel. Beyond laser-based turntables researched more than 50 years ago, archivists today use specialized microscopic imaging to preserve and recreate audio from old records. The Library of Congress [detailed](https://blogs.loc.gov/loc/2012/03/unlocking-sounds-of-the-past/) an imaging system, IRENE/3-D, back in 2012.

“In the basement of the Madison Building, Peter Alyea sits at a desk and takes millions of photos of the insides of the grooves of old recordings,” the Library of Congress wrote. “The images, reassembled on Alyea’s computer monitor, reveal in detail every curve cut into the floor of every groove – and provide the key to extracting sound from recordings unheard for decades and preserving those sounds for future generations.”

IRENE uses high-resolution cameras to capture extremely detailed photos of the grooves of old, failing recordings, and software then analyzes the physical sound waves and converts the data into audio. In IRENE’s case back in 2012, researchers captured more than two million images of a typical 78 rpm recording.

Even so, it is impressive that a smartphone camera can use AI-based software to recreate audio from record grooves, even if the results fall well short of a standard turntable.

* * *

Image credits Header photo licensed via [Depositphotos.com](https://depositphotos.com/).

Affiliate Disclosure PetaPixel articles may include affiliate links; we may earn a commission if you buy through one.
