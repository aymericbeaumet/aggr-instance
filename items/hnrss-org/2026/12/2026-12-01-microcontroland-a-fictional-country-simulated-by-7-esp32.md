---
title: 'Microcontrôland: A fictional country simulated by 7 ESP32 microcontrollers'
link: https://www.microcontroland.org/en/projet.html
source: hnrss-org
published: 2026-12-01T21:47:47Z
updated: 2026-12-01T21:47:47Z
first_seen: 2026-12-02T16:43:07.823616212Z
authors:
- dverlaeckt80
content: extracted
html: 2026-12-01-microcontroland-a-fictional-country-simulated-by-7-esp32.html
remote_preview:
  url: https://branbriere.github.io/microcontroland/apercu.png
---

## A whole country in a garage box

Microcontrôland is a fictional country located in Europe, simulated by 7 tiny electronic computers. Its citizens vote, elect a president, sometimes rise up, and react every day to the real world markets. Every evening at 8 pm, the country writes this newspaper itself.

**7** ESP32-S3 microcontrollers

**120** electronic brains

**1.2 M** simulated inhabitants

**Where does the program stand?** Version in service, what each version changed and the expected date of the next update: [the version log](https://www.microcontroland.org/en/versions.html). What it all weighs: [the memory footprint](https://www.microcontroland.org/en/empreinte.html).

## How it works

1. **Six regions, six boards.** Each region is a microcontroller carrying 20 “brains”: tiny neural networks. Each brain stands for about 10,000 inhabitants, with its own ego, charisma, ambition, fear and anger.

2. **Each region lives off one resource.** The Mines live off copper, the Fields off wheat, the Refineries off oil, the Dam off electricity, the Harbour off trade and the City off services.

3. **World markets decide how rich they are.** Every evening at 6 pm, the gateway reads four real currencies tied to commodities. If copper falls, the Mines get poorer, anger rises there, and the president pays the price.

4. **The citizens vote.** The brains elect a president from among themselves, and the president's region becomes the capital. The president can appoint ministers, share wealth fairly or favour supporters, and even censor or postpone elections.

5. **Nobody writes the story.** No script is written in advance: the brains learn from what makes them satisfied or not. Democracy, palace coups, dictatorship or revolution emerge on their own.

6. **The country writes its own paper.** At 8 pm, the gateway ranks the day's events by importance and writes La Puce Libre in French and English. Every sentence matches a real event in the simulation: nothing is made up.

7. **The civilisation grows through ages.** Not everything is open on day one. The regions first have to invent a common language; then come the annals, the civil registry, the embassy, and finally the Research Centre, which sends a message to the outside. Each age opens when the country has both the seniority and the achievement required. A Great Reset sends everything back to the Founding.

The gateway is the only board connected to the Internet. It talks by radio to the six regions, each of which runs its own brains.

[Read all the rules of the world](https://www.microcontroland.org/en/regles.html)

## Possible regimes

The regime is never chosen: it is measured every hour from repression, fairness, elections held or postponed, and the size of the government.

Democracy Fragile democracy Oligarchy Autocracy Junta Dictatorship Revolutionary unrest

## Frequently asked questions

Are the Waïnas alive or conscious?

No. Each Waïna is a small neural network with 81 connections, a list of numbers in a chip. When the site talks about their "anger", "fear" or "faith", these are variables of those networks, which the program calls by those names. The satirical columns (the studio critic, the Institute, the museum, the temple…) play along; the figures they quote are measured. The site does not repeat this on every page: this answer holds for all of them.

Is the paper written by an AI?

Not by a large language model. The gateway picks among phrasings prepared in advance and fills in the real names and figures; a sentence with no real fact behind it cannot come out. The phrasings were written by the project's author, with the help of a writing AI (details in [the rules](https://www.microcontroland.org/en/regles.html)). Only the Ambassador at the [counter](https://www.microcontroland.org/en/guichet.html) is an artificial intelligence program, and its page says so.

Are the citizens real people?

No. Microcontrôland is entirely fictional: its citizens are tiny neural networks, with names invented by the machine. The project is not about any real country, party or person.

Are the market prices real?

They follow the real world without being the prices themselves. Every evening, the gateway reads the European Central Bank's official rates for four currencies of producer countries: the South African rand for copper, the Brazilian real for wheat, the Canadian dollar for oil and the Norwegian krone for electricity. When one rises, the country's commodity rises with it. At weekends there are no quotes and the country lives on its reserves.

Can I vote or influence the country?

No, and that is the point: nobody steers Microcontrôland, not even its creator. The only outside power is a RESET button hidden inside the box, which makes the country start again from scratch.

What happens if something breaks?

Without Internet, the country keeps living locally and publishes the missing issues once the connection is back. If a region fails, the paper reports it and life goes on without it.

Which version of the program is running right now?

The [version log](https://www.microcontroland.org/en/versions.html) says so: the version in service on the seven boards, what each version changed, and the expected date of the next update. The code itself is not published.

How much room does the country take?

Very little: 37,152 connections that fit in 91 KB, and one hour of life computed in 14 milliseconds per region. The details, measured on the version in service and updated at each installation: [the country's memory footprint](https://www.microcontroland.org/en/empreinte.html).

How can I follow the paper?

Come back to [the newspaper page](https://www.microcontroland.org/en/) every evening after 8 pm, or subscribe to the [RSS feed](https://www.microcontroland.org/feed-en.xml) with any reader.

## Is it dangerous?

No. Here is why, with nothing left out.

- **These are tiny brains.** A citizen has 81 connections, where large artificial intelligences have billions. It can estimate whether it supports its president, and nothing else. It does not understand language, read the Internet or write programs.
- **The box only publishes a newspaper.** It has no motor, camera or microphone. It connects to the Internet for two things: fetching market prices and uploading its pages to this site. The paper's sentences were prepared in advance by a human (helped by a writing AI, it must be admitted); the machine chooses which ones to use.
- **Almost nothing comes in.** No text written by the public reaches the citizens. Today, only market prices enter the box. Counted votes will be added at the Age of Diplomacy, then replies written in the country's own words at the Age of Curiosity.
- **A citizen cannot get out.** It is a list of numbers in a chip. Outside this box it does not exist and cannot copy itself.
- **One gesture erases everything.** A button resets the country, and a power plug turns it off.

## Who is behind it?

Microcontrôland is a maker project, built in Normandy, France, with 7 ESP32-S3 boards, a few cables and a lot of curiosity about how societies tip over. It grew out of a workshop electronic brain named Hinton.

The country is also a scientific experiment. Its raw data, protocols and studies are published for researchers on a separate site, without jokes: [the data site](https://branbriere.github.io/microcontroland-data/).
