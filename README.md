# markdown-hs

![Haskell](https://img.shields.io/badge/Haskell-5D4F85?style=flat&logo=haskell&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat&logo=markdown&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)
![GHC](https://img.shields.io/badge/GHC-9.10.3-5e5086?logo=haskell&logoColor=white)

![Release](https://img.shields.io/github/v/tag/leoweigl/markdown-hs)
![License](https://img.shields.io/github/license/leoweigl/markdown-hs)
![Repo Size](https://img.shields.io/github/repo-size/leoweigl/markdown-hs)
![Last Commit](https://img.shields.io/github/last-commit/leoweigl/markdown-hs)

A Markdown-to-HTML converter written from scratch in Haskell, without any
parsing libraries.

This started as a learning project to practice core Haskell concepts —
pattern matching, recursion, `Maybe`-based error handling, and simple
recursive parsing — by building something practical. It has grown into a
multi-stage processing pipeline with its own test suite.

## Example

Input (`input.md`):

````markdown
## Features

- **Bold** and *italic* text
  - nested lists
- `inline code`

```
main = putStrLn "Hello"
```
````

Output (`output.html`):

```html
<h2>Features</h2>
<ul>
<li>
<strong>Bold</strong> and <em>italic</em> text
<ul>
<li>
nested lists
</li>
</ul>
</li>
<li>
<code>inline code</code>
</li>
</ul>
<pre><code>main = putStrLn "Hello"</code></pre>
```

## Features

- Headings (`#` to `######`)
- **Bold** text (`**text**`)
- *Italic* text (`*text*`)
- Unordered lists (`- item`), including nested lists (2 spaces of indentation per level)
- Horizontal rules (`---` or `***`)
- Inline code (``Text with `code` in it``)
- Fenced code blocks (start/end a block with ```` ``` ````)

Anything that doesn't match a supported pattern is marked with an HTML
comment (`<!-- Error: invalid line -->`) instead of failing silently.

## How it works

`convert` (in `BlockProcessing.hs`) runs the input through a pipeline of
small, pure stages:

1. **Mark code blocks** — fenced blocks are detected first and rendered
   immediately. Each line is paired with a "protected" flag.
2. **Mark horizontal rules** — rules are rendered, but protected lines are
   skipped, so `---` inside a code block stays untouched.
3. **Mark list lines** — list items get their nesting level.
4. **Render lines** — headings, paragraphs and nested lists are turned into
   HTML; inline formatting is applied to unprotected text.

Resolving code blocks first and carrying the protected flag through every
later stage is what keeps fenced content safe from all other parsers.
Inline code uses the same idea on a smaller scale: code spans are split out
before bold/italic parsing runs.

## Requirements

- [GHC](https://www.haskell.org/ghc/) (tested with GHC 9.10.3)

## Build

```
ghc -Wall -outputdir build -o convert Main.hs
```

## Usage

```
./convert
```

(On Windows: `.\convert.exe`)

The program reads from `input.md` and writes the converted HTML to
`output.html` in the current directory. The paths are configured in
`Config.hs`.

See [`example.md`](./example.md) for a sample input file covering all
supported features — copy it to `input.md` to try it out:

```
cp example.md input.md
./convert
```

## Tests

`Tests.hs` contains a self-written test runner with input/expected-output
cases for every feature, including edge cases (unclosed code blocks,
skipped list levels, rules inside code blocks, invalid headings).

```
ghc -Wall -outputdir build -o tests Tests.hs
./tests
```

Each case prints `OK` or `ERROR` (with expected vs. actual output),
followed by a summary. Two cases are marked as known open issues and are
expected to fail for now (see below).

## Limitations

This is a learning project, not a full Markdown implementation. Notably
missing: links, ordered lists, and blockquotes.

Behavior worth knowing:

- Every non-empty line becomes its own paragraph; empty lines only separate
  blocks and produce no output.
- A blank line ends a list, so two lists separated by an empty line are
  rendered as two separate lists (CommonMark would render one "loose" list).
- A line with only the marker (`-` or `- `) is not a list item and is
  rendered as a paragraph.
- Nesting is based on indentation: one level per two leading spaces.

Known open issues (covered by failing tests):

- Bold or italic wrapping a code span (`` **`code`** ``) is not supported.
  The inline parsers run one after another, so this would need a single
  scanner that handles all markers together.
- Blank lines inside a list (see above).

## Documentation

The functions are documented with Haddock comments. To generate the HTML
documentation into `docs/` (ignored by git):

```
haddock --html -o docs Main.hs BlockProcessing.hs LineParsing.hs InlineFormatting.hs Validation.hs StringUtils.hs TagHelpers.hs Config.hs
```

## Project structure

- `Main.hs` — entry point: reads the input file, calls `convert`, writes the result
- `BlockProcessing.hs` — the `convert` pipeline and block-level handling (code blocks, horizontal rules, lists)
- `LineParsing.hs` — single-line parsing (headings, paragraphs, list content)
- `InlineFormatting.hs` — inline formatting (bold, italic, inline code)
- `Validation.hs` — checks for headings and list items, list nesting level
- `StringUtils.hs` — string helper functions
- `TagHelpers.hs` — HTML tag helpers
- `Config.hs` — file path configuration
- `Tests.hs` — test runner and test cases
