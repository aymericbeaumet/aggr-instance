---
title: We have protobuf at home
link: https://linkdd.github.io/blog/posts/2026-12-20-we-have-protobuf-at-home/
source: lobste-rs
published: 2026-12-20T21:15:44Z
updated: 2026-12-20T21:15:44Z
first_seen: 2026-12-21T22:56:50.768617745Z
authors:
- linkdd.github.io by linkdd
labels:
- c
- game-engine
- programming
summary: Comments
content: extracted
html: 2026-12-20-we-have-protobuf-at-home.html
remote_preview:
  url: https://linkdd.github.io/blog/img/image-b8j6qe.jpg
  alt: I wanna make my own engine
---

* * *

> Mom, can we have **protobuf** ?
>
> No. There is protobuf at home.
>
> protobuf at home:

```c
 1typedef struct [[proto::request("lobby.create")]] {
 2  STR_Owned display_name;
 3  STR_Owned password;
 4  Uint8     max_players;
 5} PROTO_LobbyCreateClientRequest;
 6
 7typedef struct [[proto::response("lobby.create")]] {
 8  Uint64 lobby_id;
 9} PROTO_LobbyCreateServerResponse;
10
11typedef struct [[proto::request("lobby.list")]] {
12  STR_Owned filter;
13} PROTO_LobbyListClientRequest;
14
15typedef struct [[proto::response("lobby.list")]] {
16  struct [[proto::array]] {
17    [[proto::items]] struct {
18      Uint64    id;
19      STR_Owned display_name;
20      Uint8     max_players;
21    } *items;
22
23    [[proto::count]] Uint32 count;
24  } lobbies;
25} PROTO_LobbyListServerResponse;
26
27typedef struct [[proto::request("lobby.join")]] {
28  Uint64    lobby_id;
29  STR_Owned password;
30} PROTO_LobbyJoinClientRequest;
31
32typedef struct [[proto::response("lobby.join")]] {
33  bool success;
34} PROTO_LobbyJoinServerResponse;
35
36typedef struct [[proto::request("lobby.leave")]] {
37  Uint64 lobby_id;
38} PROTO_LobbyLeaveClientRequest;
39
40typedef struct [[proto::response("lobby.leave")]] {
41  bool success;
42} PROTO_LobbyLeaveServerResponse;
```

* * *

## A project resurrected from the dead

Remember [Warmonger Dynasty](https://linkdd.github.io/blog/lists/warmonger-dynasty/)? No? That’s normal, I haven’t worked on it in years.

Long story short, I love Sid Meier’s Civilization, I love Age of Empires, and I love the Total War series (especially their Warhammer opus). And I wanted to make my own.

I started working with Unity, then got down the usual rabbit hole:

![I wanna make my own engine](https://linkdd.github.io/blog/img/image-b8j6qe.jpg)

At the time, my choice fell on C++ and SDL.

I then experimented with map generation: Perlin Noise, Voronoi, Wave Function Collapse, Cellular Automatons, etc. All of them led to unsatisfying results, so I ended up just playing **one more turn** of Civ6, aaaaand we’re 3 years later.

The game was supposed to be multiplayer, and I did wrote some naive network code, using `nlohmann::json` as the (de)serializer for the network messages.

Few weeks ago, I was once again experimenting with map generation, I’ll keep the details for a future article (seeing how active I am on my blog, see you in a decade), and got to this nice result:

![Sample map generation result](https://linkdd.github.io/blog/img/image-bf647f0d5d10ac5b11dc5a3cf95920840e3ce9df.png)

Perfect occasion to resurrect this project from the dead, right?

* * *

## We need to go deeper

Obviously, in the meantime, I got C++ fatigue, and rewrote my engine “Trollworks” in **C23**. The rabbit hole is never deep enough.

It’s based on SDL3, and its ecosystem. Its design is inspired by the lessons of [nullprogram.com](https://nullprogram.com), which means:

- an allocator interface to make my code generic over the allocation strategy
- arenas to make lifetime management easier
- owned strings (both `NUL` terminated and sized) and string views
- delegate memory management and allocations to the caller

To keep codestyle consistent, I decided to follow the naming conventions of SDL3 and its ecosystem: `NS_PascalCase(...)`. Ugly, verbose, but greppable.

I was also trying to avoid dependencies beyond SDL and ImGui as much as possible. This means:

- i wrote my own JSON parser
- i wrote my own Math library
- i wrote my own WaveFront (OBJ/MTL) parser
- …

For the network code, I wrote a simplified version of **msgpack** that I call **simplepack** (it’s mostly the same but with no extension support, only 64 bits integer and float sizes, strings and binaries are the same thing).

The idea was then to define structures in C for the network messages, and write the (de)serialization code, and then send this over the wire. Simple, easy, job done.

![Or is it?](https://linkdd.github.io/blog/img/image-nwm3kzzp1og51.jpg)

* * *

## Mom, can we have protobuf?

For those who don’t know, **Protocol Buffers** is a data specification language that can be used to generate (de)serialization code in many languages (C++, Go, Python, …).

But I already have C data structures that represent my network messages, surely I don’t need yet another language to describe what I already have? Can’t I just parse my C header file and generate the code myself?

Of course I can!

On the wire, each messages is laid out like this:

```text
1[uint32:   total message size                             ]
2[uint64:   message unique type id                         ]
3[uint8[]:  ... message payload encoded with simplepack ...]
```

On the receiving end:

- read 4 bytes, this is the allocation size for the whole message
- read message into newly allocated buffer
- 8 first bytes of the buffer are the message unique type id
- call the corresponding deserializer function
- call the message handler

**NB:** For security reasons, client messages are capped at 256 bytes, and server messages at 16MB (I will probably lower that number once I know how much space a map actually takes). The server is capped at 10k clients maximum, that’s 2.5MB maximum allocated if all 10k clients are malicious and try to DDoS me.

**NB2:** Why 10k clients max? Age of Empires 2 has around 20k concurrent players. If I’m half as successful as Age of Empires 2, I’m happy. That is, if I every finish and release this game, of course (I’ll probably be dead before).

So now, all I need is the actual (de)serialization code. And I’m lazy, I don’t want to write it myself. I’ll generate it.

* * *

## We have protobuf at home

*It’s the title of the article!*

Each message must be uniquely identified by a 64 bits identifier. A simple [FNV-1a](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function) hash function can do the trick, but the generator has to check that there is no collisions.

Each message structure will be annotated with a name, the generator will hash it and generate the constant for it.

C23 introduced a new syntax for [attributes](https://en.cppreference.com/c/language/attributes):

```c
1// before
2struct foo __attribute__(/* ... */) { /* ... */ };
3
4// after
5struct foo [[/* ... */]] { /* ... */ };
```

The difference is not only syntactic, the standard defines 2 types of attributes:

- **standard attributes:** `maybe_unused`, `noreturn`, …
- **implementation defined attributes:** `prefix::name`, like `gnu::hot`, `gnu::const`, …

Without `prefix::`? This is reserved by the standard. With `prefix::`, this is defined by the implementation. And the standard mandates that unknown attributes are to be ignored without causing an error.

**PERFECT!** This means I can introduce my own attributes (I’ll just have to turn off warnings with `-Wno-unknown-attributes`).

I’ll have an attribute to define a request, and one to define a response:

```c
1typedef struct [[proto::request("mymessage")]] {
2  // ...
3} MyRequest;
4
5typedef struct [[proto::response("mymessage")]] {
6  // ...
7} MyResponse;
```

The generator will check that for every request, there is a response with the same type identifier.

Structures are serialized as maps within **simplepack**. For arrays, I need more attributes:

```c
 1// this structure will be serialized as an array
 2struct [[proto::array]] {
 3  // this field determines the size of the array
 4  // it MUST be Uint32, otherwise the generator rejects it
 5  // simplepack uses Uint32 to encode array length
 6  [[proto::count]] Uint32 length;
 7
 8  // this field contains the items to serialize in the array
 9  [[proto::items]] T *items;
10};
```

The generator is written in Python, it uses [Tree Sitter](https://tree-sitter.github.io/tree-sitter/) to parse the header and extract the annotated structures.

**NB:** I first have to use a regex to turn the `[[...]]` syntax back to `__attribute__(...)` because Tree Sitter is not yet fully compliant with C23.

Then, I use the Jinja2 templating engine to render the (de)serialization code.

* * *

## It’s show time!

Given the following structure:

```c
1typedef struct [[proto::request("lobby.create")]] {
2  STR_Owned display_name;
3  STR_Owned password;
4  Uint8     max_players;
5} PROTO_LobbyCreateClientRequest;
```

The generator creates the following type identifier:

```c
1[[maybe_unused]] static constexpr Uint64 PROTO_LOBBY_CREATE_TYPEID = 1001069623663073221ULL;
```

The following serializer:

```c
 1static STR_Owned PROTO_SerializeLobbyCreateClientRequest(
 2  TW_Allocator a,
 3  const PROTO_LobbyCreateClientRequest *self
 4) {
 5  SPACK_Builder b;
 6  SPACK_InitBuilder(&b, a);
 7
 8  SPACK_AddUint64(&b, PROTO_LOBBY_CREATE_TYPEID);
 9
10  SPACK_BeginMap(&b);
11    SPACK_AddString(&b, STR_CreateViewFromLiteral("display_name"));
12    SPACK_AddString(&b, STR_CreateViewFromOwned((*self).display_name));
13
14    SPACK_AddString(&b, STR_CreateViewFromLiteral("password"));
15    SPACK_AddString(&b, STR_CreateViewFromOwned((*self).password));
16
17    SPACK_AddString(&b, STR_CreateViewFromLiteral("max_players"));
18    SPACK_AddUint64(&b, (Uint64)((*self).max_players));
19  SPACK_EndMap(&b);
20
21  SPACK_Document doc     = SPACK_Build(&b, a);
22  STR_Owned      payload = SPACK_DumpDocument(&doc, a);
23
24  SPACK_DeinitBuilder(&b);
25  SPACK_DeinitDocument(&doc);
26
27  return payload;
28}
```

And the following deserializer:

```c
 1static bool PROTO_DeserializeLobbyCreateClientRequest(
 2  [[maybe_unused]] TW_Allocator a,
 3  PROTO_LobbyCreateClientRequest *self,
 4  SPACK_Value *value
 5) {
 6  if (value == NULL || !SPACK_IsMap(value)) {
 7    return false;
 8  }
 9
10  {
11    SPACK_Value *value_0 = SPACK_GetMapStringKey(
12      value,
13      STR_CreateViewFromLiteral("display_name")
14    );
15
16    if (value_0 == NULL || !SPACK_IsString(value_0)) {
17      return false;
18    }
19
20    (*self).display_name = STR_Copy(a, SPACK_GetString(value_0));
21  }
22
23  {
24    SPACK_Value *value_0 = SPACK_GetMapStringKey(
25      value,
26      STR_CreateViewFromLiteral("password")
27    );
28
29    if (value_0 == NULL || !SPACK_IsString(value_0)) {
30      return false;
31    }
32
33    (*self).password = STR_Copy(a, SPACK_GetString(value_0));
34  }
35
36  {
37    SPACK_Value *value_0 = SPACK_GetMapStringKey(
38      value,
39      STR_CreateViewFromLiteral("max_players")
40    );
41
42    if (value_0 == NULL || !SPACK_IsUint64(value_0)) {
43      return false;
44    }
45
46    (*self).max_players = (Uint8)SPACK_GetUint64(value_0);
47  }
48
49  return true;
50}
```

More code is generated that integrates with my network code, all of it is generated as a single-file header library:

```c
1#define PROTO_CLIENT_SERDE_IMPL
2#include <generated/protocol/client-serde.h>
```

* * *

## Conclusion

That’s one rabbit hole done. Let’s see what the next one will be like.
