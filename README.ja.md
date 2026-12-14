# chessmind

Ollama 上のローカル LLM とチェスエンジン（Stockfish / Maia）を組み合わせた、**チェス特化チャットアシスタント**です。会話は LLM、計算はエンジンが担当し、回答はエンジン出力に基づきます。

> ドキュメント: [アプリ概要](docs/architecture/overview.md) · [ローカルモデル可否調査](docs/research/local-model-feasibility.md) · [エンジン I/O](docs/design/engine-io.md) · [解析パイプライン](docs/design/analysis-pipeline.md) · [プロンプト](prompts/README.md)  
> 言語: [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

## 目的

一般的な LLM は盤面を正確に「見られず」、FEN だけから評価や最善手をでっち上げがちです。一方エンジンは強いですが話せません。chessmind は役割を分けます。

- **エンジン（Stockfish / Maia）**: 評価値、最善手、PV、戦術
- **LLM**: 意図の解釈、説明、質問への対応
- **本アプリ**: 構造化リクエストでエンジンを呼び、結果を LLM に渡し、数値の捏造を検証

## 仕組み（概要）

1. ユーザーがメッセージ（必要なら PGN/FEN や「NxF7 は悪手？」のような質問）を送る。
2. 明確な場合はコードが先にルーティング（PGN だけ → 全局レビュー）。曖昧な場合は小さい **ルーター** モデルが対象の手/比較を JSON で決める（JSON 強制）。
3. バックエンドが該当局面でエンジンを走らせ、**正規化レポート**を作る。
4. **ナレーター** モデルがレポートを文章化し、数値・SAN をレポートと照合して検証する。

## 現在の状態

**調査・設計フェーズ**です。完全なアプリはまだなく、ローカルモデルの JSON ルーティング検証、UCI プロトタイプ、レポート設計と検証を進めています。

## 推奨モデル

公開の CPU 向けベンチマーク（ツール/JSON ルーティング）と RAM・レイテンシのトレードオフに基づきます。実際の速度は CPU、量子化、thinking の有無で大きく変わります。

### A) この PC（想定: Ryzen 3 7320U, 15 GB RAM, Radeon 610M, CPU 推論）

| 用途 | モデル（Ollama タグ） | 概算ダウンロード（Q4） | メモ |
| --- | --- | --- | --- |
| **ルーター（手の特定）** | `qwen3:0.6b` | 約 0.4 GB | このクラスではバランスが良い。thinking は **オフ**。 |
| **ナレーター/全局レビュー** | `qwen3:1.7b` | 約 1.1 GB | 小型で JSON ルーティング性能が良い一方、この CPU では長い回答に **約 20–30 秒** かかる場合あり。thinking は **オフ**。 |
| **高速な代替（ナレーター）** | `lfm2.5:1.2b` | 約 0.7 GB | かなり速い。プロンプトを厳しくし数値検証すれば十分な場合も。 |
| **フォールバック** | — | --- | LLM なしでスラッシュコマンド＋テンプレート出力も可能。 |

この PC では `qwen3:4b` 以上は対話用途に遅すぎることが多いです。Qwen3 系は強い量子化で JSON/ツール信頼性が落ちることがあるため、標準の Ollama Q4 を使い `prompts/test-set.md` で確認してください。

```bash
ollama pull qwen3:0.6b
ollama pull qwen3:1.7b
# 任意
ollama pull lfm2.5:1.2b
```

### B) より高性能な PC（目安）

現代的な 6–8 コア以上、シングルスレッド性能が良い CPU と **16–32 GB RAM**、または NVIDIA GPU（CUDA）があれば大きめの instruct モデルが扱いやすくなります。

| 区分 | 例（Ollama） | メモ |
| --- | --- | --- |
| 軽量（8–16 GB RAM） | `qwen2.5:3b-instruct`, `phi4-mini`, `gemma3:4b` | 遅延を許容できれば 1.7B より説明が良くなることあり |
| 中間（16–32 GB RAM または VRAM 6–8 GB） | `qwen2.5:7b-instruct`, `qwen3:8b`（環境による） | 説明品質向上。JSON ルーティングは要検証 |
| 高品質（GPU 推奨） | JSON 規律の良い大きめ instruct | チェスの事実は常にエンジン基準 |

**原則**: ルーティングは可能なら API で JSON スキーマを強制。ナレーションはスコアより数値検証が重要。評価値を LLM に任せない。

## 画像（盤面写真）

小型 VLM で写真から正確な FEN を取るのは推奨しません。駒の誤認が解析全体を壊し、不正な FEN を自動検出しにくいためです。まずは **FEN/PGN の貼り付け** を使ってください。詳細は [vision-input](docs/research/vision-input.md)。

## ドキュメント

- [アプリ概要](docs/architecture/overview.md)
- [ローカルモデル可否調査](docs/research/local-model-feasibility.md)
- [画像入力メモ](docs/research/vision-input.md)
- [解析パイプライン](docs/design/analysis-pipeline.md)
- [エンジン I/O（UCI）](docs/design/engine-io.md)
- [プロンプト](prompts/README.md)

## エンジン

Stockfish（Maia を使う場合は lc0 と重みも）は、インストール時に公式ソースから **常に最新の安定版（latest stable）** を取得することを推奨します。特別な理由がない限り古いバイナリに固定しないでください。最新の安定版には通常バグ修正や強化が含まれます。

## ライセンス

MIT。エンジン・モデル重みは別ライセンス（例: Stockfish は GPLv3）です。配布前に確認してください。