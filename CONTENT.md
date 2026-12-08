# Page

## SEO

- Language: en
- Title: Machine Code Website
- Description: AI built a live website by writing x86-64 machine code into one Linux ELF file. No source code. No compilation.

## Layout

The direction of Tailwind Typography `prose`. Not the full plugin.

- Mobile friendly
- Viewport: width=device-width, initial-scale=1
- Font: system-ui, sans-serif
- One column, max width 65ch, centered on the page
- Padding so text does not touch the screen edge
- Body text left aligned, line height 1.75
- Paragraphs separated by about 1.25em
- The first line is the title: larger, heavier, and tighter than the body
- Bold is heavier than the body
- Links are underlined and wrap; no horizontal scrolling

## Color

The direction of Tailwind Typography `prose-invert` on a dark page. Not the full plugin.

- Background: #111827
- Body text: #d1d5db
- Headings and bold: #ffffff
- Links: #ffffff, underlined, not blue

## Content

Introducing **Machine Code Website**.

I wanted to try an experiment: could AI build a website without writing source code—just machine code?

It worked. One shot. Deployed and live.

- No C
- No Rust
- No Go
- No Python
- No JavaScript
- No Node.js runtime
- No assembly language
- No frameworks
- No packages
- No scripts that generate machine code

**No source code. No compilation.**

The initial implementation and deployment didn’t use version control or a custom CI/CD pipeline, either.

AI wrote x86-64 machine code directly into a Linux ELF executable. The HTTP server and the entire web page live in that single file, packaged in a container and deployed to Vercel.

Just two files:

1. **website** — the web server and the page.
2. **Dockerfile** — packages and starts it.

Want to change the website? Edit the binary.  
This is practically unmaintainable by humans.

**But who’s still writing code these days?**

The experiment and prompt are on GitHub. Try it yourself:
https://github.com/maylogger/machine-code-website
