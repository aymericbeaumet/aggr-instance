---
title: 'C Appreciation: Curl'
link: https://aartaka.me/curl.html
source: hnrss-org
published: 2026-12-22T03:05:33Z
updated: 2026-12-22T03:05:33Z
first_seen: 2026-12-23T22:48:37.762340747Z
authors:
- todsacerdoti
content: extracted
html: 2026-12-22-c-appreciation-curl.html
remote_preview:
  url: https://aartaka.me/assets/curl.png
  alt: 'A thumbnail with a “://” curl logo in bright green in the center. Around it, the title “C headers: curl” and attributions to Artyom Bologov and aartaka.me are added.'
---

By Artyom Bologov

Oh, I see you disabled JavaScript. Keep up the good work, my fellow cleanweb person!

Notice that there might be trace amounts of JS, used for:

- Runnable JS code blocks
- Prettier email feedback form
- Random shuffling of “thought” cards in some posts.

JS is not required for use of the website though, it’s only enhancing the existing functionality.

![A thumbnail with a “://” curl logo in bright green in the center. Around it, the title “C headers: curl” and attributions to Artyom Bologov and aartaka.me are added.](https://aartaka.me/assets/curl.png)

So I’m making [my own Scheme implementation, Teeny Scheme](https://teenyscheme.aartaka.me). And, as any programming system, it has to have an HTTP client. I am not sure I want to implement networking myself, despite [having worked on a Web browser](https://github.com/atlas-engineer/nyxt/pulls?q=is%3Apr+state%3Aclosed+author%3Aaartaka). So I’d prefer to delegate the complicated stuff to some established library whose maintainers know their shit. Like libcurl, for example.

I’ve been following [Daniel Stenberg](https://mastodon.social/@bagder) for a while. He’s a perfect example of an Open Source maintainer. Caring, communicative, structured, and knowledgeable. I’d trust a library maintained by such person. And all its code too.

Right, the code! Having to write bindings to a significant part of libcurl… I do interact with its headers quite a bit. Had to look at the actual headers too. And was unable to get my eyes off them.

Turns out, curl headers contain some really fun hacks and bits of C wisdom! I will definitely use these in Teeny or any other C projects. But, before I do, I have to share them with y’all!

Code blocks in this post were stripped of backslashes used for line breaking in C macros. For readability and multi-format output friendliness. The code should be simple enough to understand where these backslashes were. In any way, this post is not a tutorial and you should not copy-paste code from some weirdo’s blog! Go consult actual headers for actual code!

## Methods in C!

So curl is actually all built around generic functions. Generic functions that C doesn’t have. Method dispatch simulation is pretty good though, all things considered. There are some hacks to it:

Method selection

Happens by dispatching over method keys, being `CURLOPT_*` enum members.

Argument polymorphism

Achieved through the only pre-C11 polymorphism mechanism: typed vararg fetching. [va\_arg](https://en.cppreference.com/c/variadic/va_arg) type argument in particular.

Argument count enforcement

Happens post-factum, via some smart macros

`curl_easy_setopt`, the most involved of the “methods,” deserves a separate copy-paste:

```
CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...)
{
  struct Curl_eapi_guard guard;
  CURLcode result;

  if(CURL_EAPI_ENTER(&guard, curl, easy_setopt, &result)) {
    struct Curl_easy *data = curl;
    va_list arg;

    va_start(arg, option);

    result = Curl_vsetopt(data, option, arg);

    va_end(arg);
    if(result == CURLE_BAD_FUNCTION_ARGUMENT)
      failf(data, "setopt 0x%x got bad argument", (unsigned int)option);
  }
  CURL_EAPI_LEAVE(&guard);
  return result;
}
```

curl\_easy\_setopt definition, all of it

So yeah, it gets the `CURLoption` method key, then builds `va_list`, and passes it to a `vsetopt` function with actual logic. Remember `vprintf`? Same pattern!

So yes, C can have methods too! Ugly and hacky, but methods nonetheless. I’m going to adopt that!

But okay, I promised headers yet delved into sources here. Fixing that, here’s macro magic from headers:

## Arity Check via Wrapper Macro

What made me look at the headers was actually this error message:

```
teeny/curl.c:314:97: error: macro "curl_easy_setopt" passed 4 arguments, but takes just 3
```

Don’t pass too much into curl APIs

So `curl_easy_setopt` is actually a macro?! How do they achieve both an ability to export it and be ABI-compatible with things, and the macro-enabled magic they apparently use? Well, turns out one can define a wrapper macro around a regular function:

```
// curl.h
#define curl_easy_setopt(handle,opt,param) curl_easy_setopt(handle,opt,param)
```

Wrapper macro for curl\_easy\_setopt

This is tautological, right? No, this has a clear use: it forces `curl_easy_setopt` to have exactly three arguments. Despite being a variadic function it was revealed to be above.

Another user for that is `tgmath.h`: it defines macros with names matching regular `math.h` functions. While resolving to these same functions whenever the time / type is right. Nice feature of the preprocessor!

## Curl Types

Semantically, `curl_easy_setopt` options only accept a restricted set of types. And they don’t really need more, I think? The types, as I structured them in my Scheme API:

Booleans

Expressed as C `long`-s, either 1 or 0.

Integers / offsets

Again, C `long` or `curl_off_t`.

Strings

Good old `char *`.

String lists.

curl-specific `struct curl_slist` structure, with its own API for appending new strings.

Function pointers

For callbacks in `*FUNCTION` options.

Other kinds of pointers

usually either `void *` or curl-specific structures.

This separation is useful, because method arguments are typed too! And, being raw variadic functions, these methods have no knowledge of which types to expect / enforce. There is a need for external system checking that. And there is one, hacked up with macros and integer literals. Literals in question:

```
// curl.h
#define CURLOPTTYPE_LONG          0
#define CURLOPTTYPE_OBJECTPOINT   10000
#define CURLOPTTYPE_FUNCTIONPOINT 20000
#define CURLOPTTYPE_OFF_T         30000
#define CURLOPTTYPE_BLOB          40000
/* ... */
#define CURLOPTTYPE_STRINGPOINT CURLOPTTYPE_OBJECTPOINT
#define CURLOPTTYPE_SLISTPOINT  CURLOPTTYPE_OBJECTPOINT
```

Type ranges

It’s actually smart: instead of defining type tags and assigning them to values or something… curl defines “ranges” of types and assigns methods to these ranges:

```
// curl.h
typedef enum {
  CURLOPT(CURLOPT_WRITEDATA, CURLOPTTYPE_CBPOINT, 1),
  CURLOPT(CURLOPT_URL, CURLOPTTYPE_STRINGPOINT, 2),
  CURLOPT(CURLOPT_PORT, CURLOPTTYPE_LONG, 3),
  /* ... */
  CURLOPT(CURLOPT_SSL_SIGNATURE_ALGORITHMS, CURLOPTTYPE_STRINGPOINT, 328),
  CURLOPT_LASTENTRY
} CURLoption;
```

CURLoption, using the CURLOPT(name, range, position) macro

So the mere position of the method in the `CURLoption` enumeration is its type tag. Whenever `curl_easy_setopt` gets a method key, it already knows what kind of argument to expect. For the virtue of its value belonging in a range!

```
#define curlcheck_string_info(info)
  (CURLINFO_STRING < (info) && (info) < CURLINFO_LONG &&
   (info) != CURLINFO_PRIVATE)
```

One of the type (range) checking macros

## GCC-specific Type Checking

[typecheck-gcc.h](https://github.com/curl/curl/blob/master/include/curl/typecheck-gcc.h) is included under a really scary `#if` statement checking that curl is indeed loaded under GCC. [Incidentally, it might also work on Clang too](https://stackoverflow.com/questions/38499462/how-to-tell-clang-to-stop-pretending-to-be-other-compilers), but hush!

This header is noisy and unreadable, including horrors like this `long`-typechecking expression:

```
// typecheck-gcc.h
(__builtin_types_compatible_p(__typeof__(expr), long) ||
 __builtin_types_compatible_p(__typeof__(expr), signed long) ||
 __builtin_types_compatible_p(__typeof__(expr), unsigned long) ||
 __builtin_types_compatible_p(__typeof__(expr), int) ||
 __builtin_types_compatible_p(__typeof__(expr), signed int) ||
 __builtin_types_compatible_p(__typeof__(expr), unsigned int) ||
 __builtin_types_compatible_p(__typeof__(expr), short) ||
 __builtin_types_compatible_p(__typeof__(expr), signed short) ||
 __builtin_types_compatible_p(__typeof__(expr), unsigned short) ||
 __builtin_types_compatible_p(__typeof__(expr), char) ||
 __builtin_types_compatible_p(__typeof__(expr), signed char) ||
 __builtin_types_compatible_p(__typeof__(expr), unsigned char))
```

All the types a compiler might pass to a long-requiring function (wait, where’s time\_t?)

Even more advanced, it has function type checking with some fallbacks and type fuzziness:

```
// typecheck-gcc.h
#define curlcheck_ioctl_cb(expr)
  (curlcheck_NULL(expr) ||
   curlcheck_cb_compatible((expr), curl_ioctl_callback) ||
   curlcheck_cb_compatible((expr), _curl_ioctl_callback1) ||
   curlcheck_cb_compatible((expr), _curl_ioctl_callback2) ||
   curlcheck_cb_compatible((expr), _curl_ioctl_callback3) ||
   curlcheck_cb_compatible((expr), _curl_ioctl_callback4))
typedef curlioerr (*_curl_ioctl_callback1)(CURL *, int, void *);
typedef curlioerr (*_curl_ioctl_callback2)(CURL *, int, const void *);
typedef curlioerr (*_curl_ioctl_callback3)(CURL *, curliocmd, void *);
typedef curlioerr (*_curl_ioctl_callback4)(CURL *, curliocmd, const void *);
```

Just use int and void \*, who cares?

Now, it might even be unclear what this `curlcheck_ioctl_cb` does. It checks the data for being type-compatible with fuzzy requirements for a certain callback. Underneath, it uses GCC `__builtin_types_compatible_p`, of course.

curlcheck\_NULL

`curlcheck_NULL` checks the expression for being `NULL`. Yes, C11 `_Generic` and [C23 `nullptr_t`](https://en.cppreference.com/c/language/nullptr) would fix that. But curl has to work on platforms not supporting these. So GCC hacks time it is!

```
#define curlcheck_NULL(expr)
  (__builtin_types_compatible_p(__typeof__(expr), __typeof__(NULL)))
```

curlcheck\_NULL definition

All to enable this ultimate monstrosity:

```
#define curl_easy_getinfo(handle, info, arg)
  __extension__({
      if(__builtin_constant_p(info)) {
        CURL_IGNORE_DEPRECATION(
          if(curlcheck_string_info(info))
            if(!curlcheck_arr((arg), char *))
              _curl_easy_getinfo_err_string();
          if(curlcheck_long_info(info))
            if(!curlcheck_arr((arg), long))
              _curl_easy_getinfo_err_long();
          if(curlcheck_double_info(info))
            if(!curlcheck_arr((arg), double))
              _curl_easy_getinfo_err_double();
          if(curlcheck_slist_info(info))
            if(!curlcheck_arr((arg), struct curl_slist *))
              _curl_easy_getinfo_err_curl_slist();
          if(curlcheck_tlssessioninfo_info(info))
            if(!curlcheck_arr((arg), struct curl_tlssessioninfo *))
              _curl_easy_getinfo_err_curl_tlssessioninfo();
          if(curlcheck_certinfo_info(info))
            if(!curlcheck_arr((arg), struct curl_certinfo *))
              _curl_easy_getinfo_err_curl_certinfo();
          if(curlcheck_socket_info(info))
            if(!curlcheck_arr((arg), curl_socket_t))
              _curl_easy_getinfo_err_curl_socket();
          if(curlcheck_off_t_info(info))
            if(!curlcheck_arr((arg), curl_off_t))
              _curl_easy_getinfo_err_curl_off_t();
          )
          }
      curl_easy_getinfo(handle, info, arg);
    })
```

curl\_easy\_getinfo wrapper macro (yet another one,) this time with typing

So what this `curl_easy_getinfo` wrapper macro does is:

- Check the type of the method, as seen in the [type partitioning section above](https://aartaka.me/curl.html#types).
- For each type, check the method argument having the matching (array) type.
- If it doesn’t match the type, call the warning function.
- But if everything’s fine, call the actual method at the end of this scary [GCC statement expression](https://gcc.gnu.org/onlinedocs/gcc/Statement-Exprs.html).

This warning function does nothing but warn you when you compile the call to it:

```
// typecheck-gcc.h
/* To define a new warning, use _CURL_WARNING(identifier, "message") */
#define CURLWARNING(id, message)
  static void __attribute__((__warning__(message)))
  __attribute__((__unused__)) __attribute__((__noinline__))
  id(void) { __asm__(""); }

CURLWARNING(_curl_easy_setopt_err_long,
            "curl_easy_setopt expects a long argument")
```

Poor person’s error hierarchy system

So, whenever you pass a wrong argument to a curl “generic,” it goes through a ton of layers of compilation and macros for checking:

- First it goes through the arity check function-like macro, ensuring you don’t provide too many / too ambiguous of an argument set to the method.
- Then it goes through the type checks, erroring whenever the provided value does not conform even to the widest approximation of the necessary type.
- And only after, at runtime, it gets the argument of a respective type and checks its value being appropriate.

## Backwards-compatibility Macros

This is horrible. I warned you! Some compilers don’t support the token concatenation operator `##` in preprocessor. And curl gets around that with a smart parsing hack:

```
// system.h
#  ifdef CURL_ISOCPP
#    define CURLINC_OFF_T_C_HLPR2(Val,Suffix) Val ## Suffix
#  else
#    define CURLINC_OFF_T_C_HLPR2(Val,Suffix) Val/**/Suffix
#  endif
```

Ugh!

The project is really committed to supporting many compilers and systems and supporting libraries. Laudable, even if it results in… that.

Another thing that curl does for backwards-compatibility is incompatibility being opt-in. Instead of forcing use of new APIs on users, curl gives a choice: either the old ugly things stay useable indefinitely, or you explicitly opt-in to using new stuff and get warnings about the old things. (This is a radical position not many commercial companies would survive these days.) All through user-definable macro `CURL_NO_OLDIES`, which guards some parts of curl headers:

```
// curl.h
#ifndef CURL_NO_OLDIES
/* ... */
```

Preface to some really ugly and old things one’d rather dispense of

Now, being aggressive about new stuff is fine too, sometimes. Especially if it’s a drop-in replacement for the old stuff. This macro, for example, politely routes the user of the old API right into the new one:

```
#ifndef CURL_ALLOW_OLD_MULTI_SOCKET
/* This macro below was added in 7.16.3 to push users who recompile to use
   the new curl_multi_socket_action() instead of the old curl_multi_socket()
*/
#define curl_multi_socket(x,y,z) curl_multi_socket_action(x,y,0,z)
#endif
```

You lose nothing by using curl\_multi\_socket\_action directly, so why not force it?

And then, a classic example of preparing for the future: padding the struct / enum with extra fields:

```
// curl.h
typedef enum {
  CURLE_OK = 0,
  CURLE_UNSUPPORTED_PROTOCOL,    /* 1 */
  CURLE_FAILED_INIT,             /* 2 */
  CURLE_URL_MALFORMAT,           /* 3 */
  /* ... */
  CURLE_UNRECOVERABLE_POLL,      /* 99 - poll/select returned fatal error */
  CURLE_TOO_LARGE,               /* 100 - a value/data met its maximum */
  CURLE_ECH_REQUIRED,            /* 101 - ECH tried but failed */
  CURL_LAST, /* never use! */

  CURLE_RESERVED115 = 115,       /* 115-126 - used in tests */
  CURLE_RESERVED116 = 116,
  CURLE_RESERVED117 = 117,
  CURLE_RESERVED118 = 118,
  CURLE_RESERVED119 = 119,
  CURLE_RESERVED120 = 120,
  CURLE_RESERVED121 = 121,
  CURLE_RESERVED122 = 122,
  CURLE_RESERVED123 = 123,
  CURLE_RESERVED124 = 124,
  CURLE_RESERVED125 = 125,
  CURLE_RESERVED126 = 126
} CURLcode;
```

13 fields left for the future!

Glib does a similar things with its “classes” (structs with benefits) by adding some reserved / unused fields to them. And then replacing them with actual fields whenever needed. This helps in preserving ABI compatibility for a really long time. For how long though? How soon will curl run out of its 114 error codes? Let’s wait and see.

## Summary

So yes, curl has generics implemented as enum-driven variadic functions checking types by comparing method keys to a certain range and then using GCC-specific macros to check arguments to these and additional macros to enforce arity of these methods which are variadic by definition. A mouthful, I know.

I mean, if C had proper methods and generics, like Common Lisp, a lot of this infrastructure would become immediately obsolete. But it’s C and we have to enjoy whatever we already have. So yes, curl approach is quirky, but it works everywhere. And that’s a virtue.

If it were for me, I’d rewrite everything in typecheck-gcc.h with [`_Generic` dispatch](https://en.cppreference.com/c/language/generic). But that’d immediately raise the requirements for curl compilation to C11+. So I realize why it’s done this way. And I accept it 😌

## Leave feedback! (via email)
