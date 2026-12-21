---
title: It took me 13 years to build a successor to Excel VBA
link: https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor
source: hnrss-org
published: 2026-12-18T13:09:41Z
updated: 2026-12-18T13:09:41Z
first_seen: 2026-12-21T16:03:31.861627389Z
authors:
- fzumstein
labels:
- ai
- excel
- python
- vba
- xlwings
content: extracted
html: 2026-12-18-it-took-me-13-years-to-build-a-successor-to-excel-vba.html
remote_preview:
  url: https://www.xlwings.org/_astro/landing-page.BWhbOI0O.png
  alt: It took me 13 years to build a successor to Excel VBA
---

![xlwings Studio running a Python script in Excel that plots the penguin dataset with Seaborn](https://www.xlwings.org/_astro/landing-page.BWhbOI0O_Zuq5je.webp)

On December 15, 2013, almost exactly 13 years ago, I made the first commit to an open-source project I called xlwings. Back then, I was a financial analyst, mainly doing two things with Excel:

- I used VBA to automate reports
- I called MATLAB from Excel via its Spreadsheet Link, e.g., to run a Monte Carlo simulation

However, combining VBA and MATLAB was hard, and deploying the MATLAB code to other users was a nightmare: everyone needed the bulky MATLAB Runtime installed. This made me look for an open-source language that could do both parts: Excel automation and scientific computing. I picked Python, as it had pywin32 for Excel automation, NumPy for numerical computing, and a young library called pandas for data analysis.

Thirteen years later, I think xlwings Studio (formerly xlwings Lite) finally delivers what I was looking for. One reason it took so long was that I first had to understand that replacing VBA meant more than switching to Python.

If you’d rather try it than read about it, [install xlwings Studio](https://marketplace.microsoft.com/en-us/product/WA200008175) for free from Microsoft Marketplace. Otherwise, let’s start with what I was trying to replace.

## The four things VBA got right

The VBA language has barely changed since Excel 2000, yet it’s still hugely popular. It took off for four reasons:

1. **It comes with Excel.** You don’t have to install a separate programming environment before you can start.
2. **The code lives in the file.** Send someone the workbook and the automation goes with it.
3. **One language for everything.** With VBA, you can create macros, custom functions (a.k.a. user-defined functions or UDFs), event handlers, UserForms and add-ins.
4. **Beginner-friendly.** The macro recorder turns your clicks into code you can read, tweak and run again. Since VBA reads almost like English, even beginners can roughly make sense of what’s going on.

VBA has one severe issue, though: it isn’t secure because it has access to your whole computer. A single user could infect an entire company with malware just by opening a spreadsheet, which is why Microsoft now blocks macros in files from the internet by default. VBA still works, but it doesn’t run in Excel on the web, so Microsoft started looking for an alternative.

## Microsoft’s Odyssey

Over the years, Microsoft added other ways to program Excel: Power Query for data preparation, Office.js for add-ins, Office Scripts for automation, and Python in Excel to work more efficiently with data. However, each of these tools lacks at least one of VBA’s four strengths:

| Technology                          | Comes with Excel                                        | Code lives in the file           | One language for everything                                                     | Beginner-friendly             |
| ----------------------------------- | ------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------- | ----------------------------- |
| **VBA** Visual Basic                | ✅                                                       | ✅                                | ✅                                                                               | ✅ Macro Recorder              |
| **Power Query** M                   | ✅                                                       | ✅                                | ❌ Data import and transformation only                                           | ✅ Power Query Editor          |
| **Office.js** JavaScript/TypeScript | ❌ Requires a local Node.js installation for development | ❌ Code is hosted on a web server | ✅                                                                               | ❌ Requires a developer setup  |
| **Office Scripts** TypeScript       | ✅ Microsoft 365 only                                    | ❌ Stored in OneDrive             | ❌ No custom functions, event handlers or UserForms                              | ✅ Action Recorder             |
| **Python in Excel** Python          | ✅ Microsoft 365 only                                    | ✅                                | ❌ `=PY` notebook cells only: no native custom functions, no workbook automation | ✅ Copilot writes Python cells |

Each of these tools has its place, but even a simple workflow that spans file access, data analysis and workbook automation forces Excel users to combine several of them.

## My own Odyssey

xlwings 0.1.0 came out on March 19, 2014. On Windows, it talked to Excel via COM, and macOS support followed via AppleScript. xlwings let you read and write Excel ranges from Python with syntax close to VBA’s, e.g., `sheet["A1"].value = 1` instead of `sheet.Range("A1").Value = 1`. A VBA function called `RunPython` let you call a Python script from Excel. Later came custom functions and a VBA-based Excel add-in.

For a single developer working on their own machine, this worked well, and it still does: classic xlwings remains useful when you want Excel connected to a full local Python environment. The trouble starts when you give your workbook to someone else. They need Python, the right packages in the right versions, and the Python code, which lives in a separate file. That’s manageable for a team of four sitting at the same desk, but beyond that it quickly gets painful. On top of that, IT departments increasingly don’t want end users to have a full Python installation, and some block VBA entirely for security reasons. In these environments, classic xlwings isn’t an option.

So in 2022, I moved Python to the server. [xlwings Server](https://server.xlwings.org) lets you build an Office.js add-in that runs your Python code on your own server. Office.js add-ins are web apps that Excel loads from a web server and displays in a task pane. They run in a browser that’s built into Excel (WebView2 on Windows, WKWebView on macOS). With Excel on the web, they simply run in the same browser as Excel itself.

This solved the distribution problem: users share one Python environment, and updating the server updates the code for everyone. It also comes with single sign-on (SSO), so there are no credentials on the user’s machine or in the workbook.

Essentially, xlwings Server is Office.js with Python instead of JavaScript. That works well for centrally managed applications or when you don’t want users to see the source code, but it doesn’t feel like VBA. Analysts and engineers who can’t install Python locally have to push every change to the server and wait for it to deploy before they can test it. And since the code and its packages don’t travel with the workbook, an old workbook can break when the server’s packages are updated. Keeping workbooks on different package versions would mean running and maintaining a separate deployment for each, which is too complex for most companies. So I looked further.

## xlwings Studio

To make the VBA experience possible, I had to wait for a new technology called [WebAssembly](https://webassembly.org/) (Wasm), which arrived in browsers in 2017. It lets browsers run code written in languages other than JavaScript, including Python. Since Office.js add-ins run in a browser, this was exactly what I needed.

xlwings Server is already an Office.js add-in, so I could reuse most of its client side and replace the server with [Pyodide](https://pyodide.org), a Python distribution for Wasm that runs inside the add-in. Pyodide supports most scientific packages, such as NumPy, pandas and Matplotlib. It’s still young, but it already does serious work: Cloudflare, for example, runs its Python Workers on it. Now Python runs inside Excel instead of on a server. I released it as [xlwings Studio](https://studio.xlwings.org) (then called xlwings Lite) in March 2025 via Microsoft Marketplace, Excel’s add-in store. After a break to work on the second edition of my book [Python for Excel](https://www.xlwings.org/book), I spent most of 2026 making it as close to VBA as possible, so that it checks all four boxes.

### Checking all boxes

Let’s see how xlwings Studio is doing in the above table:

| Technology                | Comes with Excel                                                                                  | Code lives in the file | One language for everything | Beginner-friendly                                                                                                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **xlwings Studio** Python | Well, it doesn’t, but when IT deploys the add-in centrally, it feels like it for corporate users. | ✅                      | ✅                           | ✅ Wingman, an AI coding agent, writes reusable code into the workbook (see [below](https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor#wingman-the-coding-agent-for-excel)) |

1. **It comes with Excel.** xlwings Studio doesn’t ship with Excel, but IT can roll it out to everyone via the Microsoft 365 admin center, so it’s already there when employees open Excel. Retail users install the add-in from Excel’s add-in store with a single click—free and without registration. It works with Microsoft 365, Office 2021 and later, and even with the [free version of Excel on the web](https://excel.cloud.microsoft/).
2. **The code lives in the file.** Your Python code and `requirements.txt` are stored inside the workbook as add-in settings, a key-value store that Office.js gives every add-in and that Excel saves in the file. So unlike with VBA, the workbook can stay a regular `.xlsx` file. Send someone the workbook and, as long as they have the add-in, the automation and custom functions go with it, including the exact package versions it needs. The packages themselves aren’t stored in the workbook: they’re downloaded when you open it, and the browser caches them, so after the first time this is quick.
3. **One language for everything.** With Python, you can write [scripts](https://studio.xlwings.org/custom-scripts.html) (macros), [custom functions](https://studio.xlwings.org/custom-functions.html) (UDFs), and [event handlers](https://studio.xlwings.org/event-handlers.html). Instead of UserForms, there are App Mode and custom apps (more on them [below](https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor#feels-like-home-but-better)).
4. **You can start without knowing how to program.** Instead of the macro recorder, there’s [Wingman](https://studio.xlwings.org/wingman), a coding agent that you connect with your own API key from Anthropic, OpenAI, etc. You describe what you want and Wingman writes the Python code into the workbook, where you can read it, tweak it and run it again, just like a recorded macro. More on Wingman [below](https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor#wingman-the-coding-agent-for-excel).

Here’s what a script, a custom function and an event handler look like:

```python
import xlwings as xw
from xlwings import func, on, script


# Script: run it from a button or by pressing F5
@script
def hello_world(book: xw.Book):
    book.sheets[0]["A1"].value = "Hello xlwings!"


# Custom function: =HELLO("World")
@func
def hello(name):
    return f"Hello {name}!"


# Event handler: runs when B2:B20
# on the Inputs sheet changes
@on("sheet.changed", sheet="Inputs", range="B2:B20")
def inputs_changed(book: xw.Book, event: xw.Event):
    sheet = book.sheets["Inputs"]
    sheet["D2"].value = f"Last change: {event.address}"
```

However, I didn’t just want to match VBA’s capabilities: I wanted to give VBA users an upgrade.

### Feels like home, but better

If you’ve used the VBA editor, a lot will look familiar:

- **Editor:** like in the VBA editor, F5 runs your script. The editor itself is the one that powers VS Code, so you get a modern editing experience, including line numbers, which I assume are still on the VBA editor’s roadmap ([docs](https://studio.xlwings.org/editor.html)).
- **App Mode** (): instead of UserForms, [App Mode](https://studio.xlwings.org/app-mode.html) turns your scripts into forms in the task pane. For a fully custom UI, you can build a [custom app](https://studio.xlwings.org/custom-app.html) with HTML, CSS and JavaScript that calls your Python scripts.
- **Debugger** (): I first thought AI had made debuggers obsolete. Then I remembered how much stepping through code helped me learn to program, and since xlwings Studio is used at several universities, I built one anyway ([docs](https://studio.xlwings.org/debugging.html)).
- **Files:** like with VBA, you can work with local files and folders. In desktop Excel on Windows, you can mount local folders, and on any platform, you can import files and folders via drag and drop and export the results ([docs](https://studio.xlwings.org/files.html)).
- **Trust prompt:** like VBA’s “Enable Content” bar, xlwings Studio asks whether you trust a workbook before it runs its code. Once you trust it, it only asks again when the code changes ([docs](https://studio.xlwings.org/security.html)).

And here’s what VBA never had:

- **Plugins** (): sharing code is one of VBA’s biggest gaps: `.xlam` add-ins are global, unversioned and hard to install. Office Scripts tried to fix this by storing scripts in OneDrive instead of the workbook, but sharing them with colleagues is so cumbersome that some users [go back to VBA macros](https://www.reddit.com/r/excel/comments/1rroi5q/best_way_to_share_office_scripts/). An xlwings Studio plugin is a regular Python package that automatically registers its scripts and custom functions when you add it to `requirements.txt`, so the workbook itself needs no code. And since plugins are versioned, each workbook can use the version it needs ([docs](https://studio.xlwings.org/plugins.html)).
- **Python’s ecosystem:** instead of writing everything yourself in VBA, use pandas, Matplotlib, or any other Pyodide-compatible package by adding it to `requirements.txt`.
- **Notebooks** (): this is similar to Jupyter notebooks: explore data and prototype code or simply analyze the data in a workbook with interactive charts created with Plotly ([docs](https://studio.xlwings.org/notebooks.html)).
- **Tests** (): VBA has no built-in way to write tests. xlwings Studio comes with a [pytest](https://docs.pytest.org/) runner, so you can write automated tests for your code and the workbook ([docs](https://studio.xlwings.org/tests.html)).
- **Type checking and formatting** (): [Ty](https://docs.astral.sh/ty/) checks your code as you type and flags problems such as undefined names or wrong argument types before you run it. It also powers autocompletion, Go to Definition and Rename Symbol. [Ruff](https://docs.astral.sh/ruff/) formats your code and sorts your imports with Shift+Alt+F, something you have to do by hand in VBA.
- **Security:** unlike VBA, the code runs in the browser’s sandbox, so it can’t run programs on your computer.

### Wingman, the coding agent for Excel

![Wingman writing Python code in xlwings Studio](https://www.xlwings.org/_astro/wingman.D1IfEBER_Zsp1wi.webp)

To get a job done, AI agents in Excel, such as Microsoft’s Copilot, have to work across the disconnected tools from the table above, for example Power Query to get the data, Python in Excel to analyze it, and Office Scripts to automate the workbook. Wingman doesn’t have this problem because everything is Python, from querying data on S3 with DuckDB to creating a PowerPoint presentation with python-pptx.

Also, as of today, Copilot can’t even create an Office Script: it can only print the code in the chat, so you have to copy it into the Code Editor yourself. Wingman can do everything in xlwings Studio that you’d do manually, from creating new modules and writing code to installing packages and running your tests.

Wingman writes reusable Python code: scripts, custom functions and notebooks that are saved in your workbook. You can read the code, rerun it without using AI tokens, and share it with the workbook.

It also processes large datasets and whole folders of files locally in xlwings Studio, without uploading every file to the AI model. And if your data can’t leave the company, you can connect it to a self-hosted LLM. To see it in action, [watch the Wingman demo](https://www.youtube.com/watch?v=P4uuDqyYxqA).

Building Wingman also showed me that the xlwings API wasn’t good enough. An agent can only do what its API lets it do, and to compete with tools like Claude for Excel, which write Office.js code directly, Wingman needed much more of Excel’s object model. So I’ve added a whole bunch of features that were on the xlwings issue tracker for a decade: PivotTables, conditional formatting, data validation, borders, and many more. Since they’re part of xlwings, they also work with classic xlwings on Windows and macOS.

However, Excel’s object model is huge, and I couldn’t possibly implement everything in a nice API. So for whatever xlwings doesn’t cover yet, xlwings Studio gives you access to the full [Office.js Excel API](https://studio.xlwings.org/officejs.html) from Python:

```python
import xlwings as xw

@xw.script(name="Color Sales tab")
async def color_sales_tab(book: xw.BookAsync):
    async with book.officejs() as ctx:
        sales = ctx.workbook.worksheets.getItem("Sheet1")
        sales.tabColor = "#C00000"
        await ctx.sync()

        sales.load("name,tabColor")
        sheets = ctx.workbook.worksheets
        sheets.load("items/name")
        await ctx.sync()
```

The Office.js API is ugly as hell, but that isn’t a big deal anymore when AI writes the code: Wingman knows it well and only falls back to it when the native xlwings API doesn’t cover a feature. This means that Wingman can do anything in your workbook that Claude for Excel can do, since both have access to the same API.

### Limitations

Running Python in the browser comes with trade-offs:

- **Web requests:** browsers block requests to servers that don’t explicitly allow them via CORS headers, a limitation that Office Scripts share. Public APIs like GitHub often allow them; otherwise, you need a [CORS proxy](https://studio.xlwings.org/web-requests.html), which is built into the [self-hosted version of xlwings Studio](https://studio.xlwings.org/self-hosting.html).
- **Databases:** browsers can’t open TCP/IP connections, so you can’t connect directly to databases like PostgreSQL or SQL Server. The self-hosted version of xlwings Studio solves this with a built-in database gateway, allowing you to use SQLAlchemy and pandas directly for database queries.
- **Memory:** Pyodide can use up to 4 GB in total, and a single NumPy array is limited to 2 GB.
- **Performance:** code runs in a single thread, and packages with C or Rust extensions need a special build for Pyodide. This also means you can’t start threads or processes in your own code (`threading` or `multiprocessing` modules).

A word on licensing: the xlwings library is open source under the BSD 3-clause license. xlwings Studio itself is closed source, but it’s free from Microsoft Marketplace for both private and business use. Only the [self-hosted version](https://studio.xlwings.org/self-hosting.html) requires a [paid plan](https://www.xlwings.org/pricing). And since Wingman uses your own API key, you pay your AI provider directly.

## Conclusion

Thirteen years ago, I thought replacing VBA meant switching to Python. It turned out I also had to keep what made VBA great: nothing to install, the code in the workbook, one language for everything and an easy start. And I was convinced that you’d always need a local Python installation. I was wrong; it just took a while for the technology to catch up.

[Install xlwings Studio](https://marketplace.microsoft.com/en-us/product/WA200008175) for free and let me know what you think in the comments below.
