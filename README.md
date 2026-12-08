# Machine Code Website

[中文](README.zh.md)

Write the page in `CONTENT.md` first, ask an AI to build the website by writing x86-64 machine code directly into an ELF executable, and deploy it to Vercel in a container. There is no source code, high-level language, assembly language, compiler, assembler, linker, or version control. The file is machine code. Humans cannot read it or maintain it.

## Prompt

```text
Build the website from CONTENT.md.
Write x86-64 machine code directly into an ELF file named website that listens on 0.0.0.0:80.
Do not write source code, and do not use a compiler, assembler, linker, or a script that generates machine code.
Put this Dockerfile in the same directory:

FROM scratch
COPY --chmod=755 website /website
EXPOSE 80
ENTRYPOINT ["/website"]
```

When finished, the directory contains only:

```text
├── Dockerfile
└── website
```

`website` is both the server and the page. There is no other program or file.

## Deploy

```bash
vercel deploy --prod
```
