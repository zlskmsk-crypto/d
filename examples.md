# コード例集

本書は、言語仕様書案 v0.1 に含まれていたコード例を抽出し、v0.4 の構文及び決定事項に合わせて整理したものである。

v0.1 から変更された主な点は次のとおりである。

- エラー伝播は後置 `?` ではなく前置 `try` を用いる。
- 実行文脈は `@go { ... }` ではなく `@go ( ... )` とする。
- `where` は `where (m) ( ... ) : ( ... );` とする。
- 呼び出し側の変更引数には `mut` を明示する。
- インターフェースは Go 型の構造的適合を基本とし、既定では静的ディスパッチとする。
- 行列型は `mx8` ではなく、要素型と配置を明示した `mxfp8<hf8, planar>` 等を用いる。

## 1. 基本構文

```text
let x = 10;           // 不変束縛
var y = 10;           // 可変束縛
let v = Vec3(1.0, 2.0, 3.0);
let n = new Node(1, null); // GCヒープ確保 -> ref Node

cond ? (
  f += 1.0;
  x *= 1.5;
) : (
  f = max(3.0, f);
  x = 0.0;
);

let selected = a < 5 ? b : c;
(a < 5 ? b : c) = 8; // 左辺値三項
```

## 2. モジュール

```text
use std.math;               // math.sin(x)
use std.dsp (fft, smooth);  // fft(...)
use .local_util;            // 同階層の相対サブパッケージ
use ..shared.types;         // 親階層
use c "libfftw3";           // C/Fortranライブラリ
```

## 3. 境界インターフェース表 `.api`

```text
export pkg net (
  type Conn (
    func submit_recv(mut self, count: usize) -> Ticket<bytes> [io];
    func close(own self) -> Result<(), NetErr> [io];
    get peer_addr(self) -> Addr [rt];
  );

  func open(host: ValidHost) -> Result<own Conn, NetErr> [io, alloc];
  func on_event(cb: shared ref Handler) -> () [alloc];
  func header(pkt: Packet) -> HeaderView from pkt [rt];
);
```

FFI境界の例は次のとおりである。

```text
extern "c" (
  func c_fft_plan(n: i32) -> own rawptr<Plan>?;
  func c_fft_destroy(p: own rawptr<Plan>) -> ();
  func c_fft_exec(p: mut rawptr<Plan>, data: mut f64[N]) -> () [no_escape];
);
```

## 4. プリプロセッサ代替

```text
#define BUF_SIZE = 64;
#define PI: f64 = 3.141592653589793;

var buf: f64[const BUF_SIZE];

#if OS == Linux && ARCH == X86_64 (
  use std.simd.avx10;
) #else (
  use std.simd.scalar;
);

#ifdef DEBUG (
  assert(len > 0);
);
```

## 5. 型、NULL安全及びエラー伝播

```text
enum Mode ( Fast, Safe(f64) );

let cur = node.next; // ref Node?
cur != null ? (
  total += cur.val;  // この範囲では ref Node として扱える
);

let name = user?.profile?.name ?? "guest";
let parsed = try parse.<TileHeader>(raw_buf);
let (a, b) = try parse_same_dim(raw_a, raw_b);
```

量子化型は要素型、スケール方式、配置及び縮約軸を明示する。

```text
let a: mxfp8<hf8, planar>[M, K, axis = K] = load_a();
let b: mxfp8<hf8, planar>[K, N, axis = K] = load_b();
acc .= mma(a, b, acc);
```

## 6. 構造体とプロパティ

```text
struct Vec3 (
  x: f64;
  y: f64;
  z: f64;

  func norm(self) -> f64 [rt] (
    (self.x * self.x + self.y * self.y + self.z * self.z).sqrt()
  );

  func scale(mut self, k: f64) [rt] (
    self.x *= k;
    self.y *= k;
    self.z *= k;
  );

  get norm_sq(self) -> f64 [rt] (
    self.x * self.x + self.y * self.y + self.z * self.z
  );
);

var v = Vec3(x: 1.0, y: 2.0, z: 3.0);
v.scale(2.0);
let n2 = v.norm_sq;
```

再帰構造体はGC参照により記述する。

```text
struct Node (
  val: i32;
  next: ref Node?;
);
```

## 7. `flat struct` とゼロコピー参照

```text
flat struct TileHeader (
  rows: u32;
  cols: u32;
  flags: u32;
  reserved: u32;
  data_offset: u64;
  scale_offset: u64;
);

let header = try parse_flat_view.<TileHeader>(raw_buf);
let rows = header.rows;
```

入口検証では、バイト長、アライメント、`bool` 及び `enum` の値域を検査する。検証後はコピーなしでドット参照できる。

## 8. インターフェースと非同期リース

```text
interface MatrixSource (
  get rows(self) -> usize [rt];
  get cols(self) -> usize [rt];
  func prefetch<K: dim>(mut self, ranges: TileRange[K]) -> Ticket<TileView> [io];
);

func run<S: MatrixSource>(src: mut S) (
  let ticket = src.prefetch(batch_ranges);
  let view = try ticket.acquire(); // Lease<TileView>
  acc .= mma(view, b_view, acc);
  // スコープ脱出時にRAII返却
);
```

動的ディスパッチが必要な場合は `dyn` を明示する。

```text
var src: dyn MatrixSource = open_nvme_matrix(path);
```

## 9. 所有権、ビュー及びアリーナ

```text
func header(pkt: Packet) -> HeaderView from pkt;

let h = header(pkt);
let kind = h.kind;
// h の生存中は pkt の変更、移動及び破棄を禁止する

arena work (
  var buf: f64[const 256] in work;
  dsp.compute(mut buf, a, b);
);
```

## 10. `instance` と `local`

```text
func smooth(x: f64, alpha: f64) -> f64
  instance(prev: f64 = 0.0)
  local(diff: f64)
(
  diff = x - prev;
  prev += diff * alpha;
  prev
);
```

`instance` スロットはタスクと呼び出し箇所ごとに独立し、初回突入時に遅延確保され、タスク終了時に回収される。

## 11. 次元パラメータと `noalias`

```text
func compute<N: dim>(out: mut f64[N], a: f64[N], b: f64[N]) (
  out .= a * f + b;
);

compute(mut out, a, b);
```

同一長を次元パラメータ `N` で共有することにより、配列ごとに長さを渡す費用を削減する。`mut` 引数は他の引数及び共有状態と重ならないことを契約とする。

## 12. 条件分岐、ブランチレス処理及びSIMDマスク

```text
err != null unlikely ? (
  return Err(err);
);

ok likely ? (
  fast_path();
);

let y = select(cond, expr_a, expr_b);
out .= select.(a > 0.0, a, a * 0.01);

let m: bit[N] = a > 0.0;
where (m) (
  out .= a * 2.0;
) : (
  out .= 0.0;
);
```

## 13. 配列操作と検証昇格

```text
let (a, b) = try parse_same_dim(raw_a, raw_b);
let out = a * f + b;

out .= clamp.(out, -lim, lim);
out .= a * f + b; // 事前確保バッファへの1パス融合SIMD書き込み
```

## 14. 並行処理と実行文脈

```text
@go (
  worker.run();
);

@numa(k) (
  compute_tile();
);

@io (
  wait_for_input();
);

@realtime (
  process_audio_block();
);

let value = <-ch;       // T?
ch <- value;            // 戻り型は ()
let sent = ch.try_send(value); // Result<(), ChanClosed>
```

## 15. 大規模行列演算

```text
#if TARGET == ACE (
  plan gemm_plan (
    format     = planar_mxfp8;
    pad        = line;
    a.mem      = numa.split;
    b.mem      = disk;
    c.store    = nt_on_final;
    Mc, Nc, Kc = 65536, 65536, 4096;
    mc, nc, kc = 512, 4096, 256;
    mr, nr     = 32, 64;
    pipe       = 2;
  );
) #else (
  plan gemm_plan (
    format = planar_mxfp8;
    pad    = line;
    pipe   = 2;
  );
);

func gemm<M: dim, N: dim, K: dim>(
  c: mut f32[M, N],
  a: mxfp8<hf8, planar>[M, K, axis = K],
  b: mxfp8<hf8, planar>[K, N, axis = K],
) -> Result<(), IoErr> plan gemm_plan (
  @numa(it % nodes) (
    var acc: tile f32[32, 64] = 0.0;
    var buf_a: scratch mxfp8<hf8, planar>[2, mr, kc];
    var buf_b: scratch mxfp8<hf8, planar>[2, kc, nr];

    load(mut buf_a[0], a.tile(it, 0), pad: 0);
    load(mut buf_b[0], b.tile(0, jt), pad: 0);

    for kt in 0..k_tiles (
      let cur = kt & 1;
      let nxt = cur ^ 1;
      kt + 1 < k_tiles ? (
        load(mut buf_a[nxt], a.tile(it, kt + 1), pad: 0);
        load(mut buf_b[nxt], b.tile(kt + 1, jt), pad: 0);
      );
      wait(buf_a[cur], buf_b[cur]);
      acc .= mma(buf_a[cur], buf_b[cur], acc);
    );

    c[it, jt] .= acc;
    Ok(())
  )
);
```

## 16. 旧版資料

- `lang_spec_v0.1.txt`：コード例を含む初期ドラフト。未決事項を含むため、現行仕様としては扱わない。
- `lang_spec_v0.4.txt`：現行の仕様書案。
