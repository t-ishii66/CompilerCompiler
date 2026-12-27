---
title: "Compiler Compiler from Scratch — A Self-Hosting Parser Generator in C"
description: "A tiny self-hosting compiler compiler / parser generator written from scratch in C. BNF-like grammar in, working C parser out — yacc alternative for learning."
keywords: "compiler compiler, parser generator, self-hosting compiler, bootstrapping compiler, compiler construction, compiler design, formal grammar, BNF, syntax-directed translation, recursive descent parser, backtracking parser, lexical analysis, code generation, C transpiler, x86-64 assembly, yacc alternative, bison alternative, ANTLR alternative, educational compiler, mini language, reverse polish notation, self-referential program, metacompiler, compiler generator, language implementation, parsing techniques, open source, tutorial, documentation, GitHub, CompilerCompiler"
lang: en
permalink: /
---

# Compiler Compiler from Scratch — A Self-Hosting Parser Generator in C

<sub>**English** | [日本語](README-jp.md)</sub>

<img src="top.jpg" alt="Compiler Compiler" width="800">

## Overview
This project is a tiny **compiler compiler** (also known as a **parser generator**).
That is, it is a tool that reads a **BNF-like grammar definition** and produces a **C parser/compiler** for that grammar.

<!-- SEO intro added by setup-github-pages; review and adjust -->

"I want to **build my own compiler** from scratch." "I want to understand how **lexical analysis**, **parsing**, and **code generation** fit together." "I want to learn how **self-hosting** and **bootstrapping compilers** work through a small but real example." ── This is an **educational compiler compiler** for people like that. Topics covered include **BNF-like grammar definitions**, **recursive descent parsers**, **backtracking**, **parse-tree construction**, **transpilation to C**, and **x86-64 assembly generation**, using as its subject a minimal, dependency-free implementation that serves as an alternative to **yacc**, **bison**, and **ANTLR**.

<!-- /SEO intro -->

Similar in spirit to classic tools like **yacc**, **bison**, and **ANTLR**, but it has no external dependencies at all and is built from scratch in C. It is a minimal, educational implementation that demonstrates the core ideas behind **compiler construction**, **lexical analysis**, and **syntax-directed translation**.

You can think of a compiler compiler as "a compiler that generates compilers." Instead of hand-writing a **recursive descent parser** in C, you describe the grammar in a compact notation, and the tool emits the C code that recognizes and processes that grammar — complete with **backtracking**, **parse tree construction**, and **code generation**.

## Document

GitHub Pages for this repository: [https://t-ishii66.github.io/CompilerCompiler/](https://t-ishii66.github.io/CompilerCompiler/)

Detailed documentation: [https://t-ishii66.github.io/Understanding-CompilerCompiler/](https://t-ishii66.github.io/Understanding-CompilerCompiler/)

## The Self-Referential Story — A Bootstrapping Compiler
This repository is special because it is **self-referential** (also called **self-hosting**).

1. The file `t0.def` defines the grammar of the compiler compiler itself.
2. From that definition, we can create (by hand) the corresponding generated C source, which is stored as `t3.out.c`.
3. When you compile `t3.out.c`, you get the executable `ccgen`.
4. If you run `ccgen` on `t0.def`, it generates a new file `t4.out.c`.
5. `t4.out.c` is **bit-for-bit identical** to `t3.out.c`.

That is the mind‑bending part. The grammar `t0.def` defines **the compiler compiler itself**, and the generated compiler can reproduce its own source code.

## Key Files
- `t0.def` — grammar definition that *describes this compiler compiler*.
- `t3.out.c` — the hand‑crafted C implementation corresponding to `t0.def`.
- `comcom.h` — runtime library used by all generated parsers.


## Reproduce the Self-Generation
Run the following commands to see the self-generation in action.

```sh
gcc t3.out.c -Wno-pointer-sign -o ccgen
./ccgen t0.def t4.out.c
diff t3.out.c t4.out.c
# (no differences)
```

If `diff` shows no differences, the self-reproduction succeeded.

## Why This Is Interesting
- **Self-hosting / bootstrapping compiler:** a system that defines itself is rare and fascinating — this compiler compiler can regenerate its own source code.
- **Educational value:** it demonstrates how **formal grammars** become working programs, making it ideal for learning **compiler design** and **language implementation**.
- **Compactness:** the runtime (`comcom.h`) is small and the output is simple, portable C — no dependencies on lex, flex, yacc, and so on.
- **Multiple backends:** the included mini language shows how one grammar can target both **C transpilation** and **x86-64 native code generation**.

## Appendix

### Explanatory Documents

As examples of writing your own grammar with the compiler compiler, there are the following two documents.

| Document | Contents |
|---|---|
| [Starting With Your Own Grammar: A Reverse Polish Notation Converter](docs/en/rpn.md) | How to build `rpn.def` and its full text, the order of output produced by `print()` / `call()`, operator precedence, and how to write left associativity without using left recursion |
| [The mini Language](docs/en/mini-language.md) | The grammar of the sample language mini, the sample code `program.mini`, the two backends (C version and x86-64 version), example translation output, and limitations |

### File Reference

#### Core Files

| File | Description |
|------|-------------|
| `t0.def` | Grammar definition for the compiler compiler itself |
| `t3.out.c` | Generated C source of the compiler compiler |
| `comcom.h` | Runtime library (parsing, backtracking, tree construction) |

#### rpn Files

| File | Description |
|------|-------------|
| `rpn.def` | Infix to Reverse Polish Notation converter (grammar) |
| `rpn.c` | Generated RPN converter source (from rpn.def) |

#### mini Language Files

| File | Description |
|------|-------------|
| `mini.def` | mini language grammar → C transpiler |
| `mini.c` | Generated transpiler source (from mini.def) |
| `mini-asm.def` | mini language grammar → x86-64 compiler |
| `mini-asm.c` | Generated compiler source (from mini-asm.def) |
| `program.mini` | Sample code written in the mini language (Fibonacci sequence) |

### Build Summary

```sh
# Build the compiler compiler
gcc t3.out.c -Wno-pointer-sign -o ccgen

# Verify self-reproduction
./ccgen t0.def t4.out.c && diff t3.out.c t4.out.c

# Build the Reverse Polish Notation converter
./ccgen rpn.def rpn.c && gcc rpn.c -Wno-pointer-sign -o rpn

# Build the mini language transpiler
./ccgen mini.def mini.c && gcc mini.c -Wno-pointer-sign -o mini

# Build the mini language x86-64 compiler
./ccgen mini-asm.def mini-asm.c && gcc mini-asm.c -Wno-pointer-sign -o mini-asm
```

---

## Credits

Source code on GitHub: [https://github.com/t-ishii66/CompilerCompiler](https://github.com/t-ishii66/CompilerCompiler)

Original source code from Interface Magazine 1995/12, CQ Publishing Company.

Copyright(C) 2026 t-ishii66. All rights reserved. Unless otherwise noted, this applies to all files in this repository.

---

## Keywords

compiler compiler, parser generator, self-hosting compiler, bootstrapping compiler,
compiler construction, compiler design, formal grammar, BNF, syntax-directed translation,
recursive descent parser, backtracking parser, lexical analysis, code generation,
C transpiler, x86-64 assembly, yacc alternative, bison alternative, ANTLR alternative,
educational compiler, mini language, reverse polish notation, self-referential program,
metacompiler, compiler generator, language implementation, parsing techniques

---
Enjoy exploring how a compiler can define itself.
