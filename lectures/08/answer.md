# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）： 合格 ⇒ 不合格 ⇒ 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
　　『関連する回：第1回』というような形でリファレンスの形式が判定エラーになっていた
- 気づき・疑問：
　　判定ルールと、それに合致するような出力指示との一致が重要だと認識した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
- 結果： model gemini-3.5-flash-lite ⇒ gemini-3.1-flash-lite
1回の質問の時間: 平均 2.1 秒・中央値 1.9 秒・最大 2.4 秒（ベースライン 平均 2.6 秒）
model_name: gemini-3.5-flash-lite
usage:
  input_tokens: 4281
  cache_write_tokens: 0
  cache_read_tokens: 0
  output_tokens: 259
  input_audio_tokens: 0
  cache_audio_read_tokens: 0
  output_audio_tokens: 0
  audio_seconds: 0
  details:
    text_prompt_tokens: 4281
  cost: '0.0019318'
  requests: 2
  tool_calls: 1

1回の質問の時間: 平均 7.0 秒・中央値 3.8 秒・最大 30.4 秒（ベースライン 平均 2.6 秒）
1回の質問の時間: 平均 3.6 秒・中央値 3.1 秒・最大 5.2 秒（ベースライン 平均 2.6 秒）
1回の質問の時間: 平均 3.1 秒・中央値 2.8 秒・最大 5.5 秒（ベースライン 平均 2.6 秒）
model_name: gemini-3.1-flash-lite
usage:
  input_tokens: 4310
  cache_write_tokens: 0
  cache_read_tokens: 0
  output_tokens: 290
  input_audio_tokens: 0
  cache_audio_read_tokens: 0
  output_audio_tokens: 0
  audio_seconds: 0
  details:
    text_prompt_tokens: 4310
  cost: '0.00151250'
  requests: 2
  tool_calls: 1

- 気づき・疑問：
出力の変更要素が非常に多いので、結果をキチンと継続評価して適切にアップデート/ブロックしていくことでサービスの品質を保つLLMOpsの難しさと重要さを認識した。演習では、簡単なテストケースだったので使用トークン数つまり1回あたりのコストは安定的に算出できたが、結果として出力に掛かる時間にはブレが大きかったので、同じ出力を複数回callして比較する必要があった。正しい評価を行うためにどれだけのコストを掛けられるのかというバランスも重要になると感じた。
