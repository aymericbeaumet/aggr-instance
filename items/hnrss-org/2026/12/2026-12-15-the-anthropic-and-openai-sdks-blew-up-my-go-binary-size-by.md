---
title: The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB
link: https://jo3-l.dev/posts/chonky-sdk/
source: hnrss-org
published: 2026-12-15T16:19:24Z
updated: 2026-12-15T16:19:24Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- jo3_l
labels:
- programming
- rant
content: extracted
html: 2026-12-15-the-anthropic-and-openai-sdks-blew-up-my-go-binary-size-by.html
---

I’ve been working on a small Go project that uses LLM APIs. To my great surprise, the compiled binary was over 100 MB! It turned out that 75 MB of that was due to the Anthropic and OpenAI SDKs. In this post, besides ranting briefly about the state of software engineering, I’ll explain why Go’s dead-code elimination did not help in this situation.

First, the rant. Once I discovered that the Anthropic and OpenAI SDKs were the culprits, I looked at their respective codebases. Did you know that the Anthropic SDK [requires 2 GB to build](https://github.com/anthropics/anthropic-sdk-go/issues/487)? In fact there are so many files at the root it takes me an entire minute to scroll to the README on GitHub. The story is similar for the OpenAI SDK.

Now let me be a little more fair here. First, my project only uses very basic LLM API calls: I don’t need streaming, [dreams](https://github.com/anthropics/anthropic-sdk-go/blob/main/betadream.go), or anything nontrivial really. If one needs the full power of these APIs, I’m sure these SDKs pull their weight more. In addition, large parts of both these libraries are automatically generated from API specifications. Nonetheless, with the resources that Anthropic and OpenAI have, they can *absolutely* do better. Go SDKs for other comparable APIs, such as AWS, are also fairly large but do not pull in nearly as much as Anthropic or OpenAI for basic functionality.

Right, onto some technical discussion. One might wonder why Go’s dead code elimination does not help. After all, even if the Anthropic and OpenAI SDKs contain hundreds of thousands of lines of code, most of that code should not be reachable when we only use the SDKs to make a simple LLM call. Here the root cause of the issue is twofold: a longstanding limitation of the Go linker makes things considerably worse, but I believe the choices made by the respective SDKs also play a significant role.

The key limitation of Go’s dead code elimination relevant here is that using *runtime reflection* anywhere within a project inhibits DCE analysis. Go’s reflection package provides a way to query a method by name on a runtime value via [reflect.Value.MethodByName](https://pkg.go.dev/reflect#Value.MethodByName). Thus, if one calls `rv.MethodByName("Foo")`, the method `Foo` on rv’s type cannot be safely DCE’d. When the argument to MethodByName is not statically known, the Go linker therefore conservatively disables DCE for all exported methods globally. This limitation is doubtless unfortunate, but well-known and documented on [MethodByName](https://pkg.go.dev/reflect#Value.MethodByName).

My project did not use the reflect package directly. However, it included a static website component using Go’s standard HTML templating library, `html/template`. This package allows for writing templates that access fields and methods on arbitrary Go data passed in as context, and to do so it uses runtime reflection heavily in the implementation. Since I use values of type `openai.Client` and `anthropic.Client` elsewhere in my codebase, and various service types are accessible from those Client types, my final binary ultimately linked in ~500 OpenAI and Anthropic service methods in (while actually only calling one).

After temporarily removing `html/template`, the Anthropic SDK contributes 8 MB (down from 25) and the OpenAI SDK 25 (down from 51). That is a pleasant improveemtn, but 12 MB and 29 MB are still significant. The remaining issue is, I believe, entirely due to the choices made in the Anthropic and OpenAI codebases. Let us focus on the OpenAI SDK. Some of the API response types are union types, in the sense that their structure can match one of several variants based on a discriminator tag. For instance, here is the [first example I see](https://github.com/openai/openai-go/blob/main/audiovoice.go) in search:

```go
type AudioVoiceNewParams struct {
	OfAudioSample *AudioVoiceNewParamsBodyAudioSample `json:",inline"`
	OfPrompt *AudioVoiceNewParamsBodyPrompt `json:",inline"`
	paramUnion
}
```

To allow marshaling and unmarshaling this structure correctly at runtime, the SDK chooses to record the discriminator and variants at runtime in an initialization function. (For those not familiar with Go, `func init` is a magic function that is always run at package initialization.)

```go
func init() {
	apijson.RegisterUnion[AudioVoiceNewParams]("type",
		apijson.Discriminator[AudioVoiceNewParamsBodyAudioSample]("audio_sample"),
		apijson.Discriminator[AudioVoiceNewParamsBodyPrompt]("prompt"),
	)
}
```

Thus even if one never uses `AudioVoiceNewParams`, say, it is still referenced at runtime!

* * *

A perhaps natural response after reading the above discussion is to blame the problem on Go’s linker limitation and on the API generators that the Anthropic and OpenAI SDKs use. I do not agree–though certainly I accept that Anthropic and OpenAI are not completely to blame–for two main reasons.

First, as an end user of these SDKs, this situation is not acceptable regardless of the underlying cause. I do not expect to pull in every service type in the Anthropic and OpenAI SDKs and compile 300k lines of code if I simply wish to make a basic LLM call. Even if Go linker limitations and API code generators are ultimately to blame, Anthropic and OpenAI have a duty of care to work around well-known issues and ensure that their packages work as expected.

Second, OpenAI and Anthropic possess an army of immensely intelligent, untiring alien coders who ought to be able to easily fix such obvious issues. (In fact, after pointing Opus 5.5 at the second issue relating to `init` functions, it proposed a reasonable fix nearly immediately.) LLMs can be used not only to write *more* code, but also to write *higher quality*, *performant*, and *user-friendly* code. It is disappointing that we do not see more of the latter, especially from the frontier labs.

Edit: I posted this to [HN](https://news.ycombinator.com/item?id=50906767) where it got some attention. Several commenters suggested to just make HTTP calls directly. Indeed, once I discovered the issue I replaced the use of SDKs in the project with direct HTTP calls and my build became snappy once more. I still firmly believe that Anthropic and OpenAI must make their SDKs less chonky beasts.
