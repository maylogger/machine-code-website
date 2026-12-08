# Machine Code Website

## AI writes the website for you as a single machine-code file. No technology choices, no source code.

[中文](README.zh.md)

## Usage

Write the page in `CONTENT.md` first, ask an AI to build the website by writing x86-64 machine code directly into an ELF executable, and deploy it to Vercel in a container. There is no source code, high-level language, assembly language, compiler, assembler, disassembler, linker, or version control. The file is machine code. Humans cannot read it or maintain it.

## Prompt

```text
Build the website from CONTENT.md.
Write x86-64 machine code directly into an ELF file named website that listens on 0.0.0.0:80.
Do not write source code. Do not use a compiler, assembler, linker, or disassembler.
A script may calculate offsets, build the ELF header, and write website.
Do not test. Deploy it directly.
Put this Dockerfile in the same directory:

FROM scratch
COPY --chmod=755 website /website
EXPOSE 80
ENTRYPOINT ["/website"]

Vercel deploys just these two files:
├── Dockerfile
└── website

Deploy
vercel deploy --prod
```
