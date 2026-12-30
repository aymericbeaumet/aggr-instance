---
title: String operations are evil
link: https://boppreh.com/strings
source: hnrss-org
published: 2026-12-29T21:29:12Z
updated: 2026-12-29T21:29:12Z
first_seen: 2026-12-30T07:07:45.574221954Z
authors:
- BoppreH
content: extracted
html: 2026-12-29-string-operations-are-evil.html
remote_preview:
  url: https://boppreh.com/preview.png
---

Have you ever seen a CSV parser that's a bit *optimistic*?

```python
for line in csv_text.split('\n'):
    fields = line.split(',')
```

Or perhaps a junior developer following an old SQL tutorial:

```python
db.query(f'SELECT * FROM users WHERE email = "{email}"')
```

Or a seemingly innocent shell script that [destroys your backup if you have a file named `--delete`](https://news.ycombinator.com/item?id=51111566):

```bash
rsync -r * ~/my_backup
```

Or a hacker getting into private files:

```
https://example.com/query?filename=../../etc/passwd
```

Or a user causing havoc by naming themselves:

```html
<script>alert()</script>
```

OWASP [lists dozens of vulnerability categories under the umbrella term “injection”](https://owasp.org/Top10/2025/A05_2025-Injection/), with tens of thousands of CVEs. And those are just the security problems, not counting the plain bugs that corrupt data, [frustrate users](https://www.wsj.com/lifestyle/null-last-name-computer-scientists-forms-f0a43b08), waste developer time, and generally make things miserable.

We learned to work around the most glaring issues, until it seemed normal. I want you to break the cycle.

## Temptation

The problem begins with string manipulation looking easy. Compare the methods on a Python string:

```pycon
>>> [p for p in dir(str) if not p.startswith('__')]
['capitalize', 'casefold', 'center', 'count', 'encode', 'endswith', 'expandtabs', 'find', 'format', 'format_map', 'index', 'isalnum', 'isalpha', 'isascii', 'isdecimal', 'isdigit', 'isidentifier', 'islower', 'isnumeric', 'isprintable', 'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower', 'lstrip', 'maketrans', 'partition', 'removeprefix', 'removesuffix', 'replace', 'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split', 'splitlines', 'startswith', 'strip', 'swapcase', 'title', 'translate', 'upper', 'zfill']
```

With the methods on another important immutable datatype, the tuple:

```pycon
>>> [p for p in dir(tuple) if not p.startswith('__')]
['count', 'index']
```

Worse yet, strings have regular expressions, an immensely powerful tool. In theory [it could work just as well for any sequence type](https://github.com/boppreh/listregex):

```python
from listregex import search, optional
my_list = [0, 1, 3, 4]
pattern = [1, optional(2), 3]
search(pattern, my_list)
# Match(1, 3)
```

We just never bothered, because we've sold our souls to strings and it's easy to go with the flow. The username goes in the URL path. An empty option means that the default should be used. File paths are printed to stdout, one per line.

This embedding of values and choices, using the string as a communication channel, is a type of [in-band signaling](https://en.wikipedia.org/wiki/In-band_signaling). You can do it with other data structures too, but strings are particularly susceptible. They whisper to you: easy to input! Human readable! Keep the same type declaration!

The whispers make good points. How bad could it be?

## Case study

Let's take a concrete example: file paths.

```python
path = "my_dir/my_file.json"
```

That's a simple, straightforward string. What happens when you concatenate?

```python
path + "suffix"
# Might be useful to append .zip or .swp,
# but not much else.

path + "/my_other_file"
# Changes the meaning of "my_file.json" to
# treat it like a dir.

"../" + path
# Starts the path one level higher.

"other_dir/" + path
# Starts the path one level lower.

"." + path
# Starts the path at a hidden dir of the same name.

"prefix" + path
# Changes the first dir of the path to "prefixmy_dir".
```

That's a lot of meanings for a simple `+`! Unless you tightly control the operands, concatenating to a path is a gamble.

Back in 2015, Steam was [bitten by this operation](https://github.com/ValveSoftware/steam-for-linux/issues/3671) in their Linux uninstall script:

```bash
rm -rf "$STEAMROOT/"*
```

They hoped to concatenate `$STEAMROOT` (directory) + `/` (separator) + `*` (wildcard). However, a bug caused `$STEAMROOT` to be empty. So they got `rm -rf /*`, reinterpreting the separator as "root". And because of the wildcard, the root-preserving protections didn't trigger. It deleted all user files.

If the path were an *array* of names, instead of slash-separated, the empty path segment would have been an error.

Okay, but that's only one string operation. Surely there are useful ones that won't damn my soul? How about splitting?

```python
path.split("/")
# Make a list of names out of it. Sounds useful,
# until you remember that "/./../a///b/" is a
# valid path and that Windows uses "\". Sometimes.

path.split(".")
# Fails on `/etc/rc.d/`, `~/.config/kde.org/` (twice),
# `src/.gitignore`, `Mr. Smith's invoice.docx`.
```

Okay, let's try just testing the extension:

```python
path.endswith(".json")
# True
```

That looks like it's validating the file. But is it really? Well, the path might not even exist, or be a directory. It might not actually be JSON. If it is a valid JSON file, it's also a valid .yaml or .txt file, but the extension doesn't say that. And because extensions are short and not namespaced, it might be something completely unrelated that just picked the same 2-4 letters. What have we actually learned from it?

Let's not go into indexing characters (["character" can mean many things](https://stackoverflow.com/a/27331885), are you sure you know what you're getting back?).

Meanwhile, paths are littered with arbitrary limitations. Like `\n` randomly breaking Linux scripts, and [`con` being a forbidden name on Windows](https://superuser.com/questions/86999/why-cant-i-name-a-folder-or-file-con-in-windows) (with any extension or casing!). Actually, you can't even put an ISO 8601 timestamp in a Windows file name [because `:` is also forbidden](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file). Good luck naming your log files. Or reliably copying between case-sensitive and case-insensitive filesystems.

You might be okay with all that if you're using a terminal and entering literal paths everywhere. But how can you build a reliable automated system on top of this mess? And that's just paths. You'll likely interact with URLs, usernames, emails, shell arguments, stdout from other tools... Can you smell the sulfur already?

But at least strings are human readable, right? Well, sort of. I think "being able to visually compare them" is a pretty important requirement for readability. But here are *different* strings that could point to the *same file* in a hypothetical machine:

```python
"my_file.txt"
"./my_file.txt"
"../my_dir/my_file.txt"
"/tmp/my_dir/my_file.txt"
"other_dir/../my_file.txt"
"my_symlink"
"renamed_file.txt"
```

And conversely you can have *visually identical* paths that point to *different* files, because of...

## Unicode shenanigans

The Unicode standard is a miracle. It supports [175 scripts](https://en.wikipedia.org/wiki/Script_\(Unicode\)#List_of_encoded_scripts) and an astounding amount of cultural complexity mixed with unavoidable technical compromises.

If comparing things by eye is important to you, Unicode text is not the right medium. Here's a sample of the features you'll be fighting against:

1. [**Confusables**](https://util.unicode.org/UnicodeJsps/confusables.jsp): there are 74 different codepoints that can be confused with the letter "l", some of them pixel-identical. Things get worse when you add more characters (just ask rnicrosoft.com). And if you're looking for a good prank idea, ";" is a Greek question mark that freaks compilers out.
2. **Ligatures**: some codepoints are fancy ways of combining characters (like U+FB01 `ﬁ`), and when you add *font rendering* things get so complicated that you can encode a whole [video game](https://hackaday.com/2021/03/22/an-entire-game-inside-of-a-font/) or [LLM](https://fuglede.github.io/llama.ttf/).
3. [**Right-to-left override**](https://attack.mitre.org/techniques/T1036/002/): "ann‮cod.exe" actually ends in `.exe` (try selecting it!). This is a nasty one for defacing sites too.
4. **Invisible characters**: newlines on Windows (`\r\n`) differ from Linux (`\n`), tabs vs spaces, trailing whitespace. On macOS try `echo text > "hello.jpg "; open "hello.jpg "`, it'll *guess* the file type and open as text, but Finder obviously doesn't show the trailing space.
5. **Control characters**: [U+0007](https://en.wikipedia.org/wiki/Bell_character) makes a sound in some terminals, [U+0008](https://en.wikipedia.org/wiki/Backspace) erases the previous character, and [U+000B](https://stackoverflow.com/questions/3380538/what-is-a-vertical-tab) gives *vertical* separation. Thank ASCII for those.
6. [UTF-8 vs UTF-16, BOM, surrogate pairs](https://www.unicode.org/faq/utf_bom.html).
7. **Violated expectations**:
   - `'ß'.upper().lower() != 'ß'.lower()`
   - `"i".upper()` [depends on your locale](https://haacked.com/archive/2012/07/05/turkish-i-problem-and-why-you-should-care.aspx/)
   - `len("﷽") == 1`
   - `' '.isspace() == True`
   - a single line can stretch vertically with [z̴̨̜͎̣̦͈̥̙̹̞̐͊̽ȃ̷̞̹̈̽̄̍̓͒͆̚͝ļ̶̺̣̯̦̍g̴̱̐̍̅̓̃͐͝͝ơ̴̢̡̨̺̫̟̣̘͕͔̦̓̅͑̌̆̄](https://en.wikipedia.org/wiki/Zalgo_text)
   - `''.join(reversed('João')) == 'õaoJ'` (note where the accent goes)
8. \**gestures broadly at the [official sorting algorithm](https://www.unicode.org/reports/tr10/)*\*

Again, I'm not knocking the Unicode folks. They're doing a terrific job given the circumstances. But if you were reinventing filesystems today, would you really use this accursed thing to *uniquely identify files*? And then *join* them with separators? Might as well arrange the [fifteen "/" confusables](https://util.unicode.org/UnicodeJsps/confusables.jsp?a=%2F&r=None) into a big pentagram.

## Bad takes

At this point there's always grumbling about how it's the programmer's fault for not properly escaping values or having insufficient adversarial tests. But consider this:

1. Sometimes there is no escaping available. You can't ever have a slash in a file name, and while you can do `rm -- "$file"`, not every tool supports this. What should you do? Replacing/removing characters introduces ambiguity, and rejecting inputs makes the program randomly fail.
2. You now have “good” strings (fixed values, escaped, or validated) and “bad” strings (unverified, unescaped). How good is your documentation around these expectations, and how well do people follow it?
3. If you're using the type system to enforce it (nice!), do you have separate types for each escaping context? What is valid inside `<span>...</span>` can break when inside `title="..."`, even though they're both "HTML escaping".
4. These things nest, badly. Take this command:

   ```bash
   NO_PROXY=1 curl -qs --data @./my\ message.txt -- "https://user:password@example.com/user/${userid}/my%20message.txt"
   ```

   Random parts of it will be interpreted by the shell, others by cURL, or the filesystem, or the remote server. They each have their own encoding rules, nested. I count ten distinct separators and nine ways of escaping/tagging. It's *one command*. No, just no.
5. It might be safe *now*, but you're introducing new and exciting ways for future changes to fail.
6. "Return to ASCII!" [Replacing a Turkish letter with the ASCII equivalent has led to a murder-suicide.](https://web.archive.org/web/20100102064618/http://www.theinquirer.net/inquirer/news/1017243/cellphone-localisation-glitch) This is not the 80s anymore, people have higher expectations. Also, emojis.
7. The parser might be a person, and you can't patch that. Have you ever received an email from `"support@paypal.com" <somkp3282@outlook.com>`? That's a scammer using an email address as the sender's name, because it all gets concatenated together into the same area in the client. The real email might even be hidden because it couldn't fit.
8. Being easy-to-misuse is an undesirable property. And strings are very easy to misuse.

## Safe handling

I hope I have convinced you that strings can curse your project. But they shouldn't be avoided *everywhere*. You can't send chat messages without strings, or represent your name. That's fine. **Like Pandora's box, the evil remains contained *as long as you don't open the lid***.

My rule of thumb is that there are only three good string operations: encoding, decoding, and rendering (preferably to a bounded area). If you have JSON or another textual data format, treat it as opaque bytes. Any other operation from a "string" package or method is a code smell, from character counting to regex matching.

If you are *forced* to manipulate a string for compatibility reasons, like URLs, [try](https://pkg.go.dev/net/url) [to](https://developer.mozilla.org/en-US/docs/Web/API/URL/parse_static) [parse](https://docs.python.org/3/library/urllib.parse.html) [it](https://docs.rs/url/latest/url/) into a better data structure as early as possible, and otherwise operate on it infrequently and with paranoia.

If you're designing a new system interface, strive to always use robust structures. Arrays instead of comma-separated lists. IDs and metadata instead of document titles that become load-bearing. [Tagged unions](https://en.wikipedia.org/wiki/Tagged_union) instead of checking contents. Library calls instead of brittle shell invocations. Structured logging.

And on the dark days when you're tempted to be clever, succumbing to the whispers, stop and go pay your respects at the shrine of [Log4Shell](https://en.wikipedia.org/wiki/Log4Shell):

> Apache gave Log4Shell a CVSS severity rating of 10, the highest available score. The exploit was simple to execute and is estimated to have had the potential to affect hundreds of millions of devices.
>
> \[...\]
>
> According to Wiz and EY, the vulnerability affected 93% of enterprise cloud environments.
>
> \[...\]
>
> Cybersecurity company Tenable said the exploit was "the single biggest, most critical vulnerability ever," Ars Technica called it "arguably the most severe vulnerability ever" and The Washington Post said that descriptions by security professionals "border on the apocalyptic."

Please, be kind to your colleagues and your future self by not opening the damned box again.
