# feat: 末尾ローマ字残存中も補完候補を表示する (送り仮名展開・見出し展開)

## 目標

▽ 補完の仕様を変更する。現状は「入力の末尾に変換していないローマ字が残っている間
(▽けn, ▽おく*r) はメニューを閉じたまま」だが、これを「候補を出す」に変更する。

- `▽おく*r` / `▽うたが*っt` (送り仮名が未確定): 送りのローマ字からありうる送り仮名を
  展開した完成形 (送り/送る/送れ...) を候補にする
- `▽けn` (送りなし＋末尾ローマ字): 末尾のローマ字をかなに展開し、展開した見出し
  (けん/けに/...) で前方一致検索した候補 (検 など) を出す

## 現状のトレース結果

- メニューを閉じているのは `lua/skkelua/lsp/list.lua` の `build()` 内のゲート
  `state.type == "input" and state.feed ~= ""` のみ (8c7716b で導入)。
- 送りありの展開本体 `lua/skkelua/lsp/candidates.lua` の `M.okuriari()` は feed が
  残っている間の分岐 (okuriFeed 確定時・未確定時) を実装済みで、ゲートにより到達
  不能 (= dead code) になっている。
- 送りなしの feed 展開は辞書三ソース (`sources/user_dictionary.lua`,
  `sources/skk_dictionary.lua`, `sources/skk_server.lua`) の
  `get_completion_result(prefix, feed)` に実装済み。ただし
  `lua/skkelua/dictionary.lua` の `Library:get_completion_result` が
  `char_len(prefix) == 1` のとき feed を無視して見出し完全一致にフォールバックする
  ため、1 文字見出し (▽けn の け) では展開経路に届かない。
- 過去に `4df4ed2` (送りありプレビューの復活) があり `1c350dd` で revert 済み。
  `git show 8c7716b^:tests/lsp_spec.lua` にゲート導入前の送りありテスト
  (送り/送る/遅れ、疑った/疑って) がある。

## 設計

1. `lsp/list.lua`: feed ゲート (コメント含む) を削除する。
2. `dictionary.lua` の `Library:get_completion_result`: 1 文字見出しショートカットを
   `char_len(prefix) == 1 and feed == ""` のみに限定し、feed が残る間は必ず
   `dic:get_completion_result(prefix, feed)` (展開経路) に通す。
3. `candidates.okuriari()` は変更なし (ゲート除去で到達可能になる)。
4. `[辞書登録]` 項目: 送りなし入力でも末尾に変換していないローマ字が残っている間
   (▽けn) は非表示にする (登録する読みが定まらない、送りありと同じ理由)。
   `list.lua` の `register_midasi` で feed ~= "" のとき nil を返す。abbrev は
   feed が常に空のため影響なし。

## テスト

- `tests/lsp_spec.lua` の「非表示」を固定する 3 テストを新挙動に書き換える:
  - ▽けn → 検 が候補に出る ([辞書登録] も従来どおり)
  - ▽おく*r → 送り/送る/遅れ が出り、送っ は出ない (8c7716b^ の期待値を復元)
  - ▽うたが*っt → 疑った/疑って が出る (同上)
- 「register item is hidden while okuri is undetermined」は新挙動でも成立するため
  維持 (コメントの更新のみ)。
- 完了条件: `nvim --clean --headless -l tests/run.lua` が全成功。

## 仕様書

- `doc/skkelua.txt` の該当箇条書き (312 行付近) を新仕様に変える。従来の 2 番目の
  箇条書き (「送りあり変換で送りのかなが確定すると...」) は新 1 番目の記述に包含
  されるため削除する。
- ▽けn の部分は見出し展開 (▽けん の 検 など)、▽おく*r の部分は送り仮名展開
  (送り/送る/送れ...) として書き分ける (ユーザー承諾済み)。
- ▽けn 中は `[辞書登録]` も非表示 (ユーザー指示)。テストで固定。

## 対象外

- 8c7716b のもう半边 (フォーカス中の候補を次のキーで確定) は変更しない。
- コミット・push はユーザーの明示的な承認なく行わない。