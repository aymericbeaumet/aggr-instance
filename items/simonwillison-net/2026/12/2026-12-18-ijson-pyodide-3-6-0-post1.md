---
title: ijson-pyodide 3.6.0.post1
link: https://simonwillison.net/2026/Dec/18/ijson-pyodide/
source: simonwillison-net
published: 2026-12-18T17:30:39Z
updated: 2026-12-18T17:30:39Z
first_seen: 2026-12-18T23:33:20.993076668Z
labels:
- datasette-lite
- json
- projects
- pyodide
- python
- webassembly
summary: 'Release: ijson-pyodide 3.6.0.post1 See alse re2-pyodide the other day - the ijson Python streaming JSON parser library doesn''t yet have a WebAssembly/Pyodide wheel on PyPI, so I''ve published this one as a stop-gap until they have their own. You can use it in pyproject.toml like this: dependencies = [ "ijson; sys_platform != ''emscripten''", "ijson-pyodide; sys_platform == ''emscripten''", ] Now that Datasette plugins work in Datasette Lite I keep finding dependencies like this that need a Pyodide wheel. Tags: pyodide, webassembly, python, projects, json, datasette-lite'
content: extracted
html: 2026-12-18-ijson-pyodide-3-6-0-post1.html
---

See alse [re2-pyodide](https://simonwillison.net/2026/Dec/17/re2-pyodide/) the other day - the [ijson](https://github.com/ICRAR/ijson) Python streaming JSON parser library doesn't yet have a WebAssembly/Pyodide wheel on PyPI, so I've published this one as a stop-gap until they have their own.

You can use it in `pyproject.toml` like this:

```
dependencies = [
    "ijson; sys_platform != 'emscripten'",
    "ijson-pyodide; sys_platform == 'emscripten'",
]
```

Now that Datasette plugins [work in Datasette Lite](https://simonwillison.net/2026/Nov/17/datasette-lite/) I keep finding dependencies like this that need a Pyodide wheel.
