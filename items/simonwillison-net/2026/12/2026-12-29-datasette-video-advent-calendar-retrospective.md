---
title: Datasette video advent calendar retrospective
link: https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/
source: simonwillison-net
published: 2026-12-29T20:24:35Z
updated: 2026-12-29T20:24:35Z
first_seen: 2026-12-30T00:23:04.377191034Z
labels:
- ai
- alex-garcia
- coding-agents
- datasette
- generative-ai
- llms
- streaks
- video
- youtube
summary: 'From December 1st to 25th I published a short daily video illustrating one of the features that we added to the Datasette ecosystem of tools over the course of 2026. I recorded 22 of these videos and Alex Garcia made the other 3. Here''s a retrospective on the Datasette advent calendar project. Project goals Big feature launches Alex Garcia''s video contributions Recording and editing the videos Using coding agents to edit video Building the annotated transcripts Recovering a crashed Descript session By the numbers Lessons for next year Project goals I had two goals in mind when I decided to take on this project. The first was to fill a sizable gap in Datasette''s documentation: we shipped a lot of stuff this year, but most of it is documented just as README updates, release notes, and the occasional blog post. Part of building software is explaining what you''ve built and video demos are an excellent platform that we had mostly ignored. The second was more personal: I still drag my heels at the thought of releasing a video, and I''d like to be a lot more proactive in producing this kind of content. Forcing myself to make one per day felt like a great way to get some reps in, build up my skills, and reduce the overall friction for producing videos in the future. That''s absolutely worked. I have a great flow now for putting together a usable edited video, taking as little as half an hour for five minutes of content. I expect to be producing a whole lot more screencast style video content as a result. Big feature launches In December 2024 OpenAI ran a promotion they called the 12 days of OpenAI. It was a mixed bag: they combined major launches (o1, Sora, o3 preview, ChatGPT Pro) with relatively minor updates (ChatGPT Search, Santa mode, ChatGPT in Apple Intelligence). As a result, those big feature launches got a little drowned out. I made the exact same mistake with my 2026 advent calendar! I launched ten major new features as advent calendar videos: datasette-llama-server (day 9) - a plugin to run the llama.cpp LLM server as a subprocess managed by Datasette, complete with a UI for searching for and installing models. sqlite-utils migrations --record (day 10) - new tools in sqlite-utils for building migration files by running and recording individual schema changes using the CLI. datasette-graphql integration with Datasette Agent (day 11) - the datasette-graphql plugin now lets Datasette Agent construct and preview GraphQL queries for you. datasette-auth-atproto (day 12) - sign in to Datasette using a Bluesky or other AT Protocol account. Datasette extract columns (day 14) - a UI in Datasette core for extracting one or more columns into a new foreign key table, shipped in Datasette 1.0a49. datasette-agent-sandbox-sprites (day 15) - a plugin that makes Fly.io Sprites v2 available as a sandboxed code execution environment for Datasette Agent. datasette-enrichments redesigned and integrated with Datasette Agent (day 16) - the biggest upgrade to Datasette Enrichments all year. datasette-import-from-url and datasette-open-data-search (day 18) - two plugins that let you search government open data portals and then import data from them into Datasette with a couple of clicks (or paste in any other CSV/TSV/JSON URL). The <datasette-lite> web component (day 20) - now you can embed a full WebAssembly+Pyodide version of Datasette on any web page using a <datasette-lite src="path-to-SQLite-file"></datasette-lite> Web Component. Datasette Edit (day 23) - the launch of edit.datasette.io, a new browser-based tool for importing and cleaning data and exporting it as a SQLite database, built on top of Datasette Lite. The initial goal of the calendar was to describe work that had taken place earlier in 2026. The above ten projects were all completed in December, using the advent calendar videos as artificial deadlines to help get them over the hump. With hindsight, shipping that many new platform features sprinkled across 25 videos over the course of a few weeks wasn''t the most effective way to release all of that new stuff. Alex Garcia''s video contributions Alex stepped in for 3 of the 25 days. I learned something new from each of his videos: Datasette Paper, collaborative markdown documents inside of Datasette (day 17) shows how Datasette Paper integrates with other data in Datasette - you can paste in a URL to a Datasette page and have that information display as an embedded table in your Paper document. This is a really neat pattern, and Datasette Paper has plugin hooks for expanding it out to other custom content types. Using OpenTelemetry Traces in Datasette to fix slow SQL is a useful introduction to Alex''s work integrating OpenTelemetry into Datasette back in Datasette 1.0a41 in September. Sharing SQLite databases with others on dbshare.town shows how dbshare.town lets you publish a SQLite database to a Bluesky (or AT Protocol) Personal Data Server and use Datasette Lite to browse it. Decentralized Datasette! Recording and editing the videos I used Descript for my recordings. Descript records the screen and the webcam at the same time, then provides a transcript-driven editing interface where you can delete individual words or sentences, or edit against an audio waveform version of the recording. Descript also has animation support. I used this a few times, mainly to zoom in on relevant areas of the screen, but I found it fiddly to use and I''m still not 100% confident I know how to configure a zoom in and zoom out at the exact points where I want them to happen. I quickly learned that the key to productively recording a demo is to hit start, then work through the rough plan of the demo in order as a single take. Any time I mispronounced a word or came up with better phrasing I would leave a short silent gap and then perform the same action again. If I needed to look something up in another window I would go ahead and do that, staying quiet to make it easier to edit out that portion later on. The result was often 15-20 minutes of footage. I found editing that down through deleting repeated sections to be much quicker than trying to build an edit by pasting together clips. I recorded audio through a Blue Yeti microphone for most of the videos, and via the MacBook Pro''s own microphone for a couple where I wasn''t at home. I ran Descript''s "Studio Sound" audio filter against them to remove background noise and reduce the clicking sound from the keyboard. I edited my earlier set of videos manually in Descript, mostly deleting segments and words by hand and occasionally trying out Descript''s own AI editing tools. Then GPT-6.3 Astra and later Claude Opus 5.6 came out, both claiming improved skills at video editing. My last few videos were edited entirely by those models, and since I''m not at all experienced at video editing they did a comparable (if not slightly better) job than my own hand-editing. My general flow was this: Hit record, then shoot 10-20 minutes as a single take. If that take felt flawed (I came up with a better demo flow halfway through, for example) I might record a second take, start to finish. Run "Studio Sound" in Descript. Edit the video to try to get to a final version. Export a local copy as MP4. Run that MP4 through MacWhisper to generate SRT subtitles. Have Claude Code or Codex read those subtitles, confirm that everything seems to make sense, and edit them to fix things like the spelling of Datasette. Upload the MP4 to a private YouTube video and set the edited SRT as the custom English subtitles. Watch it on YouTube as the final preview before going live. Later on, once I started having the models edit for me, I would export the unedited (but audio improved) MP4 from Descript, generate the subtitles with MacWhisper, and then tell Claude Code or Codex to edit the video file while giving it both the MP4 and the subtitles SRT to work from. Using coding agents to edit video GPT-6.3 Astra supports audio input and has a special video understanding skill, which works by feeding in frames from the video. Claude Opus 5.6 doesn''t accept audio input, but it can still do a surprisingly good job of editing. It can generate waveform images and use them as vision input, and also runs all sorts of code snippets to analyze the audio. Both models are skilled at using ffmpeg. They make frequent use of contact sheets, creating a grid of frames as a single image to efficiently understand the layout of the videos. I didn''t use a single prompt for this. Instead, I had a long running conversation that I used to edit multiple videos over the course of the month. I provided feedback on earlier edits, which meant that for later edits I could just say e.g. "edit day 23" and it would know to look in ~/Dropbox/Presentations/2026/advent/day23 for the .mp4 and .srt files and edit those to match the feedback I had given it on previous days. Here''s the starter prompt from the first time I used Codex for a video edit: In ~/Dropbox/Presentations/2026/advent/day15 edit Day 15 Fly Sprites.mp4 - use the .srt to help start the process This is going to be a tricky edit because I messed up at one point and had to re-do a lengthy segment - there are a bunch of false starts, and there''s even a bit where I switch desktop and switch back again Building the annotated transcripts I''ve never liked publishing videos or slides as solo artifacts. My annotated-talks tag dates back to 2007 with different attempts I''ve made to turn my talks into more useful long-form content. Writing up a talk as an article can take multiple hours. For this project I decided to see if I could get Claude to do that work for me. I''m very happy with the results, collected here. Each video got a full page that combined the lightly edited video transcript (links added, where appropriate) with static screenshots of key points in that video. Here''s the prompt I used to kick off that process: Try using yt-dlp to get the best available English subtitles for the most recent video Then fetch the video file itself Then attempt to assemble an HTML page version of the video where you combine the very lightly edited transcript interspersed with frames from the video which you identify - use your judgement for how many frames, I''m thinking less than 20 (maybe even less than 12) I later switched to having it use local copies of the MP4 and SRT files, as described above. I had Claude run a preview server so I could review each transcript before publishing it. I asked for very few changes, and running each of these in the same chat session meant that changes I did ask for were automatically reflected in later transcripts. I eventually had Claude Code extract this pattern into a video-transcript-page skill. Something I like about this flow is that it mostly avoids the risk of sloppy AI-generated prose, because the words that appear on the page are a lightly edited version of what I said out loud while I was recording the video. Recovering a crashed Descript session On my last day of recording I had a disaster: Descript was running slowly at processing the recording, so I quit and restarted the app, only to find that the screen recording video from my session was now a black rectangle with no content! I dropped a screenshot into Claude Code along with the following prompt: Descript just appeared to lose my screen recording - that black should be what I saw on screen I need you to dig around in the Descript cache and see if you can recover the lost data Claude found and recovered the original video files, and I then had it construct the final edit from those raw files alone. I had it run NVIDIA''s RE-USE speech enhancement model (with Timmy6942025/reusemac) to clean up the audio for me. By the numbers At the time of writing the full set of 25 videos has had 20,164 views total, with an average of 807 and a median of 647. Seven of those videos have exceeded 1,000 views: Large CSV imports in Datasette (day 1) - 1,585 views Datasette Charts (day 2) - 1,137 views Datasette Agent - an AI assistant for analyzing data in SQLite (day 5) - 1,376 views Datasette Apps - build custom HTML+JS apps against your data in Datasette (day 6) - 1,475 views The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (day 7) - 1,599 views Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (day 9) - 1,346 views shot-scraper video, to help agents make videos of their work (day 13) - 1,625 views I''m not disappointed by those numbers, given the goals of the project. It will be interesting to see how they perform over a longer time period, now that they form part of Datasette''s overall documentation footprint. Lessons for next year The advent calendar project produced a total of 2 hours and 16 minutes of video - all those little 5-10 minute segments add up! I do not think it''s reasonable to expect many people to be interested enough in my various projects to sit through that much content over the course of a month. So I don''t think I''ll be reusing this exact advent calendar format in the future. Instead, I expect to produce similar length videos throughout the year for projects that would benefit from direct demos. Using an advent calendar as a way to get the reps in on a new skill is absolutely something I''ll do again. See also the formidable power of escalating streaks from January 2024. Tags: video, youtube, ai, datasette, alex-garcia, generative-ai, llms, streaks, coding-agents'
content: extracted
html: 2026-12-29-datasette-video-advent-calendar-retrospective.html
remote_preview:
  url: https://static.simonwillison.net/static/2026/datasette-advent-grid.webp
  alt: A grid of 25 video thumbnails - day one is Large CSV imports in Datasette, then Datasette Charts, all the way through to day 25 which is How I build and release Datasette plugins
---

From December 1st to 25th I published [a short daily video](https://datasette.io/advent#2026) illustrating one of the features that we added to the Datasette ecosystem of tools over the course of 2026. I recorded 22 of these videos and Alex Garcia made the other 3. Here’s a retrospective on the Datasette advent calendar project.

![A grid of 25 video thumbnails - day one is Large CSV imports in Datasette, then Datasette Charts, all the way through to day 25 which is How I build and release Datasette plugins](https://static.simonwillison.net/static/2026/datasette-advent-grid.webp)

- [Project goals](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#project-goals)
- [Big feature launches](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#big-feature-launches)
- [Alex Garcia’s video contributions](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#alex-garcia-s-video-contributions)
- [Recording and editing the videos](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#recording-and-editing-the-videos)
- [Using coding agents to edit video](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#using-coding-agents-to-edit-video)
- [Building the annotated transcripts](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#building-the-annotated-transcripts)
- [Recovering a crashed Descript session](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#recovering-a-crashed-descript-session)
- [By the numbers](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#by-the-numbers)
- [Lessons for next year](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/#lessons-for-next-year)

#### Project goals

I had two goals in mind when I decided to take on this project.

The first was to fill a sizable gap in Datasette’s documentation: we shipped a *lot* of stuff this year, but most of it is documented just as README updates, release notes, and the occasional blog post. Part of building software is explaining what you’ve built and video demos are an excellent platform that we had mostly ignored.

The second was more personal: I still drag my heels at the thought of releasing a video, and I’d like to be a lot more proactive in producing this kind of content. Forcing myself to make one per day felt like a great way to get some reps in, build up my skills, and reduce the overall friction for producing videos in the future.

That’s absolutely worked. I have a great flow now for putting together a usable edited video, taking as little as half an hour for five minutes of content. I expect to be producing a whole lot more screencast style video content as a result.

#### Big feature launches

In December 2024 OpenAI ran a promotion they called the [12 days of OpenAI](https://openai.com/12-days/). It was a mixed bag: they combined major launches (o1, Sora, o3 preview, ChatGPT Pro) with relatively minor updates (ChatGPT Search, Santa mode, ChatGPT in Apple Intelligence). As a result, those big feature launches got a little drowned out.

I made the exact same mistake with my 2026 advent calendar! I launched ten major new features as advent calendar videos:

- [datasette-llama-server](https://datasette.io/videos/day-9-local-llms) (day 9)—a plugin to run the `llama.cpp` LLM server as a subprocess managed by Datasette, complete with a UI for searching for and installing models.
- [sqlite-utils migrations --record](https://datasette.io/videos/day-10-migrations) (day 10)—new tools [in sqlite-utils](https://sqlite-utils.datasette.io/en/stable/changelog.html#v4-3) for building migration files by running and recording individual schema changes using the CLI.
- [datasette-graphql integration with Datasette Agent](https://datasette.io/videos/day-11-graphql) (day 11)—the [datasette-graphql plugin](https://github.com/simonw/datasette-graphql/releases/tag/3.2a0) now lets Datasette Agent construct and preview GraphQL queries for you.
- [datasette-auth-atproto](https://datasette.io/videos/day-12-bluesky) (day 12)—sign in to Datasette using a Bluesky or other AT Protocol account.
- [Datasette extract columns](https://datasette.io/videos/day-14-extract-columns) (day 14)—a UI in Datasette core for extracting one or more columns into a new foreign key table, shipped in [Datasette 1.0a49](https://docs.datasette.io/en/latest/changelog.html#a49-2026-12-15).
- [datasette-agent-sandbox-sprites](https://datasette.io/videos/day-15-fly-sprites) (day 15)—a plugin that makes [Fly.io Sprites v2](https://fly.io/blog/sprites-2/) available as a sandboxed code execution environment for Datasette Agent.
- [datasette-enrichments redesigned and integrated with Datasette Agent](https://datasette.io/videos/day-16-datasette-enrichments) (day 16)—the biggest upgrade to Datasette Enrichments all year.
- [datasette-import-from-url and datasette-open-data-search](https://datasette.io/videos/day-18-search-open-data-portals) (day 18)—two plugins that let you search government open data portals and then import data from them into Datasette with a couple of clicks (or paste in any other CSV/TSV/JSON URL).
- [The `<datasette-lite>` web component](https://datasette.io/videos/day-20-datasette-lite-web-component) (day 20)—now you can embed a full WebAssembly+Pyodide version of Datasette on any web page using a `<datasette-lite src="path-to-SQLite-file"></datasette-lite>` Web Component.
- [Datasette Edit](https://datasette.io/videos/day-23-datasette-edit) (day 23)—the launch of [edit.datasette.io](https://edit.datasette.io/), a new browser-based tool for importing and cleaning data and exporting it as a SQLite database, built on top of Datasette Lite.

The initial goal of the calendar was to describe work that had taken place earlier in 2026. The above ten projects were all completed in December, using the advent calendar videos as artificial deadlines to help get them over the hump.

With hindsight, shipping that many new platform features sprinkled across 25 videos over the course of a few weeks wasn’t the most effective way to release all of that new stuff.

#### Alex Garcia’s video contributions

Alex stepped in for 3 of the 25 days. I learned something new from each of his videos:

- [Datasette Paper, collaborative markdown documents inside of Datasette](https://datasette.io/videos/day-17-datasette-paper) (day 17) shows how [Datasette Paper](https://github.com/datasette/datasette-paper) integrates with other data in Datasette—you can paste in a URL to a Datasette page and have that information display as an embedded table in your Paper document. This is a really neat pattern, and Datasette Paper has plugin hooks for expanding it out to other custom content types.
- [Using OpenTelemetry Traces in Datasette to fix slow SQL](https://datasette.io/videos/day-22-opentelemetry-traces) is a useful introduction to Alex’s work integrating OpenTelemetry into Datasette [back in Datasette 1.0a41 in September](https://docs.datasette.io/en/latest/changelog.html#a41-2026-09-24).
- [Sharing SQLite databases with others on dbshare.town](https://datasette.io/videos/day-24-dbshare-town) shows how [dbshare.town](https://dbshare.town) lets you publish a SQLite database to a Bluesky (or AT Protocol) Personal Data Server and use Datasette Lite to browse it. Decentralized Datasette!

#### Recording and editing the videos

I used [Descript](https://www.descript.com) for my recordings. Descript records the screen and the webcam at the same time, then provides a transcript-driven editing interface where you can delete individual words or sentences, or edit against an audio waveform version of the recording.

Descript also has animation support. I used this a few times, mainly to zoom in on relevant areas of the screen, but I found it fiddly to use and I’m still not 100% confident I know how to configure a zoom in and zoom out at the exact points where I want them to happen.

I quickly learned that the key to productively recording a demo is to hit start, then work through the rough plan of the demo in order as a single take. Any time I mispronounced a word or came up with better phrasing I would leave a short silent gap and then perform the same action again. If I needed to look something up in another window I would go ahead and do that, staying quiet to make it easier to edit out that portion later on.

The result was often 15-20 minutes of footage. I found editing that down through deleting repeated sections to be much quicker than trying to build an edit by pasting together clips.

I recorded audio through a Blue Yeti microphone for most of the videos, and via the MacBook Pro’s own microphone for a couple where I wasn’t at home. I ran Descript’s “Studio Sound” audio filter against them to remove background noise and reduce the clicking sound from the keyboard.

I edited my earlier set of videos manually in Descript, mostly deleting segments and words by hand and occasionally trying out Descript’s own AI editing tools.

Then GPT-6.3 Astra and later Claude Opus 5.6 came out, both claiming improved skills at video editing. My last few videos were edited entirely by those models, and since I’m not at all experienced at video editing they did a comparable (if not slightly better) job than my own hand-editing.

My general flow was this:

1. Hit record, then shoot 10-20 minutes as a single take.
2. If that take felt flawed (I came up with a better demo flow halfway through, for example) I might record a second take, start to finish.
3. Run “Studio Sound” in Descript.
4. Edit the video to try to get to a final version.
5. Export a local copy as MP4.
6. Run that MP4 through MacWhisper to generate SRT subtitles.
7. Have Claude Code or Codex read those subtitles, confirm that everything seems to make sense, and edit them to fix things like the spelling of Datasette.
8. Upload the MP4 to a private YouTube video and set the edited SRT as the custom English subtitles.
9. Watch it on YouTube as the final preview before going live.

Later on, once I started having the models edit for me, I would export the unedited (but audio improved) MP4 from Descript, generate the subtitles with MacWhisper, and then tell Claude Code or Codex to edit the video file while giving it both the MP4 and the subtitles SRT to work from.

#### Using coding agents to edit video

GPT-6.3 Astra supports audio input and has a special video understanding skill, which works by feeding in frames from the video.

Claude Opus 5.6 doesn’t accept audio input, but it can still do a surprisingly good job of editing. It can generate waveform images and use them as vision input, and also runs all sorts of code snippets to analyze the audio.

Both models are skilled at using ffmpeg. They make frequent use of contact sheets, creating a grid of frames as a single image to efficiently understand the layout of the videos.

I didn’t use a single prompt for this. Instead, I had a long running conversation that I used to edit multiple videos over the course of the month. I provided feedback on earlier edits, which meant that for later edits I could just say e.g. “edit day 23” and it would know to look in `~/Dropbox/Presentations/2026/advent/day23` for the `.mp4` and `.srt` files and edit those to match the feedback I had given it on previous days.

Here’s the starter prompt from the first time I used Codex for a video edit:

> `In ~/Dropbox/Presentations/2026/advent/day15 edit Day 15 Fly Sprites.mp4 - use the .srt to help start the process`
>
> `This is going to be a tricky edit because I messed up at one point and had to re-do a lengthy segment - there are a bunch of false starts, and there's even a bit where I switch desktop and switch back again`

#### Building the annotated transcripts

I’ve never liked publishing videos or slides as solo artifacts. My [annotated-talks tag](https://simonwillison.net/tags/annotated-talks/) dates back to 2007 with different attempts I’ve made to turn my talks into more useful long-form content.

Writing up a talk as an article can take multiple hours. For this project I decided to see if I could get Claude to do that work for me.

I’m very happy with the results, [collected here](https://datasette.io/videos). Each video got a full page that combined the lightly edited video transcript (links added, where appropriate) with static screenshots of key points in that video.

Here’s the prompt I used to kick off that process:

> `Try using yt-dlp to get the best available English subtitles for the most recent video`
>
> `Then fetch the video file itself`
>
> `Then attempt to assemble an HTML page version of the video where you combine the very lightly edited transcript interspersed with frames from the video which you identify - use your judgement for how many frames, I'm thinking less than 20 (maybe even less than 12)`

I later switched to having it use local copies of the MP4 and SRT files, as described above.

I had Claude run a preview server so I could review each transcript before publishing it. I asked for very few changes, and running each of these in the same chat session meant that changes I did ask for were automatically reflected in later transcripts.

I eventually had Claude Code extract this pattern into a [video-transcript-page skill](https://github.com/simonw/skills/blob/main/video-transcript-page/SKILL.md).

Something I like about this flow is that it mostly avoids the risk of sloppy AI-generated prose, because the words that appear on the page are a lightly edited version of what I said out loud while I was recording the video.

#### Recovering a crashed Descript session

On my last day of recording I had a disaster: Descript was running slowly at processing the recording, so I quit and restarted the app, only to find that the screen recording video from my session was now a black rectangle with no content!

I dropped a screenshot into Claude Code along with the following prompt:

> ![Descript UI - How I build plugins (day 25). There is a timeline and a preview of the video but in both cases it is just a black rectangle with a small webcam image of my face in the corner.](https://static.simonwillison.net/static/2026/descript-broke.webp)
>
> `Descript just appeared to lose my screen recording - that black should be what I saw on screen`
>
> `I need you to dig around in the Descript cache and see if you can recover the lost data`

Claude found and recovered the original video files, and I then had it construct the final edit from those raw files alone. I had it run NVIDIA’s RE-USE speech enhancement model (with [Timmy6942025/reusemac](https://github.com/Timmy6942025/reusemac)) to clean up the audio for me.

#### By the numbers

At the time of writing the full set of 25 videos has had 20,164 views total, with an average of 807 and a median of 647. Seven of those videos have exceeded 1,000 views:

- [Large CSV imports in Datasette](https://datasette.io/videos/day-1-csv-imports) (day 1)—1,585 views
- [Datasette Charts](https://datasette.io/videos/day-2-charts) (day 2)—1,137 views
- [Datasette Agent—an AI assistant for analyzing data in SQLite](https://datasette.io/videos/day-5-datasette-agent) (day 5)—1,376 views
- [Datasette Apps—build custom HTML+JS apps against your data in Datasette](https://datasette.io/videos/day-6-datasette-apps) (day 6)—1,475 views
- [The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette](https://datasette.io/videos/day-7-llm) (day 7)—1,599 views
- [Running local LLMs like Qwen inside Datasette to analyze data and build custom apps](https://datasette.io/videos/day-9-local-llms) (day 9)—1,346 views
- [shot-scraper video, to help agents make videos of their work](https://datasette.io/videos/day-13-shot-scraper-video) (day 13)—1,625 views

I’m not disappointed by those numbers, given the goals of the project. It will be interesting to see how they perform over a longer time period, now that they form part of Datasette’s overall documentation footprint.

#### Lessons for next year

The advent calendar project produced a total of 2 hours and 16 minutes of video—all those little 5-10 minute segments add up!

I do not think it’s reasonable to expect many people to be interested enough in my various projects to sit through that much content over the course of a month.

So I don’t think I’ll be reusing this exact advent calendar format in the future. Instead, I expect to produce similar length videos throughout the year for projects that would benefit from direct demos.

Using an advent calendar as a way to get the reps in on a new skill is absolutely something I’ll do again. See also [the formidable power of escalating streaks](https://simonwillison.net/2024/Jan/2/escalating-streaks/) from January 2024.
