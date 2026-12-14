# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP1 合格、STEP2 不合格、STEP3 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：出典の記載がないため不合格となっていた。STEP2と他のSTEPの違いは、instructions_shaだけであり、検索精度は変わっていないが、指示の変更によって不合格になったことがわかった。
- 気づき・疑問：エラーは吐かないが、意図した仕様に則った出力になっていない場合は、gateで止めることができる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：gate.pyにのcheck_answer関数に、"cited_pages": bool(cited_pages) and cited_pages.issubset(retrieved),をreturnするよう追記し、この変更に付随していくつかのオブジェクト定義を追記した。
- 結果：
@kei09709 ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run python -c "from app.gate import check_answer; print(check_answer('固定します (第2回・PDF p.52)', ['search_materials'], [], 2, {(2, 52)}))"
{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages': True}
@kei09709 ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run python -c "from app.gate import check_answer; print(check_answer('固定します (第2回・PDF p.99)', ['search_materials'], [], 2, {(2, 52)}))"
{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages': False}
@kei09709 ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 5c1529d（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  29 passed in 5.22s
  ベースラインから変わったもの: 参照データ（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.9 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.6 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・3.0 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 2.2 秒・中央値 1.9 秒・最大 3.0 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: ルールを追加）

- 気づき・疑問：gate.pyのルール変更がきちんと反映されていた。
