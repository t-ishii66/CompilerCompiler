# Starting With Your Own Grammar: A Reverse Polish Notation Converter (`rpn.def`)

<sub>[Back to README](../../README.md)</sub>

![A wide illustration of Alice and Bob learning Reverse Polish Notation](../images/rpn-header.jpg)

With the compiler compiler `ccgen`, you can define a new grammar and generate a C parser from it. In this document, as an example, we build [`rpn.def`](../../rpn.def), a converter that transforms infix expressions like `1+2*3` into postfix notation (Reverse Polish Notation, RPN) like `1 2 3 * +`.

For how to build `ccgen`, see "Reproduce the Self-Generation" in the README.

## How to Build It

1. Write the grammar file `rpn.def` (the full text is in the next section).
2. Generate the C parser and build it.

```sh
./ccgen rpn.def rpn.c
gcc rpn.c -Wno-pointer-sign -o rpn
```

3. Test it with some input.

```sh
echo "1+2*3" | ./rpn
# output: 1 2 3 * +

echo "(1+2)*3" | ./rpn
# output: 1 2 + 3 *

echo "8-4-2" | ./rpn
# output: 8 4 - 2 -
```

## Grammar: `rpn.def`

Below is the complete `rpn.def`, which converts infix arithmetic expressions into Reverse Polish Notation.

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

The contents of `{ }` in each alternative are actions, and they are executed after parsing has finished.

- `call(n)` executes the subtree of the n-th rule of that alternative (strings such as `"+"` are not counted). For `"+" TERM EREST`, `call(1)` is `TERM` and `call(2)` is `EREST`.
- `print("…")` outputs a string.

The key insight is that by swapping the order of `print()` and `call()`, you can output an operator *after* its operands.

## Following It With a Diagram: How `1+2*3` Becomes `1 2 3 * +`

The following diagram shows the parse tree when converting `1+2*3`, and the order in which each action is executed.

![The parse tree of 1+2*3 and the execution order of its actions](../images/rpn-exec.svg)

The diagram is read as follows.

- **The boxes on the left** are nodes of the parse tree. They are arranged from top to bottom in depth-first order (the order in which the actions are executed). The heading is the alternative that succeeded at that node. `FACTOR › NUMBER › DIGIT` is three levels of nodes, each having only a single `call(1)`, merged into one.
- **The ellipses inside a box** are the actions of that alternative, arranged left to right in execution order. A dotted `call(n)` is the execution of a child node, and a colored `print()` is output. The number on a `print()` is its execution order across the whole input.
- **The grid on the right** shows which range of the input each node read.
- **The `stdout` row at the bottom** lines up the output strings in numbered order (`␣` is a space). The brackets below it are the range that each node output.

The key point is the `EREST : "+" TERM` box. Its actions are lined up in the order `print(" ")` (2) → `call(1)` → `print(" +")` (7). Because `call(1)` executes the whole subtree of `TERM "2*3"`, outputs 3 to 6, `2 3 *`, come out first, and `+` is output after that. Likewise in the `TREST : "*" FACTOR` box, `*` is output 6th, after `3` (5) has been output.

Looking at the brackets in the bottom row, every node's output is gathered into one contiguous range, and that node's operator comes at the end of the range. "Output all the operands, then output the operator" holds at every level. This is Reverse Polish Notation itself.

`*` is output before `+` because `2*3` is read as the subtree of the `TERM` inside `EREST`, and finishes its output inside `call(1)`. This mechanism is explained in the next section.

## Operator Precedence

This grammar handles operator precedence naturally. Because `*` and `/` are parsed at the `TERM` level, and `+` and `-` are parsed at the `EXPR` level, `*` and `/` bind more tightly than `+` and `-`.

```sh
echo "2*3-4*5" | ./rpn
# output: 2 3 * 4 5 * -
```

## Achieving Left Associativity

### Direction of Association

The correct way to read `8-4-2` is to compute from left to right and interpret it as `(8-4)-2 = 2`. Binding operators of the same precedence from left to right like this, when they appear in a row, is called **left associativity**. The four arithmetic operators `+` `-` `*` `/` are all left-associative.

In Reverse Polish Notation, the direction of association shows up directly in the position of the operators.

| Interpretation | Reverse Polish Notation | Value |
|---|---|---|
| `(8-4)-2` (left-associative, correct) | `8 4 - 2 -` | 2 |
| `8-(4-2)` (right-associative, wrong) | `8 4 2 - -` | 6 |

### Two Constraints of the Grammar

The grammar (`.def`) of this compiler compiler has the following two constraints.

- **You cannot write left recursion.** What is generated is a recursive descent parser, and one C function is created per rule (for rule `EXPR`, the function `_EXPR()`). If you write `EXPR : EXPR "-" TERM`, `_EXPR()` keeps calling itself without reading a single character of input, and never stops.
- **You cannot write an alternative that reads nothing.** Every alternative needs at least one term and one action. The form `REST : "-" TERM REST | ε` (ε is an alternative that reads nothing), common in textbooks, cannot be written.

A typical parser generator lets you write left associativity with left recursion or with a repetition notation, but neither can be used here.

### Writing It With Right Recursion Gives Right Associativity

If you avoid left recursion and write it straightforwardly with right recursion, it looks like this.

```def
EXPR    : TERM "-" EXPR     { call(1); print(" "); call(2); print(" -"); }
        | TERM              { call(1); }
;
```

When `8-4-2` is parsed, the parse tree grows to the right.

```
EXPR "8-4-2"
├─ TERM "8"
└─ EXPR "4-2"
   ├─ TERM "4"
   └─ EXPR "2"
      └─ TERM "2"
```

The action outputs in the order "the left term (`call(1)`) → everything on the right (`call(2)`) → the operator." The outer `-` is output only after the inner `4-2` has been output completely.

```
EXPR "8-4-2" :  8  ␣  [output of EXPR "4-2"]  ␣-
EXPR "4-2"   :        4  ␣  [output of EXPR "2"]  ␣-
EXPR "2"     :              2

Result:  8 4 2 - -      ← ends up meaning 8-(4-2)
```

(`␣` represents a space.)

### Outputting in Left-Associative Order With a Helper Rule

So we create a helper rule `EREST` that reads the "sequence of operators and terms" that follows the first term (shown here narrowed down to just `-`).

```def
EXPR    : TERM EREST        { call(1); call(2); }
        | TERM              { call(1); }
;

EREST   : "-" TERM EREST    { print(" "); call(1); print(" -"); call(2); }
        | "-" TERM          { print(" "); call(1); print(" -"); }
;
```

The action of `EREST`'s first alternative, `"-" TERM EREST`, outputs in the order **the term to the right of the operator (`call(1)`) → the operator (`print(" -")`) → the rest of the sequence (`call(2)`)** (the leading `print(" ")` is a separating space). The second alternative, `"-" TERM`, simply lacks `call(2)` because there is no rest of the sequence, and the order is the same. The difference from the right-recursive version is that the operator is output before the rest of the sequence.

When the same `8-4-2` is parsed, the parse tree still grows to the right.

```
EXPR "8-4-2"
├─ TERM "8"
└─ EREST "-4-2"
   ├─ TERM "4"
   └─ EREST "-2"
      └─ TERM "2"
```

The output comes in the following order.

```
EXPR  "8-4-2" :  8  [output of EREST "-4-2"]
EREST "-4-2"  :     ␣4 ␣-  [output of EREST "-2"]     ← output - right after term 4
EREST "-2"    :              ␣2 ␣-                    ← the alternative for the last one

Result:  8 4 - 2 -      ← means (8-4)-2
```

The shape of the parse tree is the same as in the right-recursive version. What changed is the timing of outputting the operator: each time one term is output, the operator that applies to that term is output immediately. This way, the operators are settled one by one from the left.

The same flow is shown in a diagram in the same format as the earlier "Following It With a Diagram" (this is the actual parse tree of `rpn.def`).

![The parse tree of 8-4-2 and the execution order of its actions](../images/rpn-left.svg)

The key point is the outer `EREST : "-" TERM EREST` box. Its actions are lined up in the order `print(" ")` (2) → `call(1)` (outputs `4`, 3) → `print(" -")` (4) → `call(2)`. The first `-` is output **before** `call(2)`, which handles the remaining `-2`. Therefore, the output is complete for the moment at the point of `8 4 -`.

The brackets in the bottom row are the units of computation that the output represents. With the `-` at number 4, `8 4 -` (= `8-4`) is closed, and taking that result as the left operand, the `-` at number 7 closes `8 4 - 2 -` (= `(8-4)-2`). Unlike the `1+2*3` diagram, these brackets do not match subtrees of the parse tree. Even though the parse tree grows to the right, the order of the output creates the left-associative meaning.

`EREST`'s second alternative, `"-" TERM`, is there to take the end of the sequence. Since an alternative that reads nothing cannot be written, "the case where more follows" and "the case where this is the last one" are written as separate alternatives.

In the actual `rpn.def`, `+` and `-` are handled the same way with `EREST`, and `*` and `/` with `TREST`.

```sh
echo "100/10/5*2" | ./rpn
# output: 100 10 / 5 / 2 *
```

### Order of Alternatives

Alternatives are tried from top to bottom, and the first one that succeeds is adopted. Once an alternative has succeeded, it is settled, and the parser never goes back later to retry a different alternative.

Therefore, alternatives that read more must be written first.

- In `EXPR`, write `TERM EREST` before `TERM`
- In `EREST`, write `"-" TERM EREST` before `"-" TERM`

If you reverse them, `EXPR` for `8-4-2` succeeds with just `TERM` and is settled at `8`, and the remaining `-4-2` is not read (the rest of the input becomes a syntax error).

## Notes on Writing Grammars

- Changes to output behavior should, in most cases, be made on the `.def` file side.
- The runtime machinery (backtracking, parse tree, output plumbing) lives in [`comcom.h`](../../comcom.h).
