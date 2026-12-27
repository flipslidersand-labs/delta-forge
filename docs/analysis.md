# 分析: delta-forge

- 更新日: 2026-12-27
- 対象: `cabce9b`
- 結論: 良い点は、核が小さくテストと CI があること。弱点は、依存の値の順と、後から依存を足したときの再計算に誤りがあるとみられること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードは動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- `src/engine.rs` の再計算や `add_dep` を直すときは、引き算のように順で結果が変わる計算でテストする。今の `build_dag` は足し算なので、順の誤りが出ない。`topo_recompute` と `topo_recompute_parallel` は処理が重複しているので、両方を直して両方をテストする。
- API の正は `src/` にする。`docs/spec.md`・`docs/data-model.md`・`docs/implementation-guide.md` にある `update`・`recompute`・`map`・`reduce` などは、今のコードに無い。文書に合わせてコードを書かない。
- crates.io への公開(PR #15 の手順)は、R1 と R2 を片づけてから進める。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 正しさ | 悪い | `src/engine.rs` は依存の値を `neighbors_directed` の順のまま関数へ渡す(R1)。`add_dep` は辺を足すだけで、再計算の印を付けない(R2)。テストは 7 件(`engine.rs` 4、`cache.rs` 3)で、master の CI では 7 件とも成功。ただし、この 2 つの場合を確かめるテストは無い |
| 文書 | 悪い | README は「Scaffold」「テスト未実装」のままだが、エンジンとテストはある。`docs/spec.md` の Phase 5(再起動後の復元)に対し、`src/cache.rs` はエンジンから呼ばれていない(R3) |
| 進み方 | 注意 | 最後のコミットは 2026-11-23。open は Issue 1 件(#7)と PR 2 件(#14 CHANGELOG、#15 公開の自動化)で、2 件の PR は 2026-11-24 から更新が無い |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: コードは小さく、CI は `cargo fmt`・`cargo clippy`・テストを実行して、直近の master で成功している。公開に向けた PR が 2 本ある。
- まとめる材料: 独立したライブラリで、置き先の候補は未確認。
- archive の材料: 利用しているコードがあるかは未確認。`src/main.rs` は足し算と 2 倍のデモで、`examples/` と `benches/` は無い。
- 決めるのに要る事実: このライブラリを使う予定と、公開する意思があるか。

## 改善点

### R1 関数に渡す依存の値を、`add_dep` した順にする

- 優先: 高
- 観点: 正しさ
- 状態: 未着手
- 根拠: `src/engine.rs` の `compute` の説明は「依存の順で渡す」。実装は `topo_recompute`(124〜132 行)も `topo_recompute_parallel`(203〜211 行)も、`neighbors_directed(.., Incoming)` の結果をそのまま使う。petgraph の `Graph` は、後から足した辺の相手を先に返す仕様なので、`add_dep` の逆順になるとみられる(仕様の知識による。実行も petgraph のコードの確認もしていない)
- 直し方: まず引き算のノードのテストを足して、失敗することを確かめる。そのうえで、2 か所とも取得した添字を `reverse()` するか、依存の順を `Node` に持たせる
- 完了条件: `a` と `b` の順に `add_dep` した引き算のノードが `a - b` になるテストが、逐次と並列の両方で `cargo test` を通る
- Issue: なし

### R2 `add_dep` の後に、影響するノードを再計算の対象にする

- 優先: 高
- 観点: 正しさ
- 状態: 未着手
- 根拠: `src/engine.rs` の `add_dep`(69〜80 行)は、辺を足して循環を調べるだけ。一度 `topo_recompute` したノードに依存を足すと、`dirty` が false のままなので、次の再計算で飛ばされ、古い値が残る。`src/scheduler.rs` の `propagate_dirty` は、すでに dirty のノードから先へ進まないので、この状態は後の入力の更新でも直らない場合がある
- 直し方: `add_dep` が成功したら、依存する側のノードから `propagate_dirty` を呼ぶ。依存する側が Input の場合はエラーにする(Input は再計算されず、dirty が残るため)
- 完了条件: 「再計算、`add_dep`、再計算」の順で、依存を足したノードとその下流の値が新しくなるテストと、Input に依存を足すとエラーになるテストが `cargo test` を通る
- Issue: なし

### R3 README と仕様を、今の実装に合わせる

- 優先: 中
- 観点: 文書
- 状態: 未着手
- 根拠: `README.md` は「Scaffold Phase」「Tests: Not yet」「No tests yet」と書く。`src/cache.rs` の `Cache` を使うのは同じファイルのテストだけで、`src/engine.rs` に復元や保存の処理は無い。`Cargo.toml` の `serde`・`serde_json`・`criterion` は `src/` で使われていない。PR #15 は `Cargo.toml` に `readme` を足すので、公開するとこの README が crates.io に出るとみられる
- 直し方: `README.md` の現状を実装に合わせ、使い方の例を `set_input` と `topo_recompute` で書く。キャッシュは「単体の型で、エンジンには未接続」と書くか、接続する Issue を立てる。使わない依存は、残す理由が無ければ外す
- 完了条件: `README.md` に「Scaffold」「Not yet」が残っていない。キャッシュの扱いが README か Issue に書かれている。CI が成功する
- Issue: なし
