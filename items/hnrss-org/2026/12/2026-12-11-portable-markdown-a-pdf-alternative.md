---
title: Portable Markdown – A PDF Alternative
link: https://portablemarkdown.com/
source: hnrss-org
published: 2026-12-11T21:32:56Z
updated: 2026-12-11T21:32:56Z
first_seen: 2026-12-12T09:22:56.184573371Z
authors:
- tilt
content: extracted
html: 2026-12-11-portable-markdown-a-pdf-alternative.html
---

The pages cannot be laid out in this browser, which needs JavaScript and WebAssembly for it. The files are text all the same: read the [article](https://portablemarkdown.com/samples/article.pmd), the [report](https://portablemarkdown.com/samples/report.pmd), the [invoice](https://portablemarkdown.com/samples/invoice.pmd) or the [form](https://portablemarkdown.com/samples/form.pmd) as it is on disk.

The dark pane is the file as it is on disk. The white sheets are its pages, laid out in your browser by the reference implementation. Change the text and the pages follow. Download .pmd gives you the file with your changes. You can also drop a .pmd file on this page. It is read on your machine and sent nowhere.

## What a document can hold

The pieces of pages below are laid out in your browser from the samples, as the viewer above lays them out. Pick one to open its sample there.

Text

The body is Markdown, with attributes and directives for what Markdown has no syntax for, such as an id, a figure or a form field. A person reads it in any editor, and a program reads it with no extraction step and no OCR.

Style

A small subset of CSS: fonts, sizes, colours, margins, borders, padding, backgrounds, widths, columns, the size of the page, running headers, page numbers, and where pages break.

Fonts

The fonts are in the file, each as a section of its own, and the text is set in them and in nothing else. Nothing comes from outside the file, so nothing can go missing.

Pictures and drawings

PNG, JPEG and SVG, inside the file. An SVG drawing can be written as text, so a chart or a diagram is read and changed like the body. In a PDF exported from the file, a drawing made of shapes and paths in plain colours stays a drawing.

Tables

A column can say that it holds numbers or dates, and a cell can carry a formula, such as `is="qty * price"`. A checker confirms that each value is what its formula gives. Cells can be joined, a caption goes above or below, and header rows are repeated when a table goes on to another page. The style decides how a number is shown, such as 1.238,00, while the file keeps 1238.00.

Pages

The size of the page and its margins, running headers and footers with page numbers, page labels such as iv, and page references, such as `:page{of=why}`, which is how a table of contents gets its numbers. A heading stays with the paragraph after it, and a paragraph leaves no single line alone at the top or the foot of a page.

Columns

A block can be set in columns, balanced or filled one after another, with headings and tables that span them.

Layout

Layout is specified down to the rounding of each division, in whole numbers. A file can record where every word is, and anyone can lay it out again and compare the result byte for byte.

Forms

Fields are written in the body. The answers are in a section of their own, one to a line, so filling in a form moves nothing on the pages.

Comments

Notes, replies and highlights are a layer over the document, in their own section. Adding one changes no line and no page.

Signatures

A place for them is reserved in the file. How they work is not specified yet.

## What a program reads

The body is the document in the order it is read: its headings with their levels, its lists and tables, the description of each picture, its form fields and its links. A screen reader, a search index or a program that fills in forms takes them from there.

Here is the document open above, as a program reads it from the body alone. Change its text, and this follows.

The layout ties each word, picture, form field and link on a page to the part of the body it comes from, and marks where a passage in another language starts and ends. A PDF exported from the file is tagged from the body, in the same order and with the language of each passage, and its page numbers and running headers are marked as not being part of the text.

In the viewer, the text over each page can be selected, searched and read aloud, links can be reached with the keyboard, and form fields are real controls.

## PDF, SVG and JSON

The document open above can be exported in three forms, made in your browser from the file, which stays the source:

The reference implementation is a command, `pmd`, written in Rust, which checks a file and exports it as a PDF, as SVG pages or as JSON. It has no release yet, so it is built from its repository:

```
git clone --recurse-submodules https://github.com/portable-markdown/pmd-rs
cd pmd-rs
cargo run --release -p pmd-cli -- check spec/samples/report.pmd
cargo run --release -p pmd-cli -- pdf spec/samples/report.pmd report.pdf
cargo run --release -p pmd-cli -- svg spec/samples/report.pmd pages
cargo run --release -p pmd-cli -- json spec/samples/report.pmd
```

It also works the formulas of the tables out again (`recalc`), fills in form fields (`fill`), and writes the layout into the file (`record`).

## Put a document on your page

```
<script type="module" src="pmd-view.js"></script>

<pmd-view src="invoice.pmd"></pmd-view>
```

The element needs three files next to each other: `pmd-view.js`, `pmd.js` and `pmd.wasm`. They load nothing else.

Each page is drawn as a picture, so nothing in a document runs on your page. The text lies over the picture, so it can be selected, searched and read aloud, and links can be followed.

Add `panes="source pages"` to show the text of the file beside its pages, and `editable` to let a reader change it.

## Next to other formats

PDF

The page that every device already opens, and the file that a print shop asks for. A PMD file can be exported as a tagged PDF whenever one is needed.

Markdown

The plainest way to write text with headings, lists and links. The body of a PMD file is written in it.

CSS

How the web says what a document looks like. The style of a PMD file is a small part of it.

HTML

Text that reflows to fit the screen it is read on.

Typst and LaTeX

Typesetting of the highest quality, with mathematics, bibliographies and layouts written as programs. For a book or a thesis, they are the tools to reach for.
