# 言語仕様補完 v0.8

本書は、言語仕様書案 v0.4 の未充足事項を補完する規範的補遺である。v0.4及びv0.5〜v0.7補完と本書が矛盾する場合は、本書を優先する。

## 0. 思想の統合原則

本言語は、既存言語の機能を無差別に集めるものではない。各思想は担当範囲を限定して採用する。

| 由来 | 採用する思想 | 採用しないもの |
|---|---|---|
| JSFX/EEL2 | 式中心、簡潔な条件分岐、`instance` 状態、低打鍵コスト | 暗黙の数値型、無型のグローバル状態 |
| Rust | ADT、`Result`、`Option`、所有権、未定義動作の排除、明示的 `unsafe` | 全関数間借用検査、ライフタイム注釈の常時要求 |
| Fortran | 連続配列、次元一致、`noalias`、数値計算中心の最適化 | 暗黙の型変換、形状不一致の許容 |
| C | 明示的配置、FFI、ゼロコスト、機械に近い制御 | テキスト置換マクロ、暗黙の未定義動作、ポインタ演算の常用 |
| Go | 簡潔な構文、M:N並行処理、チャネル、標準ライブラリ、高速コンパイル | 型安全性を弱める暗黙変換、エラー値の無視 |
| 本提言 | 転送ファースト、ゼロコピー、`.api` 境界、実行文脈、メモリ階層計画 | 同期コピーを隠す抽象化、動的処理のホットループ混入 |

競合時の優先順位は次のとおりとする。

1. 未定義動作を生じさせない。
2. データ転送とメモリ配置の費用を隠さない。
3. 通常コードは簡潔に書けるようにする。
4. 複雑さはコンパイラ、`plan` 及び標準ライブラリへ寄せる。
5. 危険な操作は `unsafe`、所有権、エフェクト又は型により明示する。

## 1. 形式文法

### 1.1 字句

```ebnf
identifier   = letter , { letter | digit | "_" } ;
type_name    = uppercase , { letter | digit | "_" } ;
integer      = decimal | hex | binary ;
decimal      = digit , { digit | "_" } ;
hex          = "0x" , hex_digit , { hex_digit | "_" } ;
binary       = "0b" , ("0" | "1") , { "0" | "1" | "_" } ;
float        = decimal , "." , decimal , [ exponent ] ;
exponent     = ("e" | "E") , [ "+" | "-" ] , decimal ;
string       = '"' , { string_char | escape } , '"' ;
raw_string   = 'r"' , { any_except_quote } , '"' ;
char         = "'" , (char_literal | escape) , "'" ;
comment      = "//" , { any_except_newline } ;
```

ブロックコメントは採用しない。文字列補間は標準ライブラリの書式関数で扱い、字句へ組み込まない。

### 1.2 予約語

```text
alias arena as async await bool break cast chan const continue defer detach dyn
effect else enum extern false flat for from func get if impl in inline instance
interface let local match mut new null once own pin plan ref return select
shared static struct true try type unsafe use var view weak where
```

`async`、`await`、`else`、`if` は将来の誤用を防ぐため予約するが、現行構文では使用しない。`select` はブランチレス選択とチャネル選択の両方に用いるが、引数の型により区別する。

型名として予約するものは次のとおりである。

```text
i8 i16 i32 i64 isize u8 u16 u32 u64 usize
f4 f16 f32 f64 bf8 bf16 hf8 e8m0
bool bit bytes char str
Result Option Lease Ticket TicketBatch
```

### 1.3 プログラムと宣言

```ebnf
program        = { declaration } ;
declaration    = use_decl | type_decl | func_decl | const_decl
               | plan_decl | extern_decl | define_decl ;

use_decl       = "use" , use_path , [ "(" , identifier ,
                 { "," , identifier } , ")" ] , ";" ;
use_path       = [ "." , { "." } ] , identifier ,
                 { "." , identifier }
               | "c" , string ;

const_decl     = "const" , identifier , [ ":" , type ] , "=" , expr , ";" ;
define_decl    = "#define" , identifier , [ ":" , type ] , "=" , expr , ";" ;

type_decl      = [ "flat" ] , "struct" , type_name , [ type_params ] ,
                 [ "from" , identifier ] ,
                 "(" , { field_decl | method_decl } , ")" , ";"
               | "enum" , type_name , [ type_params ] ,
                 "(" , variant , { "," , variant } , ")" , ";"
               | "interface" , type_name , [ type_params ] ,
                 "(" , { method_sig } , ")" , ";"
               | "type" , type_name , [ type_params ] , "=" , type , ";" ;

field_decl     = identifier , ":" , type , ";" ;
variant        = type_name , [ "(" , type , { "," , type } , ")" ] ;

func_decl      = [ "inline" ] , "func" , identifier , [ type_params ] ,
                 "(" , [ params ] , ")" ,
                 [ type ] , [ effects ] , [ "plan" , identifier ] ,
                 [ "instance" , "(" , [ params ] , ")" ] ,
                 [ "local" , "(" , [ params ] , ")" ] ,
                 block ;

method_decl    = "func" , identifier , [ type_params ] ,
                 "(" , [ params ] , ")" , [ type ] ,
                 [ effects ] , block
               | "get" , identifier , "(" , [ params ] , ")" ,
                 type , [ effects ] , block ;

params         = param , { "," , param } ;
param          = [ "mut" | "own" | "shared" ] , identifier ,
                 [ ":" , type ] , [ "=" , expr ] ;
effects        = "[" , identifier , { "," , identifier } , "]" ;
type_params    = "<" , type_param , { "," , type_param } , ">" ;
type_param     = identifier , [ ":" , bound , { "+" , bound } ]
               | identifier , ":" , "dim"
               | identifier , ":" , "const" , type
               | identifier , ":" , "effect" ;
bound          = type_name ;
```

### 1.4 型

```ebnf
type           = [ "own" | "ref" | "weak" , "ref" | "mut" | "shared"
                 | "dyn" | "static" | "view" ] ,
                 primary_type , [ "from" , identifier ] , { "?" } ;
primary_type   = type_name , [ "<" , type_arg ,
                 { "," , type_arg } , ">" ] ,
                 [ array_suffix ]
               | "func" , "(" , [ params ] , ")" ,
                 [ type ] , [ effects ]
               | "tuple" , "(" , type , { "," , type } , ")" ;

array_suffix   = "[" , dim_list , "]" ;
dim_list       = dim , { "," , dim } ;
dim            = "const" , integer
               | identifier
               | ":"
               | identifier , ":" , "stride"
               | identifier , "=" , identifier ;

type_arg       = type | identifier , "=" , type_arg_value ;
type_arg_value = type | identifier | integer ;
```

量子化型の軸指定は `axis = K` の形で型引数として扱う。配置指定は `layout = planar` の形で扱う。

### 1.5 文と式

```ebnf
block          = "(" , { statement } , [ expr ] , ")" ;
statement      = let_stmt | var_stmt | assign_stmt | expr_stmt
               | return_stmt | break_stmt | continue_stmt
               | arena_stmt | context_stmt | defer_stmt ;

let_stmt       = "let" , pattern , [ ":" , type ] , "=" , expr , ";" ;
var_stmt       = "var" , pattern , [ ":" , type ] , "=" , expr , ";" ;
assign_stmt    = lvalue , assign_op , expr , ";" ;
expr_stmt      = expr , ";" ;
return_stmt    = "return" , [ expr ] , ";" ;
break_stmt     = "break" , ";" ;
continue_stmt  = "continue" , ";" ;
defer_stmt     = "defer" , expr , ";" ;
arena_stmt     = "arena" , identifier , block , ";" ;
context_stmt   = context , block , ";" ;
context        = "@go" | "@io" | "@realtime"
               | "@numa" , "(" , expr , ")" ;

pattern        = identifier
               | "(" , pattern , { "," , pattern } , ")"
               | type_name , "(" , pattern , { "," , pattern } , ")"
               | "_" ;
```

### 1.6 `for`

```ebnf
for_expr       = "for" , identifier , "in" , expr , block ;
range_expr     = expr , ".." , expr
               | expr , "..=" , expr ;
```

`for` は文としても式としても使える。式として使う場合は最後に評価されたブロック値を返さず、型は `()` とする。反復対象は範囲、配列、スライス、チャネル受信列又は `Iterator` 適合型に限る。

```text
for i in 0..n (
  out[i] = a[i] * f;
);

for value in ch (
  consume(value);
);
```

### 1.7 `match`

```ebnf
match_expr     = "match" , expr , "(" , match_arm ,
                 { "," , match_arm } , ")" ;
match_arm      = pattern , [ "where" , expr ] , "=>" , expr ;
```

`match` は網羅性を必須とする。`enum`、`bool`、`Option` 及び `Result` では全ヴァリアントを覆わなければならない。整数と文字列では `_` 腕を必須とする。

```text
let label = match result (
  Ok(value) => value.name,
  Err(err) => err.message
);
```

### 1.8 クロージャ

```ebnf
closure        = "func" , "(" , [ params ] , ")" ,
                 [ type ] , [ effects ] , block ;
```

クロージャは名前付き関数と同じ構文を用いる。捕捉は明示的であり、捕捉変数は既定で不変借用とする。可変捕捉は `mut`、所有権移動は `own` をパラメータ位置に明示する。

```text
let scale = func(x: f64) f64 ( x * factor );
let job = func(own data: own Buffer) [io] (
  send(data)
);
```

クロージャ単体はスレッドを起動しない。並行実行は `@go` 等の実行文脈でのみ開始する。

### 1.9 演算子優先順位

高い順に次のとおりとする。

| 優先順位 | 演算子 | 結合性 |
|---:|---|---|
| 1 | `.` `?.` `.<T>` 呼び出し `()` 添字 `[]` | 左 |
| 2 | 前置 `try` `-` `!` `<-` | 右 |
| 3 | `*` `/` `%` | 左 |
| 4 | `+` `-` | 左 |
| 5 | `<<` `>>` | 左 |
| 6 | `&` | 左 |
| 7 | `^` | 左 |
| 8 | `\|` | 左 |
| 9 | `==` `!=` `<` `<=` `>` `>=` | 非結合 |
| 10 | `&&` | 左 |
| 11 | `\|\|` | 左 |
| 12 | `??` | 右 |
| 13 | `likely` `unlikely` | 後置 |
| 14 | `cond ? a : b` | 右 |
| 15 | `<-` 送信 | 非結合 |
| 16 | 代入 `=` `+=` `-=` `*=` `/=` `.=` | 右 |

比較演算子の連鎖は禁止する。`a < b < c` は構文エラーとし、`a < b && b < c` と書く。

## 2. 基本意味論

### 2.1 整数

- 通常の整数演算は、オーバーフローを検出してトラップする。
- ラップ演算は `wrapping_add` 等の明示関数でのみ行う。
- 飽和演算は `saturating_add` 等の明示関数でのみ行う。
- ゼロ除算とゼロ剰余はトラップする。
- 符号付き最小値を `-1` で割る演算はトラップする。
- シフト量がビット幅以上の場合はトラップする。

### 2.2 浮動小数点

- IEEE 754の最近接偶数丸めを既定とする。
- NaNは伝播し、符号とペイロードは保証しない。
- FMA融合は、式に `fma(a, b, c)` と明示した場合にのみ行う。
- `a * b + c` を自動でFMAへ融合してはならない。
- fast-math相当の近似は、関数又は `plan` における明示指定がある場合にのみ許可する。
- 浮動小数点トラップは無効とし、例外状態は標準ライブラリで明示的に取得する。

### 2.3 評価順序

- 関数引数は左から右へ評価する。
- 二項演算子の左辺を右辺より先に評価する。
- `&&` と `||` は短絡評価する。
- 代入では右辺、左辺のアドレス計算の順に評価する。
- 配列リテラルは左から右へ評価する。
- 副作用のある式を同一式内で複数回参照する形は、コンパイラが警告する。

### 2.4 境界検査

- 配列とスライスの添字アクセスは境界検査を行う。
- 次元型により範囲が証明できる場合は検査を除去できる。
- `unsafe` 内の `unchecked_index` のみ検査を省略できる。
- スライス生成時に開始位置、終了位置及び長さの整合性を検査する。

### 2.5 キャスト変換表

暗黙変換は行わない。明示キャストは次の規則に従う。

| 変換 | 規則 |
|---|---|
| 整数の拡大 | 値を保持する |
| 整数の縮小 | 範囲外ならトラップ。切り捨ては `truncate` 明示時のみ |
| 符号変換 | 範囲外ならトラップ |
| 整数から浮動小数点 | 最近接偶数丸め |
| 浮動小数点から整数 | 切り捨て。NaN、無限大、範囲外はトラップ |
| 浮動小数点の精度変更 | 最近接偶数丸め。オーバーフローは無限大 |
| `bool` から整数 | `false` は0、`true` は1 |
| 整数から `bool` | 0と1のみ許可。それ以外はトラップ |
| ポインタと整数 | `unsafe` 内のみ |

## 3. 文字列、文字及び `bytes`

### 3.1 `str`

`str` はUTF-8として検証済みの不変文字列ビューである。所有文字列は `own String` とし、GC管理文字列は `ref String` とする。

- 不正なUTF-8は `str` へ変換できない。
- 添字アクセスはバイト単位ではなく、文字境界を検査する。
- 部分文字列は文字境界でのみ生成できる。
- 文字列リテラルは `static str` 型とする。`static str` は静的領域の不変データへのビューであり、構造体メンバ、グローバル及び定数へ保存できる。通常の `str` は局所ビューとして扱い、構造体メンバへ保存できない。

### 3.2 `char`

`char` はUnicodeスカラー値を表す32bit値である。書記素クラスタは標準ライブラリで扱う。

### 3.3 `bytes`

`bytes` は検証を要しないバイト列ビューであり、要素型は `u8` とする。バイト列リテラルは `static bytes` 型とし、構造体メンバへ保存できる。通常の `bytes` は局所ビューとして扱う。所有バイト列は `own Bytes`、固定長は `u8[N]` とする。

- `bytes` から `str` への変換はUTF-8検証を伴い、`Result` を返す。
- `str` から `bytes` への変換はゼロコピーで可能とする。
- ネットワーク、ファイル及びFFI境界では `bytes` を基本とする。

## 4. ジェネリクス、エフェクト及び純粋性

### 4.1 ジェネリクス制約

```text
func sum<T: Numeric + Copy, N: dim>(values: T[N]) T ( ... );
func repeat<const N: usize, T>(value: T) T[const N] ( ... );
```

- 型パラメータはインターフェース制約を複数持てる。
- `dim` パラメータは実行時に渡される次元値であり、`dyn` でも使用できる。
- `const` パラメータはコンパイル時定数であり、単相化を要するため `dyn` では使用できない。
- 制約を満たさない型引数は、呼び出し箇所でエラーとする。

### 4.2 エフェクト

標準エフェクトは次のとおりとする。

```text
[rt] [io] [alloc] [no_escape] [hot] [stateful] [pure] [unsafe]
```

- エフェクトは呼び出し関係を通じて伝播する。
- `[pure]` 関数は `[io]`、`[alloc]`、`[stateful]` を含んではならない。
- `[rt]` 関数は `[io]` と `[alloc]` を含んではならない。
- `[hot]` 範囲では `dyn` 呼び出し、暗黙確保及び同期コピーを禁止する。
- `.api` に記載されたエフェクトは、実装が持つエフェクトの上限でなければならない。
- エフェクト推論はパッケージ内部でのみ行い、境界では明示を必須とする。

### 4.3 純粋性

`[pure]` 関数は次を満たさなければならない。

1. 入出力を行わない。
2. グローバル状態と `instance` 状態を変更しない。
3. 引数を変更しない。
4. ヒープ確保を行わない。
5. トラップし得る演算を含まないか、トラップ条件が型により排除されている。
6. 同じ引数に対して常に同じ結果を返す。

`select` の両辺では、`[pure]` かつ `[rt]` の呼び出しのみ許可する。

## 5. GC、弱参照、`pin`、`unsafe` 及び `TicketBatch`

### 5.1 GC方式

GCは世代別、正確、並行マークを基本とし、コンパクションは任意とする。ただし次を保証する。

- `ref T` は到達可能な間、解放されない。
- 循環参照は回収される。
- `@realtime` 実行中はGC停止の対象から分離される。
- 大型のpointer-free配列は非移動領域へ配置できる。
- ファイナライザは採用しない。資源解放は `own` とRAIIで行う。

### 5.2 弱参照

```text
let weak: weak ref Node = weak(node);
let strong = weak.upgrade(); // ref Node?
```

弱参照は対象を延命しない。対象が回収済みの場合、`upgrade` は `null` を返す。弱参照は `own` 資源には使用できない。

### 5.3 `pin`

```text
pin data (
  extern_call(data.rawptr());
);
```

- `pin` 範囲内では対象オブジェクトを移動してはならない。
- `pin` された参照を範囲外へ保存してはならない。
- pointer-free大型配列では、実装は `pin` を無操作としてよい。
- `@realtime` 内の `pin` は、事前に固定された領域に対してのみ許可する。

### 5.4 `unsafe` の不変条件

`unsafe` 内でのみ次を許可する。

- `rawptr` の生成、演算及び逆参照
- 境界検査なしアクセス
- ポインタと整数の相互変換
- 未初期化メモリの読み書き
- FFIの生呼び出し
- `noalias` の明示主張

利用者は次を保証しなければならない。

1. ポインタが有効な割当て範囲内を指すこと。
2. 整列要件を満たすこと。
3. 型の不変条件を破らないこと。
4. `own` と `Lease` の二重解放を起こさないこと。
5. データ競合を生じさせないこと。
6. `pin` 範囲外へ生ポインタを持ち出さないこと。

`unsafe` は未定義動作を許可する宣言ではなく、証明責任を利用者へ移す境界である。

### 5.5 `TicketBatch` API

```text
interface TicketBatch<T> (
  get len(self) usize [rt];
  get remaining(self) usize [rt];
  func next_acquire(mut self) Result<Lease<T>, IoErr> [io];
  func cancel(own self) () [io];
);
```

- `next_acquire` は完了順ではなく、投入順にリースを返す。
- 一部が失敗した場合、失敗した要素について `Err` を返し、残りは取得可能とする。
- `cancel` 後は未完了転送を中止し、取得済みリースの返却を待って資源を解放する。
- バッチ破棄時には未取得リースを自動返却する。

## 6. チャネル、`select`、キャンセル、メモリ順序及びデータ競合

### 6.1 チャネル容量

```text
let ch = chan<i32>(0);    // 同期チャネル
let buf = chan<i32>(64);  // バッファ付きチャネル
```

- 容量0は送受信の rendezvous とする。
- 容量は生成時に固定し、実行時に変更できない。
- 閉じたチャネルへの送信はトラップする。
- 回復可能な送信は `try_send` を用いる。
- 閉じて空のチャネルからの受信は `null` を返す。
- チャネル破棄時、残留した `own` 値はFIFO順に解放する。

### 6.2 チャネル `select`

```text
select (
  value = <-ch1 => consume(value),
  ch2 <- item => mark_sent(),
  timeout(10ms) => mark_timeout(),
  default => do_other_work()
);
```

- 複数の腕が同時に実行可能な場合は、公平性を損なわない範囲で任意に選ぶ。
- `default` がある場合は待機しない。
- `timeout` は単調時計で測る。
- 選ばれなかった送信腕の値は所有権を失わない。

### 6.3 キャンセル

- キャンセルは協調的とし、強制的なタスク終了は行わない。
- `@go` タスクはキャンセルトークンを受け取れる。
- チャネル待機、入出力待機及び `acquire` はキャンセル可能とする。
- キャンセル時は `own` 資源と `Lease` を通常のスコープ脱出と同様に解放する。
- `@realtime` 処理は途中キャンセルせず、完了又は次周期での停止とする。

### 6.4 メモリ順序

`Atomic<T>` は次の順序を指定できる。

```text
relaxed acquire release acq_rel seq_cst
```

- 既定は `seq_cst` とする。
- チャネル送信と受信は happens-before 関係を作る。
- `Mutex` の解放と取得は happens-before 関係を作る。
- `@go` 起動とタスク終了の待機は happens-before 関係を作る。
- 通常変数への並行アクセスは、同期関係がない限りデータ競合とする。

### 6.5 データ競合の定義

データ競合とは、同一メモリ位置への2つのアクセスが並行し、少なくとも一方が書き込みであり、両者の間に happens-before 関係が存在しない状態をいう。

データ競合は未定義動作ではなく、言語仕様違反として扱う。安全なコードでは、型、所有権、チャネル、同期型及び実行文脈により排除されなければならない。`unsafe` 内で生じさせた場合は利用者の責任とする。

## 7. `.api`、`.apir`、ABI及びFFI

### 7.1 `.api` 形式

`.api` は人間可読なテキスト形式とし、次を含む。

- パッケージ名と版
- 公開型とその種類
- 公開関数、メソッド及び `get` のシグネチャ
- エフェクト
- インターフェース適合
- `flat struct` の配置情報
- 非推奨と削除予定の情報

`.api` の変更は、依存側の再型検査を要する変更として扱う。

### 7.2 `.apir` 形式

`.apir` はジェネリクス、`inline func`、エフェクト多相関数及び所有者付き戻り値を持つ関数の型検査済み中間表現を保持するバイナリ形式とする。静的ビュー、所有者付き型、エフェクト変数及びケイパビリティ権限も保持する。

- 先頭にマジック、形式版、対象アーキテクチャ及びハッシュを持つ。
- 形式版が異なる `.apir` は再生成する。
- 本体のみの変更では依存側の再型検査を行わず、再コード生成のみ行う。
- `.apir` は配布物ではなく、ビルドキャッシュとして扱う。

### 7.3 ABI

- 整数、浮動小数点及びポインタは対象プラットフォームの通常レジスタ規約に従う。
- 16byte以下の値型はレジスタ渡しを基本とする。
- 16byte超の不変引数は暗黙の定数参照渡しとする。
- 大型戻り値は呼び出し元バッファへ書き込む。
- 次元パラメータは、同一長の配列群について1回だけ渡す。
- `dyn` はデータポインタとitableポインタの組とする。
- `enum` はタグと最大ヴァリアントを保持できる配置とし、タグ幅は最小の整数型を選ぶ。
- `flat struct` は宣言順配置とし、暗黙パディングを禁止する。

### 7.4 FFI

```text
extern "c" (
  func c_fft_plan(n: i32) own rawptr<Plan>?;
  func c_fft_destroy(p: own rawptr<Plan>) ();
  func c_fft_exec(p: mut rawptr<Plan>, data: mut f64[N]) () [no_escape];
);
```

- C ABI境界では、型、所有権、NULL許容性及び参照逃避を明示する。
- 文字列は `bytes` と長さ、又は明示的なNUL終端型で渡す。
- コールバックは関数ポインタと利用者データポインタの組で渡す。
- 外部関数のエラーは戻り値で受け取り、`Result` へ変換する。
- Fortran配列を渡す場合は、列優先配置と次元を型に明示する。

## 8. 量子化の丸め及び飽和規則

### 8.1 量子化

- 丸めは最近接偶数丸めを既定とする。
- スケール決定は、ブロック内最大絶対値を表現可能範囲へ写す方式を基本とする。
- 零ブロックのスケールは1とし、全要素を零とする。
- NaN入力は量子化エラーとする。黙って零へ変換してはならない。
- 無限大入力は量子化エラーとする。
- 符号付き零は保持してよいが、数値比較では等しいものとする。

### 8.2 飽和

- 表現範囲を超える値は、最大値又は最小値へ飽和する。
- `hf8` は無限大を持たないため、オーバーフローは最大有限値へ飽和する。
- `bf8` は無限大を持つが、量子化結果として無限大を生成してはならない。最大有限値へ飽和する。
- `f4` は最大絶対値6へ飽和する。
- 逆量子化結果が累算型の範囲を超える場合は、累算型の規則に従う。

### 8.3 再量子化

- 軸変更を伴う再量子化は `requant_axis` により明示する。
- 再量子化は、逆量子化、軸変更、再量子化の順で行う。
- 誤差は累算型で評価し、暗黙の精度低下を禁止する。
- スケールのみを変更できる場合は、要素を書き換えずにスケール面のみ更新してよい。

## 9. `plan` 言語の文法と検証規則

### 9.1 文法

```ebnf
plan_decl      = "plan" , identifier , "(" ,
                 { plan_item } , ")" , ";" ;
plan_item      = plan_key , "=" , plan_value , ";"
               | plan_key , "," , plan_key , "=" ,
                 plan_value , "," , plan_value , ";" ;

plan_key       = identifier , { "." , identifier } ;
plan_value     = identifier , { "." , identifier }
               | integer
               | string
               | "true" | "false" ;
```

### 9.2 標準項目

```text
format          = planar_mxfp8 | planar_mxfp4 | aos | soa | aosoa
pad             = none | line | page
a.mem           = host | numa.split | disk | disk.direct
b.mem           = host | numa.split | disk | disk.direct
c.store         = normal | nt_on_final | stream_final
Mc, Nc, Kc      = 正整数
mc, nc, kc      = 正整数
mr, nr          = 正整数
pipe            = 1 | 2 | 3 | 4
k_unroll        = 正整数
tail            = pad_zero | mask | scalar
panel_skew      = none | line | page
prefetch        = none | t0 | t1 | nta | auto
```

### 9.3 検証規則

1. 未知の項目はエラーとする。
2. 同一項目の重複指定はエラーとする。
3. `mr` と `nr` は対象行列演算ユニットのタイル形状に適合しなければならない。
4. `mc`、`nc`、`kc` は量子化ブロック境界の倍数でなければならない。
5. `Mc`、`Nc`、`Kc` は下位タイル寸法の倍数でなければならない。
6. `pipe` は確保可能なバッファ数を超えてはならない。
7. `c.store = nt_on_final` は、最終パスを特定できる場合にのみ許可する。
8. `disk` 又は `disk.direct` を指定した入力は、非同期転送可能でなければならない。
9. 対象が対応しない項目は、黙って無視せずエラーとする。
10. `plan` は意味論を変えてはならない。結果の数値差は、明示された近似指定がある場合にのみ許可する。

## 10. 例中の型の定義

### 10.1 `ValidHost`

`ValidHost` は、検証済みホスト名又はIPアドレスを表す不透明型である。

```text
type ValidHost = opaque (
  func parse(input: str) Result<ValidHost, HostErr>;
  get text(self) str [rt];
  get is_ip(self) bool [rt];
);
```

未検証文字列を直接接続関数へ渡すことはできない。

### 10.2 `Packet` と `HeaderView`

```text
flat struct PacketHeader (
  version: u8;
  kind: u8;
  length: u16;
  sequence: u32;
);

struct Packet (
  data: own Bytes;
  header_len: usize;
);

type HeaderView = view PacketHeader;
```

`Packet` 自体は所有修飾を含まない値／バッファ型である。使用箇所で `own Packet`、`ref Packet`、`weak ref Packet`、`Handle<Packet>` のように使い分ける。`HeaderView` は元パケットから借用されたビューであり、元データの生存期間を超えて保持できない。

### 10.3 `TileRange` と `TileView`

```text
struct TileRange (
  row: usize;
  col: usize;
  rows: usize;
  cols: usize;
);

struct TileView (
  data: bytes;
  scales: bytes;
  rows: usize;
  cols: usize;
);
```

`TileView` は `Lease<TileView>` として受け取り、返却後はアクセスできない。

### 10.4 その他の標準型

```text
type IoErr = enum ( NotFound, PermissionDenied, Interrupted,
                    TimedOut, Cancelled, InvalidData, Other(i32) );
type NetErr = enum ( ResolveFailed, ConnectFailed, Closed,
                     TimedOut, Cancelled, Other(i32) );
type ChanClosed = enum ( Closed );
type HostErr = enum ( Empty, InvalidChar, TooLong, InvalidIp );
```

## 11. 追加思想の統合

本言語は、JSFX、Rust、Fortran、C、Go及び本提言に加え、次の要求を同時に満たすことを目的とする。

1. キーボードの往復回数を削減する。
2. 大規模ゲーム開発に耐える。
3. FreeBSD、Linuxカーネル、Openbox、ドライバ及びスケジューラのような低レイヤ・イベント駆動開発に使える。
4. 銀行業務のような複雑で不整合の多い仕様書でも、開発負荷と解釈違いを削減できる。
5. 1.6TB級の3次元行列演算でも、開発効率とデータ転送速度を両立する。
6. オブジェクト指向で頻発する、データ参照の裏側で不要な命令列を生成する事故を削減する。
7. 読みやすさと型厳密性を両立する。
8. NULL条件分岐は許可するが、選択方法の自由を残す。
9. マルチスレッド設定の自由度を持ちながら、読みやすさを失わない。
10. KVキャッシュを言語と標準ライブラリの双方で支援する。
11. 人とCPUの双方が先読みしやすい構文にする。
12. データ帯域幅を無駄なく使う。

## 12. キーボード往復回数の削減

### 12.1 記号方針

- US配列でShiftを要しない記号を優先する。
- ホームポジションから遠い記号の連続使用を避ける。
- `::`、`->`、`<<<`、`>>>` のような往復の多い記号列を常用構文にしない。
- メンバ参照は `.` に統一する。
- ブロックは `( ... )` に統一し、括弧の種類を増やさない。
- 型引数の明示は `.<T>` とし、ターボフィッシュを用いない。

### 12.2 入力支援との相性

- キーワードは前方一致で候補を絞りやすい綴りとする。
- 宣言は `func`、`struct`、`enum`、`interface` のように種類から書き始められる形とする。
- 型注釈は名前の後ろに置き、補完時に名前を先に確定できるようにする。
- 必須の終端記号は文の `;` と区切りの `,` に限定する。

### 12.3 戻り値型の矢印廃止

戻り値型に `->` は用いない。`-` は上段右側、`>` はShift併用であり、指の移動幅と操作数が大きいためである。戻り値型は引数列の直後に置く。

```text
func norm(self) f64 [rt] (
  (self.x * self.x + self.y * self.y).sqrt()
);

func open(host: ValidHost) Result<own Conn, NetErr> [io, alloc];
func close(own self) Result<(), NetErr> [io];
```

戻り値がない場合は型を省略する。タプル戻り値は本体ブロックとの曖昧性を避けるため、`tuple(i32, f64)` と書く。

```text
func divmod(a: i64, b: i64) tuple(i64, i64) (
  (a / b, a % b)
);
```

これにより、戻り値型の記述に必要な追加打鍵はゼロになる。型名、`own`、`ref`、`dyn`、`tuple` のいずれかで始まるため、引数列直後の位置でもLL(1)で判別できる。

### 12.4 読み戻しの削減

キーボード往復だけでなく、目線の往復も削減する。

- 変更箇所には呼び出し側 `mut` を表示する。
- 所有権移動には `own` を表示する。
- 非同期、入出力、確保及びリアルタイム制約はエフェクトで表示する。
- 動的ディスパッチには `dyn` を表示する。
- 危険な操作は `unsafe` の範囲内に閉じ込める。

## 13. 大規模ゲーム開発

### 13.1 データ指向設計

- エンティティは識別子、コンポーネントは連続配列、システムは一括処理を基本とする。
- `soa`、`aosoa` 及び `planar` 配置により、必要なフィールドだけを走査できるようにする。
- オブジェクト単位の仮想呼び出しをフレーム内ループへ持ち込まない。
- 動的切替はフレーム、チャンク又はアセット単位に集約する。

### 13.2 フレーム予算

```text
@realtime(frame_budget = 8ms) (
  update_physics();
  update_animation();
  submit_render_jobs();
);
```

- `[rt]` と `[hot]` により、確保、待機、動的呼び出し及び同期コピーを静的に排除する。
- アリーナをフレーム単位でリセットし、一時確保の解放費用を一定化する。
- アセット読み込みは `prefetch`、`Lease` 及びチャネルで非同期化する。
- ジョブグラフは依存関係を宣言し、実行順序の手作業管理を削減する。

### 13.3 決定性と検証

- シミュレーション用乱数はシードを明示し、再現可能とする。
- 浮動小数点の融合と近似は明示指定時のみ許可する。
- リプレイ用に入力、状態ハッシュ及び版情報を記録できる標準形式を持つ。

## 14. カーネル、ドライバ、スケジューラ及びウィンドウ管理

### 14.1 フリースタンディング部分集合

カーネル及びドライバ向けに、GC、例外、暗黙確保及び標準ライブラリ依存を持たない部分集合を定義する。

```text
#profile freestanding
```

- `ref T` とGCは使用できない。
- `own T`、固定長配列、アリーナ及び `rawptr` を中心とする。
- パニックは対象定義の停止処理へ接続する。
- 割り込み文脈では確保、待機及びロック取得を禁止する。

### 14.2 実行文脈

```text
@interrupt (
  ack_device();
  enqueue_event(event);
);

@kernel (
  schedule_next();
);

@io (
  wait_device();
);
```

- `@interrupt` は最短処理とイベント投入のみを許可する。
- `@kernel` はスケジューラと同期プリミティブへのアクセスを許可する。
- `@io` は待機可能処理に用いる。
- 文脈を越えるデータは `sendable` 型に限定する。

### 14.3 ドライバ

- MMIOは `volatile` 相当の明示型で扱い、通常メモリと混同しない。
- DMAバッファは `own` と `Lease` で所有権を管理する。
- デバイスレジスタのビットフィールドは型付きアクセサで扱い、マスク定数の散乱を防ぐ。
- エラー、タイムアウト、リセット及び再試行を状態機械として記述できるようにする。

### 14.4 スケジューラ

- 優先度、期限、CPU親和性、NUMA配置及びプリエンプション可否をポリシー値として明示する。
- ロック順序は型又は注釈で宣言し、逆順取得を静的に警告する。
- 割り込み禁止区間は短く保ち、範囲を構文で明示する。

### 14.5 Openbox型イベント処理

- ウィンドウ、フォーカス、スタッキング及び入力はイベントと状態機械で扱う。
- 単一スレッドのイベントループを基本とし、寿命問題を順序で解決できるようにする。
- 設定ファイルは検証済み型へ変換してから内部状態へ反映する。
- アクション表は静的ディスパッチを基本とし、拡張時のみ `dyn` を用いる。

## 15. 複雑な業務仕様への対応

銀行業務のように、例外、版差異、移行期間及び外部仕様の不整合が多い領域では、言語仕様そのものより、仕様を型と契約へ落とす負担を下げることが重要である。

### 15.1 ドメイン型

```text
type Money = decimal<2, JPY>;
type AccountId = opaque str;
type BusinessDate = date<JP>;
```

- 金額は二進浮動小数点で扱わず、十進固定小数点を用いる。
- 通貨、単位、税区分及び勘定科目を型で区別する。
- 識別子は検証済み不透明型とし、生文字列の混入を防ぐ。

### 15.2 状態機械

```text
enum TransferState (
  Received, Validated, Approved, Posted, Rejected, Reversed
);
```

- 状態遷移は `match` の網羅性で検査する。
- 不正遷移は型又は実行時契約で弾く。
- 冪等性キーを必須とし、再送による二重処理を防ぐ。

### 15.3 契約と監査

- `.api` に入力、出力、エラー、エフェクト及び版を明記する。
- 仕様変更時は `.api` 差分から影響範囲を特定できるようにする。
- 監査ログは型付きイベントとして生成し、文字列組み立てに依存しない。
- 旧仕様と新仕様は版付き型で並存させ、変換関数を明示する。
- 仕様書の表から列挙型、検証規則及びテストケースを生成できる標準ツールを備える。

### 15.4 開発負荷の削減

- 例外条件は `Result` と列挙型で一覧化する。
- 未処理の分岐は網羅性検査で検出する。
- 外部入力は入口で検証済み型へ変換し、内部では再検証しない。
- 移行期間中の二重処理は、版付きモジュールと契約テストで管理する。

## 16. 1.6TB級3次元行列演算

### 16.1 3次元テンソル

3次元行列は、次元、軸、配置及び量子化方式を型に明示する。

```text
let a: mxfp8<hf8, planar>[M, K, B, axis = K] = load_a();
let b: mxfp8<hf8, planar>[K, N, B, axis = K] = load_b();
let c: f32[M, N, B] = allocate_c();
```

- バッチ軸 `B` はタイル化と並列化の単位として扱う。
- 軸の置換は明示変換とし、暗黙転置を行わない。
- 保存時配置と計算時配置を一致させ、再パックを回避する。

### 16.2 階層タイリング

1.6TB級では、NVMe、DRAM、NUMA、L3、L2、L1、レジスタの全階層を計画対象とする。

- 超タイルで再読込増幅を抑える。
- 中間結果はDRAMへ保持し、最終出力のみ非テンポラルストアする。
- 入力はPlanar配置で連続読みする。
- スケール面はデータ面と分離し、行列演算ユニットへ直接供給する。
- 端数はゼロ埋め又はマスク付きテールへ分離する。

### 16.3 開発効率

- 利用者は `plan` と型を宣言し、ループ際の命令生成はコンパイラへ委ねる。
- 転送は `prefetch`、`acquire`、`release` で統一する。
- 性能見積もり、帯域利用率及び再読込増幅をコンパイラが報告する。
- 対象ハードウェア差異は `plan` とバックエンドで吸収し、本体コードを変更しない。

## 17. オブジェクト指向における不要命令の削減

### 17.1 コスト透明性

ドット参照の裏側に、次の費用を隠してはならない。

- 仮想呼び出し
- ヒープ確保
- 同期コピー
- 転置
- ロック取得
- 入出力待機
- 間接ポインタ追跡の連鎖

費用が発生する場合は、メソッド呼び出し、`dyn`、エフェクト又は型により明示する。

### 17.2 `get` の制限

`get` はO(1)、`[rt]`、確保なし、入出力なし、間接フィールド追跡なしを要件とする。重い処理は通常メソッドとして書く。

### 17.3 ディスパッチ

- 既定は静的ディスパッチとする。
- `dyn` はチャンク、フレーム、アセット又は接続単位に集約する。
- `[hot]` と `[rt]` の範囲では `dyn` を禁止する。
- インターフェース適合は構造的に判定し、継承階層を深くしない。

### 17.4 配置

- 値型配列は連続配置を基本とする。
- ポインタ追跡配列は `ref T[N]` と明示した場合にのみ許可する。
- フィールド走査が中心の場合は `soa`、複合アクセスでは `aosoa`、転送単位では `aos`、量子化では `planar` を選ぶ。

## 18. 読みやすさ、型厳密性及びNULL

### 18.1 型厳密性

- 暗黙の数値変換、形状変換及び単位変換を行わない。
- 条件式は `bool` のみとする。
- エラーは `Result`、欠損は `Option`、状態は `enum` で表す。
- 網羅性検査により、未処理分岐を残さない。

### 18.2 NULL分岐の自由

NULL処理は用途に応じて選択できる。

```text
let a = user?.profile?.name ?? "guest";

user != null ? (
  render(user);
);

let label = match user (
  Some(value) => value.name,
  None => "guest"
);
```

- 短い参照連鎖には `?.` と `??` を用いる。
- 制御フローが中心の場合は条件分岐を用いる。
- 状態として扱う場合は `match` を用いる。
- 絞り込みはローカル変数とスナップショット束縛にのみ適用し、並行変更による不整合を防ぐ。

## 19. マルチスレッド設定の自由度と可読性

### 19.1 実行文脈

```text
@go ( worker.run(); );
@numa(2) ( compute_tile(); );
@io ( wait_input(); );
@realtime ( process_block(); );
```

### 19.2 ポリシー値

```text
let policy = Policy(
  threads: 8,
  affinity: numa_local,
  priority: normal,
  preempt: true,
  stack: 1MiB
);

@go(policy) (
  run_jobs();
);
```

- 自由度はポリシー値へ集約し、呼び出し箇所を読みやすく保つ。
- 優先度、親和性、スタック、キャンセル及び期限を明示できる。
- 既定値は安全側とし、危険な設定は明示を要する。
- 共有状態は `shared` と同期型を必須とする。

## 20. KVキャッシュ支援

### 20.1 型

```text
type KvCache = paged_cache<
  layers: const 32,
  heads: const 32,
  head_dim: const 128,
  elem: mxfp8<hf8, planar>
>;
```

- レイヤー、ヘッド、系列長及び要素型を型に明示する。
- ページ単位で確保、共有、追い出し及び再利用を行う。
- プレフィックス共有は参照カウントと不変ページで扱う。

### 20.2 転送と量子化

- KVキャッシュはPlanar配置を基本とし、データ面とスケール面を分離する。
- 追記は末尾ページのみを変更し、既存ページをコピーしない。
- 量子化はブロック単位で行い、丸めと飽和は第8章の規則に従う。
- GPU、DRAM、NVMe間の移動は `Lease` と非同期転送で扱う。

### 20.3 追い出しと検証

- 追い出し方針はLRU、優先度、期限又は明示解放から選べる。
- キャッシュキーにはモデル版、トークナイザ版、量子化方式及び配置を含める。
- 版が異なるキャッシュを誤って再利用してはならない。

## 21. 人とCPUが先読みしやすい構文

### 21.1 人の先読み

- 宣言は種類、名前、型、効果の順に読める形とする。
- 変更、所有権、動的性及び危険性は呼び出し箇所で見えるようにする。
- 制御フローは上から下へ読み、隠れた例外や暗黙変換を持ち込まない。
- データ配置と転送方向は型と `plan` で先に示す。

### 21.2 CPUの先読み

- ホットループ内の分岐を減らし、`select`、`where` 及びマスク演算を用いる。
- 連続アクセス、Planar配置及びタイル化により、ハードウェアプリフェッチを効かせる。
- ソフトウェアプリフェッチは距離を制御し、キャッシュ汚染を避ける。
- 予測可能な分岐には `likely`／`unlikely` を用い、コールド経路を分離する。
- 命令キャッシュを圧迫する巨大なインライン展開は、コンパイラが費用見積もりで抑制する。

## 22. データ帯域幅の無駄削減

1. ゼロコピーを基本とし、コピーは明示操作とする。
2. 転置は保存時配置で回避する。
3. 非同期バッチ転送でキュー深度を飽和させる。
4. 量子化により転送量を削減する。
5. スケール面とデータ面を分離し、非整列アクセスを避ける。
6. 中間結果の書き戻しを抑え、最終出力のみ非テンポラルストアする。
7. 圧縮は帯域と計算の交換として `plan` で明示する。
8. 同じデータを複数回読む場合は、タイル再利用とキャッシュ常駐を優先する。
9. 帯域利用率、再読込増幅及びコピー量をコンパイラと実行時計測で報告する。

## 23. 寿命管理の詳細

### 23.1 寿命の種類

寿命は、型と保存場所の双方で管理する。

| 種類 | 表記 | 保存可能場所 | 破棄方法 |
|---|---|---|---|
| GC参照 | `ref T` | 構造体、グローバル、チャネル | GC |
| 単一所有 | `own T` | ローカル、所有構造体、チャネル | RAII |
| 借用 | `T` / `mut T` | 引数と局所変数のみ | 呼び出し終了 |
| ビュー | `view T from owner` | 局所変数のみ | 元データ凍結解除 |
| リース | `Lease<T>` | ローカルと所有構造体 | RAII又は明示返却 |
| 弱参照 | `weak ref T` | 構造体、グローバル | 対象回収後に無効化 |
| 世代ハンドル | `Handle<T>` | 構造体、配列、ローカル資源表 | 世代不一致で無効化 |
| 静的ビュー | `static str` / `static bytes` | 構造体、グローバル、定数 | 破棄なし |
| IPC権限 | `Capability<T>` | IPC境界、構造体 | 失効又は明示解放 |
| アリーナ | `T in arena` | 同一アリーナ内 | アリーナ終了 |

借用、通常のビュー及び内部ポインタを構造体メンバへ保存することは禁止する。ただし `static str` と `static bytes` は静的寿命の不変データであるため例外として保存できる。保存が必要な場合は、`own`、`ref`、`weak ref`、`Handle` 又は所有者付き構造体のいずれかへ変換しなければならない。

### 23.2 構造体メンバ参照の破棄後使用防止

次の形はコンパイルエラーとする。

```text
struct Cache (
  header: view PacketHeader; // 禁止: 元パケットの寿命が保証されない
);
```

代替は用途に応じて選ぶ。

```text
struct CacheOwn (
  packet: own Packet;
  header_offset: usize;
);

struct CacheWeak (
  packet: weak ref Packet;
);

struct CacheHandle (
  packet: Handle<Packet>;
);
```

- 元データを所有できる場合は `own` とオフセットで保持する。
- 共有される場合は `ref` で延命する。
- 延命したくない場合は `weak ref` を用い、使用時に `upgrade` する。
- 配列、ECS、IPC及び外部資源では `Handle<T>` を用いる。

### 23.3 世代ハンドル

`Handle<T>` は識別子と世代番号の組である。

```text
struct Handle<T> (
  id: u32;
  generation: u64;
);
```

- スロット再利用時に世代番号を進める。
- 古いハンドルは、同じスロットが再利用されても無効として扱う。
- 取得は `Result<Lease<T>, StaleHandle>` を返す。
- ゲームのエンティティ、カーネルのファイル記述子、ドライバ資源及びKVキャッシュページに用いる。
- 世代番号は64bitとし、周回させてはならない。上限へ近づいたスロットは永久引退させる。
- `Handle<T>` はローカル資源表専用であり、IPC境界を越えてはならない。IPCでは後述の `Capability<T>` を用いる。

### 23.4 所有者付き構造体

構造体全体が特定の所有者に依存する場合は、所有者を宣言する。

```text
struct Parser from source (
  header: view PacketHeader from source;
  cursor: usize;
);
```

- `Parser` は `source` の生存範囲外へ持ち出せない。
- `source` の変更、移動及び破棄は、`Parser` 生存中は禁止する。
- Rustのような寿命注釈を全参照へ書かせず、構造体単位で1回だけ宣言する。

### 23.5 内部参照と無効化

- 配列要素、文字列部分及び構造体フィールドへのビューは、元コンテナの変更で無効化される。
- `mut` メソッド呼び出しは、既存ビューを局所的に無効化する。
- 再確保を伴う操作は、旧ビュー使用をコンパイルエラーとする。
- 無効化を避けたい場合は、インデックス、オフセット、`Handle` 又はコピーを用いる。

### 23.6 破棄順序

- `own` 資源は宣言の逆順に破棄する。
- 構造体メンバは宣言の逆順に破棄する。
- チャネル残留資源はFIFO順に破棄する。
- 非同期タスク終了時は、子タスク、リース、所有資源の順に片付ける。
- ファイナライザには依存せず、解放が必要な資源は `own` で表す。

## 24. ヘッダ依存、コンパイル時間及びリンク時間

### 24.1 テキスト包含の禁止

C/C++型のヘッダ包含は採用しない。パッケージ境界は `.api` のみとし、実装ファイルのテキストを依存側へ取り込まない。

- 非ジェネリック実装の変更では、依存側を再型検査しない。
- `.api` が変わらない限り、依存側の再コード生成も行わない。
- プリプロセッサによる宣言生成を禁止する。

### 24.2 依存グラフ

- パッケージ依存はDAGとし、循環を禁止する。
- コンパイラは依存グラフ、再コンパイル理由及び影響範囲を報告する。
- `.api` ハッシュ、実装ハッシュ及び `.apir` ハッシュを分離する。
- 内容アドレス方式のキャッシュにより、同一入力の再生成を避ける。

### 24.3 ジェネリクス膨張の抑制

- ジェネリクス実体化は内容ハッシュで共有する。
- 同一実体化を複数パッケージで重複生成しない。
- インライン展開には命令数とコードサイズの予算を設ける。
- 大型ジェネリクスは、型消去可能な部分と単相化が必要な部分へ分離する。
- 実体化数が閾値を超えた場合は、コンパイラが警告し、`dyn` 化又は共通化候補を提示する。

### 24.4 リンク

- 既定は分割コード生成と増分リンクとする。
- 全体最適化は任意とし、通常ビルドの前提にしない。
- 未使用シンボルは除去する。
- 公開シンボルは `.api` に記載されたものに限定する。
- 標準ライブラリは事前生成済み単位として配布できる。
- リンク時間と生成コードサイズをビルド報告へ含める。

## 25. GC多重化とメモリ消費のトレードオフ

### 25.1 ヒープ分離

用途ごとにヒープを分離できる。

| ヒープ | 用途 | 方針 |
|---|---|---|
| アプリヒープ | 通常の `ref T` | 世代別・並行GC |
| フレームアリーナ | ゲームの1フレーム | 終了時に一括リセット |
| リアルタイム領域 | 音声、制御 | GC停止対象外、事前確保 |
| 大型オブジェクト領域 | 配列、行列、KVキャッシュ | 非移動、ページ単位管理 |
| NUMAローカルヒープ | 並列計算 | ノード局所確保 |
| フリースタンディング | カーネル、ドライバ | GCなし |

### 25.2 メモリ予算

```text
let policy = GcPolicy(
  heap_limit: 512MiB,
  pause_budget: 2ms,
  growth: balanced
);
```

- ヒープ上限、停止時間予算、成長率及び回収頻度を指定できる。
- メモリ圧迫時は、キャッシュ追い出し等のコールバックを呼べる。
- 通常の `ref` 生成と配列確保は不可分操作として扱い、暗黙に `Result` 化しない。上限到達時はGC、キャッシュ追い出し、圧縮を試み、それでも確保できない場合は確保失敗として停止する。
- 回復可能な確保が必要な箇所では、`try_new`、`try_alloc`、`try_reserve` 等の明示APIを用い、それらだけが `Result` を返す。
- `[rt]` とフリースタンディング領域では、実行時確保自体を禁止するか、事前確保済みプールからのみ確保する。

### 25.3 オーバーヘッド削減

- オブジェクトヘッダは最小化し、型情報は可能な限り静的に解決する。
- 小型オブジェクトはサイズクラス別に配置する。
- pointer-freeオブジェクトはGC走査対象から外す。
- 書き込みバリアは、世代間参照が生じる場合にのみ必要とする。
- 圧縮ポインタは対象とヒープサイズが適合する場合にのみ用いる。
- メモリ消費、停止時間、回収頻度及び断片化を計測可能とする。

### 25.4 選択基準

- 寿命が明確な資源はGCではなく `own` を使う。
- 短命の一時データはアリーナを使う。
- 共有と循環が必要な構造だけを `ref` にする。
- 大型データはGCヒープへ入れず、所有バッファ又はリースで扱う。

## 26. 非同期コールバック、PostTask及びIPC応答

### 26.1 構造化並行性

- 非同期タスクは既定で親スコープに属する。
- 切り離しタスクは `detach` と明示した場合にのみ許可する。
- 親スコープ終了時は、子タスクの完了、キャンセル及び資源解放を待つ。
- コールバック捕捉は所有権を明示し、借用捕捉は親スコープ内でのみ許可する。

### 26.2 コールバック寿命

```text
on_event(weak self, func(self, event) (
  self.handle(event);
));
```

- 長寿命コールバックは `own` 又は `weak ref` で捕捉する。
- 対象破棄後のコールバックは、弱参照の昇格失敗として静かに終了できる。
- 1回限りコールバックは `once func` とし、二重呼び出しを型で防ぐ。
- 登録解除はハンドルで表し、解除後の呼び出しを禁止する。

### 26.3 PostTask

```text
let task = executor.post(
  priority: normal,
  deadline: 16ms,
  func(own job) ( process(job); )
);
```

- 実行先、優先度、期限及びキャンセル可否を明示する。
- キューには容量と背圧方針を持たせる。
- 期限超過、キャンセル及び実行先終了を `Result` で返す。
- UI、ゲーム、ドライバ及びスケジューラでは、実行文脈への親和性を指定できる。

### 26.4 IPC要求と応答

```text
let response = try ipc.call.<Reply>(
  method: "account.balance",
  request: request,
  timeout: 2s,
  idempotency_key: key
);
```

- 要求と応答は相関IDで結び付ける。
- スキーマ版を明示し、旧版との互換範囲を `.api` に記載する。
- タイムアウト、キャンセル、相手終了及び重複応答を区別する。
- 再送が必要な操作には冪等性キーを必須とする。
- 大型データはコピーせず、共有メモリと `Lease` で渡す。
- 権限はケイパビリティハンドルで表し、文字列名だけで許可しない。
- 応答保証は、最大1回、少なくとも1回、正確に1回のいずれかを明示する。正確に1回は冪等性と記録を前提とする。

### 26.5 背圧と過負荷

- 無制限キューを既定にしない。
- 満杯時は、待機、拒否、古い要素の破棄、最新値のみ保持から選ぶ。
- 過負荷時は優先度と期限に基づき、低優先度処理を落とせる。
- キュー長、待機時間、破棄数及びタイムアウト数を計測可能とする。

## 27. 追加で入れるべき要素

1. **寿命リント**：構造体メンバ、コールバック捕捉、非同期タスク及びIPCハンドルの寿命違反を早期に警告する。
2. **依存グラフ可視化**：どの変更がどのパッケージを再生成させるかを表示する。
3. **コンパイル予算**：パッケージごとに型検査、コード生成、リンクの時間上限を設定できる。
4. **メモリ予算**：ヒープ、キャッシュ、キュー及びタイルバッファへ上限を持たせる。
5. **決定論的シミュレーション**：非同期、IPC、タイマー及び故障を再現可能に試験する。
6. **サニタイザ**：寿命、データ競合、境界、未初期化及びリークを検出する。
7. **契約テスト**：`.api`、IPCスキーマ及び業務状態遷移の互換性を自動検証する。
8. **生成物報告**：コードサイズ、実体化数、コピー量、帯域利用率及びGC停止時間を報告する。

## 28. 整合性修正

### 28.1 静的寿命ビュー

`str` と `bytes` は通常の局所ビューである。一方、文字列リテラルとバイト列リテラルは静的領域の不変データを指すため、それぞれ `static str` と `static bytes` とする。

```text
struct ErrorInfo (
  code: static str;
  message: static str;
  detail: static bytes;
);
```

- `static str` と `static bytes` は構造体メンバ、グローバル及び定数へ保存できる。
- 通常の `str` と `bytes` は、所有者付き構造体の中で `from` により寿命が保証される場合を除き、構造体メンバへ保存できない。
- `static str` は `str` へ、`static bytes` は `bytes` へ暗黙に弱化できる。逆向きは不可とする。

### 28.2 `Packet` の所有修飾整理

`Packet` は所有修飾を含まない値／バッファ型とする。

```text
struct Packet (
  data: own Bytes;
  header_len: usize;
);
```

使用箇所では次のように使い分ける。

```text
let owned: own Packet = receive_packet();
let shared: ref Packet = share(owned);
let weak_packet: weak ref Packet = weak(shared);
let handle: Handle<Packet> = table.insert(shared);
```

これにより `weak ref own Bytes` のような二重所有修飾は生じない。弱参照は `ref T` に対してのみ生成できる。

### 28.3 所有者付き構造体の関数境界

所有者付き構造体は、所有者を引数名で結び付けることで関数境界を越えられる。

```text
func make_parser(pkt: Packet) Parser from pkt (
  Parser(header: pkt.header_view(), cursor: 0)
);
```

- `Parser from pkt` は、戻り値の寿命が引数 `pkt` の生存範囲に従属することを表す。
- 呼び出し側では、`pkt` が生きている間だけ戻り値を使用できる。
- 所有者名は引数名そのものであり、別途の寿命パラメータ宣言は不要とする。
- 複数所有者に従属する場合は `Parser from pkt, table` のように列挙する。

内部で所有者を作るファクトリは、所有者と従属構造体を束ねた所有バンドルを返す。

```text
struct ParsedPacket (
  packet: own Packet;
  parser: Parser from packet;
);

func parse_owned(data: own Bytes) own ParsedPacket (
  let packet = Packet(data: data, header_len: 8);
  ParsedPacket(packet: packet, parser: make_parser(packet))
);
```

所有バンドル内では、従属メンバが所有メンバより先に破棄される順序を保証する。バンドル外へ従属メンバだけを取り出すことはできない。

### 28.4 間接エイリアス変更の防止

関数呼び出しでは、引数間エイリアスを次の規則で排除する。

1. `mut` 引数は、他の引数、受信者、戻り値の所有者及び生存中のビューと重なってはならない。
2. 所有者付き構造体が生きている間、その所有者を `mut` 引数として渡してはならない。
3. `shared` 引数は同期型を通じてのみ変更できる。
4. 呼び出し側で重なりが証明できない場合は、`own` 移動、コピー、スナップショット又は明示的 `unsafe` のいずれかを用いる。
5. `.api` 境界でも同じ規則を適用し、境界を越えた間接変更を防ぐ。

これにより、`Parser from source` 生存中に別名参照経由で `source` を変更する経路を閉じる。

### 28.5 エフェクト多相性

高階関数はエフェクト変数を受けられる。

```text
func map<T, U, E: effect>(
  values: T[:],
  f: func(T) U [E]
) U[:] [alloc, E];

func sort_by<T, E: effect>(
  values: mut T[:],
  less: func(T, T) bool [E]
) [E];

func on_event<E: effect>(
  handler: func(Event) [E]
) Registration [alloc, E];
```

- エフェクト変数は呼び出し時に実エフェクト集合へ推論される。
- `.api` にはエフェクト変数をそのまま記載し、境界で複製を要求しない。
- `[pure]` 文脈では、エフェクト変数が空集合又は `[pure]` に制限される場合にのみ呼び出せる。
- `[rt]` 文脈では、エフェクト変数が `[io]` と `[alloc]` を含まないことが証明できる場合にのみ呼び出せる。
- エフェクト変数には上限を指定できる。例：`E: effect <= [alloc, stateful]`。

### 28.6 確保失敗の型付け

通常の確保と回復可能な確保を区別する。

```text
let node = new Node(value);              // 不可分確保
let maybe = try_new Node(value);         // Result<ref Node, AllocErr>
let buffer = try_alloc.<u8>(size);       // Result<own Bytes, AllocErr>
```

- 通常の `ref` 生成と配列確保は `Result` 化しない。
- `try_new`、`try_alloc`、`try_reserve` だけが確保失敗を `Result` で返す。
- `GcPolicy` 上限到達時は、GC、キャッシュ追い出し、圧縮の順に試みる。
- それでも確保できない通常確保は確保失敗として停止し、暗黙のエラー伝播をコード全体へ広げない。
- 大型確保、外部入力依存の確保及びIPC応答用バッファ確保では、明示的な回復可能確保を推奨する。

### 28.7 世代ハンドルのABA防止

- `Handle<T>` の世代番号は `u64` とする。
- 世代番号を周回させてはならない。
- 上限へ近づいたスロットは永久引退させ、再利用しない。
- 引退スロットが増えた場合は資源表を拡張し、古いハンドルが復活する経路を作らない。
- ハンドル取得は世代一致を必須とし、不一致は `StaleHandle` とする。

### 28.8 IPCケイパビリティ

ローカル用 `Handle<T>` とIPC用 `Capability<T>` を型で分離する。

```text
struct Capability<T> (
  table: CapabilityTableId;
  slot: u32;
  generation: u64;
  rights: Rights;
  nonce: u128;
);
```

- `Capability<T>` はカーネル、ランタイム又はIPCブローカーの資源表でのみ検証できる。
- 他プロセスが数値を偽造しても、表、世代、権限及びnonceの検証を通らなければ使用できない。
- 権限は読み取り、書き込み、実行、委譲、失効の別に持つ。
- 委譲は権限を弱める方向にのみ許可する。
- 失効後は世代を進め、古いケイパビリティを無効化する。
- ローカル `Handle<T>` をIPCメッセージへ直接入れることは禁止する。

### 28.9 文法と表記の統一

- 予約語へ `detach`、`effect`、`from`、`once`、`pin`、`view`、`weak` を追加する。
- 型文法へ `static`、`weak ref`、`view T from owner`、所有者付き戻り値型及びエフェクト変数を反映する。
- 構造体宣言へ `struct Name from owner` を反映する。
- `.api` と `.apir` は、静的ビュー、所有者付き型、エフェクト変数、ケイパビリティ権限を保持しなければならない。
- 第7.2節の `.apir` は、ジェネリクス、`inline func`、エフェクト多相関数及び所有者付き戻り値を持つ関数の型検査済み中間表現を保持する。表記は `inline func` に統一し、通常の `func` と混同しない。

## 29. 残る未決事項

1. 言語名
2. 初期バックエンド戦略（LLVM／Cranelift／直接出力）
3. 標準ライブラリ各モジュールの完全なAPI
4. ACE確定命令への対応
5. GPU向け生成方式
6. v0.3第12.5節の生成アセンブラ例を現行仕様へ復元するか否か
7. フリースタンディング部分集合の対象アーキテクチャ
8. KVキャッシュの標準ページサイズと追い出し既定値
9. GC既定ポリシーとヒープ分離の既定値
10. IPCスキーマ形式と互換性規則
