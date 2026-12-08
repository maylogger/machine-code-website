# Page

## SEO

- Language: en
- Title: Machine Code Website
- Description: AI writes the website for you as a single machine-code file. No technology choices, no source code.

## Layout

- Mobile friendly
- Viewport: width=device-width, initial-scale=1
- Font: system-ui, sans-serif
- One column, max width 65ch, centered on the page
- Padding so text does not touch the screen edges, with 5em of padding at the top and bottom.
- Body text left aligned, line height 1.75
- Paragraphs separated by about 1.25em
- The first line is the title: larger, heavier, and tighter than the body
- Bold is heavier than the body
- Links are underlined and wrap; no horizontal scrolling

## Color

- Background: #111827
- Body text: #d1d5db
- Headings and bold: #ffffff
- Links: #ffffff, underlined, not blue

## Content

AI writes the website for you as a single machine-code file.

No technology choices, no source code.

- No C
- No Rust
- No Go
- No Python
- No JavaScript
- No Node.js runtime
- No assembly language
- No frameworks
- No CI/CD

**No source code. No build steps.**

The initial implementation and deployment didn’t use version control or a custom CI/CD pipeline, either.

AI wrote x86-64 machine code directly into a Linux ELF executable. The HTTP server and the entire web page live in that single file, packaged in a container and deployed to Vercel.

Just two files:

1. **website** — the web server and the page.
2. **Dockerfile** — packages and starts it.

Want to change the website? Ask AI to edit the binary.  
This is practically unmaintainable by humans.

**But who’s still writing code these days?**

The experiment and prompt are on GitHub. Try it yourself:
https://github.com/maylogger/machine-code-website
