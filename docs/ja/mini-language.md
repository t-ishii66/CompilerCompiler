# mini 言語

<sub>[README に戻る](../../README-jp.md)</sub>

![Alice と Bob が mini 言語のコード生成を学ぶ横長のイラスト](../images/mini-header.jpg)

本プロジェクトには、**mini** と呼ばれる小さなサンプル言語が含まれています。mini 言語は、同じ文法に異なるバックエンドを持たせられることを示す例です。ひとつは C 言語のソースを、もうひとつは x86-64 アセンブリを出力します。

| ファイル | 内容 |
|---|---|
| [`mini.def`](../../mini.def) | mini 言語の文法 → C を出力する変換器(トランスパイラ) |
| [`mini-asm.def`](../../mini-asm.def) | mini 言語の文法 → x86-64 アセンブリを出力する変換器(コンパイラ) |
| [`mini.c`](../../mini.c) / [`mini-asm.c`](../../mini-asm.c) | 上の `.def` から `ccgen` で生成した C ソース |
| [`program.mini`](../../program.mini) | mini 言語で書かれたサンプルコード(フィボナッチ数列) |

## 文法(BNF 風)

```
PROGRAM   := STATEMENT+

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

- プログラムには最低 1 つの文が必要です(空のプログラムは構文エラー)。
- 字句は空白(改行を含む)で区切ります。サンプルでは 1 行に 1 文を書いています。
- `if` と `while` の範囲は `end` で閉じます。

| 文 | 意味 |
|---|---|
| `var x` | 変数 `x` を宣言する |
| `set x 式` | `x` に式の値を代入する |
| `input x` | 標準入力から整数を読んで `x` に入れる |
| `out 式` | 式の値を標準出力に出す |
| `if 条件 … end` | 条件が成り立つときだけ `…` を実行する |
| `while 条件 … end` | 条件が成り立つ間 `…` を繰り返す |

## サンプルコード: `program.mini`

**[`program.mini`](../../program.mini) は、mini 言語で書かれたサンプルコードです。** 拡張子 `.mini` は mini 言語のソースファイルであることを表します。標準入力から `n` を読み、`n` 番目のフィボナッチ数を出力します。

```
var n            ← 変数の宣言
var i
var a
var b
var t

input n          ← 標準入力から n を読む

set a 0          ← a = 0
set b 1
set i 1

while i < n      ← i < n の間繰り返す(end まで)
set t a + b
set a b
set b t
set i i + 1
end

out b            ← b を出力
```

(`←` 以降は説明のための注記で、実際のファイルにはありません。mini 言語にはコメントの記法がありません。)

## 処理の流れ

![mini 言語の 2 段階の処理の流れ](../images/mini-pipeline.svg)

処理は 2 段階に分かれます。

1. **変換器を作る。** `mini.def`(または `mini-asm.def`)をコンパイラコンパイラ `ccgen` に渡すと、変換器の C ソース `mini.c`(`mini-asm.c`)が生成されます。これを `gcc` でコンパイルすると、変換器 `mini`(`mini-asm`)ができます。
2. **mini 言語のプログラムを変換して実行する。** `program.mini` を変換器の標準入力に渡すと、標準出力に C ソース `program.c`(またはアセンブリ `program.s`)が出力されます。これを `gcc` でビルドすると、実行ファイル `program` ができます。

`ccgen` が読むのは文法定義(`.def`)で、`program.mini` を直接読むわけではありません。図では、手で書くファイルを白、生成されるファイルを灰色、実行ファイルを青で示しています。

## C 版を使う(`mini.def`)

```sh
# 変換器 mini をビルド
./ccgen mini.def mini.c
gcc mini.c -Wno-pointer-sign -o mini

# mini 言語のプログラムを C に変換し、コンパイルして実行
./mini < program.mini > program.c
gcc program.c -o program
echo 10 | ./program
# 出力: 55
```

`./program` は最初に `input n` で入力を待ちます。上の例では `echo 10 |` で `n = 10` を与えています。

変換された `program.c` は次のとおりです。mini 言語の 1 文が、ほぼ 1 行の C に対応します。

```c
#include <stdio.h>
int main(){
int n;               // var n
int i;
int a;
int b;
int t;
scanf("%d",&n);      // input n
a=0;                 // set a 0
b=1;
i=1;
while(i<n){          // while i < n
t=a+b;               // set t a + b
a=b;
b=t;
i=i+1;
}                    // end
printf("%d\n",b);    // out b
return 0;
}
```

(コメントは説明のために付けたもので、実際の出力にはありません。)

## x86-64 版を使う(`mini-asm.def`)

出力されるアセンブリは **Linux x86-64 専用** です。macOS では、x86-64 であっても記号名の規則(`_main`)が違うためリンクできず、Apple Silicon(arm64)ではアセンブルもできません。

```sh
# 変換器 mini-asm をビルド
./ccgen mini-asm.def mini-asm.c
gcc mini-asm.c -Wno-pointer-sign -o mini-asm

# アセンブリに変換し、アセンブルして実行(Linux x86-64)
./mini-asm < program.mini > program.s
gcc program.s -o program -no-pie
echo 10 | ./program
# 出力: 55
```

変換された `program.s` は 59 行あります。たとえば `set t a + b` の 1 文は、次のように変換されます。

```asm
    movq _a(%rip), %rax      # a を rax に読む
    pushq %rax               # スタックに退避する
    movq _b(%rip), %rax      # b を rax に読む
    popq %rbx                # 退避した a を rbx に戻す
    addq %rbx, %rax          # rax = a + b
    movq %rax, _t(%rip)      # t に書き込む
```

`while` はラベル(`.Lws1` / `.Lwe1`)とジャンプ命令に変換されます。変数は `.data` セクションに `_t: .quad 0` のような形で置かれます。

## 制約

mini 言語は説明用の最小限の言語なので、次の制約があります。

- **式は二項演算 1 つまで。** `a + b` は書けますが、`a + b + c` や括弧は書けません。演算子の優先順位もありません。
- **負の数のリテラルはない。** `0 - 5` のように書きます。
- **C 版と x86-64 版で整数の幅が違う。** C 版は `int`(32 ビット)、x86-64 版は 64 ビットです。たとえばフィボナッチの `n = 50` は、x86-64 版では正しく `12586269025` になりますが、C 版では桁あふれして `-298632863` になります。
- **`var` の有効範囲が違う。** `while` や `if` の中の `var x` は、C 版ではブロック内の局所変数になり、`end` の後では使えません(C のコンパイルエラー)。x86-64 版ではプログラム全体で使えます。
- **宣言していない変数は検出しない。** エラーは C コンパイラかリンカの段階で初めて出ます。
- **C 版では C の予約語を変数名に使えない。** `var int` は `int int;` になり、C のコンパイルエラーになります(x86-64 版は名前の前に `_` を付けるので問題ありません)。
