---
title: "Compiler Compiler from Scratch — A Self-Hosting Parser Generator in C"
description: "A tiny self-hosting compiler compiler / parser generator written from scratch in C. BNF-like grammar in, working C parser out — yacc alternative for learning."
keywords: "compiler compiler, parser generator, self-hosting compiler, bootstrapping compiler, compiler construction, compiler design, formal grammar, BNF, syntax-directed translation, recursive descent parser, backtracking parser, lexical analysis, code generation, C transpiler, x86-64 assembly, yacc alternative, bison alternative, ANTLR alternative, educational compiler, mini language, reverse polish notation, self-referential program, metacompiler, compiler generator, language implementation, parsing techniques, open source, tutorial, documentation, GitHub, CompilerCompiler"
permalink: /
---

# Compiler Compiler from Scratch — A Self-Hosting Parser Generator in C

<sub>**English** | [日本語](README-jp.md)</sub>

<img src="top.png" alt="Compiler Compiler" width="300">

## Overview
This project is a tiny **compiler compiler** (also known as a **parser generator**): a tool
that reads a **BNF-like grammar definition** and produces a **C parser/compiler** for that grammar.

<!-- SEO intro added by setup-github-pages; review and adjust -->

If you have ever wanted to **build your own compiler from scratch** — design a
small **programming language**, understand how a **lexer**, **parser**, and
**code generator** fit together, or learn **compiler construction** by working
through a real **self-hosting / bootstrapping** example in plain **C** — this
educational **parser generator** is for you. Topics covered include
**BNF-like grammars**, **recursive descent parsing**, **backtracking**,
**parse-tree construction**, **C transpilation**, and **x86-64 assembly code
generation**, offered as a minimal, dependency-free alternative to
**yacc**, **bison**, and **ANTLR**.

<!-- /SEO intro -->

Similar in spirit to classic tools like **yacc**, **bison**, and **ANTLR**, but built entirely
from scratch in C with no external dependencies. It is a minimal, educational implementation
that demonstrates the core ideas behind **compiler construction**, **lexical analysis**, and
**syntax-directed translation**.

You can think of a compiler compiler as a "compiler generator." Instead of hand-writing a
**recursive descent parser** in C, you describe the grammar in a compact notation, and the
tool emits the C code that recognizes and processes that grammar — complete with
**backtracking**, **parse tree construction**, and **code generation**.

## Document

Detailed documentation: [https://t-ishii66.github.io/Understanding-CompilerCompiler/](https://t-ishii66.github.io/Understanding-CompilerCompiler/)

> **Note:** The detailed documentation is currently being updated. Some parts differ from the latest contents of this repository.

## The Self-Referential Story — A Bootstrapping Compiler
This repository is special because it is **self-referential** (also called **self-hosting**).

1. The file `t0.def` defines the grammar of the compiler compiler itself.
2. From that definition, we can create (by hand) the corresponding generated C source,
   which is stored as `t3.out.c`.
3. When you compile `t3.out.c`, you get the executable `ccgen`.
4. If you run `ccgen` on `t0.def`, it generates a new file `t4.out.c`.
5. `t4.out.c` is **bit-for-bit identical** to `t3.out.c`.

That is the mind‑bending part: the grammar `t0.def` defines **the compiler compiler itself**,
and the generated compiler can reproduce its own source code.

## Key Files
- `t0.def` — grammar definition that *describes this compiler compiler*.
- `t3.out.c` — the hand‑crafted C implementation corresponding to `t0.def`.
- `comcom.h` — runtime library used by all generated parsers.


## Reproduce the Self-Generation
Run the following commands to see the self-generation in action:

```sh
gcc t3.out.c -Wno-pointer-sign -o ccgen
./ccgen t0.def t4.out.c
diff t3.out.c t4.out.c
# (no differences)
```

If `diff` shows no differences, the self-reproduction succeeded.

## Why This Is Interesting
- **Self-hosting / bootstrapping compiler:** a system that defines itself is rare and fascinating — the compiler compiler can regenerate its own source code.
- **Educational value:** it demonstrates how **formal grammars** become working programs, making it ideal for learning **compiler design** and **language implementation**.
- **Compactness:** the runtime (`comcom.h`) is small and the output is simple, portable C — no dependencies on lex, flex, or yacc.
- **Multiple backends:** the included mini language shows how one grammar can target both **C transpilation** and **x86-64 native code generation**.

## Getting Started With Your Own Grammar
You can define a new grammar and generate a C parser from it. As an example,
let's create a **Reverse Polish Notation (RPN) converter** that transforms
infix expressions like `1+2*3` into postfix notation `1 2 3 * +`.

1. Write a grammar file `rpn.def`.
2. Generate a C parser:

```sh
./ccgen rpn.def rpn.c
gcc rpn.c -Wno-pointer-sign -o rpn
```

3. Test it with some input:

```sh
echo "1+2*3" | ./rpn
# Output: 1 2 3 * +

echo "(1+2)*3" | ./rpn
# Output: 1 2 + 3 *
```

## Example Grammar: `rpn.def`
Below is a complete `rpn.def` that converts infix arithmetic expressions to
Reverse Polish Notation. The key insight is that by changing the order of
`print()` and `call()`, we can output operators *after* their operands.

```def
START(RPN)
RPN     : EXPR { call(1); print("\n"); }
;

EXPR    : TERM EREST        { call(1); call(2); }
        | TERM              { call(1); }
;

EREST   : "+" TERM EREST    { print(" "); call(1); print(" +"); call(2); }
        | "-" TERM EREST    { print(" "); call(1); print(" -"); call(2); }
        | "+" TERM          { print(" "); call(1); print(" +"); }
        | "-" TERM          { print(" "); call(1); print(" -"); }
;

TERM    : FACTOR TREST      { call(1); call(2); }
        | FACTOR            { call(1); }
;

TREST   : "*" FACTOR TREST  { print(" "); call(1); print(" *"); call(2); }
        | "/" FACTOR TREST  { print(" "); call(1); print(" /"); call(2); }
        | "*" FACTOR        { print(" "); call(1); print(" *"); }
        | "/" FACTOR        { print(" "); call(1); print(" /"); }
;

FACTOR  : "(" EXPR ")"      { call(1); }
        | NUMBER            { call(1); }
;

NUMBER  : DIGIT+NUMBER      { call(1); call(2); }
        | DIGIT             { call(1); }
;

DIGIT   : "0" { print("0"); }
        | "1" { print("1"); }
        | "2" { print("2"); }
        | "3" { print("3"); }
        | "4" { print("4"); }
        | "5" { print("5"); }
        | "6" { print("6"); }
        | "7" { print("7"); }
        | "8" { print("8"); }
        | "9" { print("9"); }
;
END
```

The grammar handles operator precedence naturally: `*` and `/` bind tighter
than `+` and `-` because they are parsed at the `TERM` level, while `+` and `-`
are parsed at the `EXPR` level.

### A Trick for Left Associativity

The correct interpretation of `8-4-2` is to evaluate it from left to right as `(8-4)-2`, which in Reverse Polish Notation becomes `8 4 - 2 -`. However, the grammar of this compiler compiler has the following two constraints.

- **You cannot write left recursion.** Because what is generated is a recursive descent parser, if you write `EXPR : EXPR "-" TERM`, `_EXPR` keeps calling itself without reading even a single character of input.
- **You cannot write an alternative that reads nothing.** Every alternative needs at least one term and one action.

If you simply write it right-recursively as `EXPR : TERM "-" EXPR`, the parse tree takes the shape `8-(4-2)`, and the output also becomes `8 4 2 - -` (right-associative).

So, the "sequence of operators and terms" that follows the first term is read by the helper rule `EREST` (`TREST`), and its action outputs in the order **right-hand term → operator → remaining part**. The parse tree remains right-recursive, but the output takes a form where operators are fixed in order from the left. Since an alternative that reads nothing cannot be written, the end of the sequence is received by a "last one time" alternative such as `"+" TERM`.

```sh
echo "8-4-2" | ./rpn
# Output: 8 4 - 2 -

echo "100/10/5*2" | ./rpn
# Output: 100 10 / 5 / 2 *
```

Note that alternatives are tried from top to bottom, and the first one that succeeds is adopted. That is why `TERM EREST` is written before `TERM`, and `"+" TERM EREST` before `"+" TERM`. If you write the shorter alternative first, it succeeds there and the rest of the input is not read.

## Notes
- Most changes to output behavior should be made in the `.def` files.
- Runtime mechanics (backtracking, parse trees, output plumbing) live in `comcom.h`.

---

## The mini Language

This project includes a complete example language called **mini**.
It demonstrates how the same grammar can have different backends:
one targeting C, another targeting x86-64 assembly.

### Grammar (BNF-like)

```
PROGRAM   := STATEMENT*

STATEMENT := "var" NAME
           | "set" NAME EXPR
           | "input" NAME
           | "out" EXPR
           | "if" COND BLOCK
           | "while" COND BLOCK

BLOCK     := STATEMENT* "end"

COND      := EXPR ">" EXPR
           | EXPR "<" EXPR
           | EXPR "=" EXPR

EXPR      := TERM "+" TERM
           | TERM "-" TERM
           | TERM "*" TERM
           | TERM "/" TERM
           | TERM

TERM      := NAME | NUMBER

NAME      := [a-z]+
NUMBER    := [0-9]+
```

### Sample Code in the mini Language: `program.mini` (Fibonacci Sequence)

**`program.mini` is sample code written in the mini language.** The `.mini` extension indicates a source file of the mini language.

This sample reads `n` from standard input and outputs the `n`-th Fibonacci number. In the later steps, this file is passed to the converters `mini` / `mini-asm` to convert it into C or assembly.

```
var n
var i
var a
var b
var t

input n

set a 0
set b 1
set i 1

while i < n
set t a + b
set a b
set b t
set i i + 1
end

out b
```

### Two Backends

For the same mini language, two backend implementations are provided.

| Definition File | Target | Type |
|-----------------|--------|------|
| `mini.def` | C source code | Transpiler |
| `mini-asm.def` | x86-64 assembly | Compiler |

![The two-stage processing flow of the mini language](images/mini-pipeline.svg)

The processing is divided into two stages.

1. **Build the converter.** When you pass `mini.def` (or `mini-asm.def`) to the compiler compiler `ccgen`, the converter's C source `mini.c` (`mini-asm.c`) is generated. Compiling this with `gcc` produces the converter `mini` (`mini-asm`).
2. **Convert and run the mini language program.** When you pass `program.mini` to the converter's standard input, the C source `program.c` (or the assembly `program.s`) is written to standard output. Building this with `gcc` produces the executable `program`.

What `ccgen` reads is the grammar definition (`.def`); it does not read `program.mini` directly. In the figure, files written by hand are shown in white, generated files in gray, and executables in blue.

### Using mini.def (C Transpiler)

```sh
# Build the transpiler
./ccgen mini.def mini.c
gcc mini.c -Wno-pointer-sign -o mini

# Transpile the mini language program to C, then compile and run
./mini < program.mini > program.c
gcc program.c -o program
./program
```

### Using mini-asm.def (x86-64 Compiler)

```sh
# Build the compiler
./ccgen mini-asm.def mini-asm.c
gcc mini-asm.c -Wno-pointer-sign -o mini-asm

# Compile to assembly, then assemble and run (Linux x86-64)
./mini-asm < program.mini > program.s
gcc program.s -o program -no-pie
./program
```

---

## Appendix: File Reference

### Core Files

| File | Description |
|------|-------------|
| `t0.def` | Grammar definition for the compiler compiler itself |
| `t3.out.c` | Generated C source of the compiler compiler |
| `comcom.h` | Runtime library (parsing, backtracking, tree construction) |

### mini Language Files

| File | Description |
|------|-------------|
| `mini.def` | mini language grammar → C transpiler |
| `mini.c` | Generated transpiler source (from mini.def) |
| `mini-asm.def` | mini language grammar → x86-64 compiler |
| `mini-asm.c` | Generated compiler source (from mini-asm.def) |
| `program.mini` | Sample code written in the mini language (Fibonacci sequence) |

### Other Examples

| File | Description |
|------|-------------|
| `rpn.def` | Infix to Reverse Polish Notation converter (grammar) |
| `rpn.c` | Generated RPN converter source (from rpn.def) |

### Build Summary

```sh
# Build compiler compiler
gcc t3.out.c -Wno-pointer-sign -o ccgen

# Verify self-reproduction
./ccgen t0.def t4.out.c && diff t3.out.c t4.out.c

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
