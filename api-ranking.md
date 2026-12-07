# コーディング特化 API コストランキング（2026-12 版）

目的は、**同じ高性能モデルを固定したまま、最も安い提供元を選ぶ**こと。用途は2つに分ける。

- **A. 高強度コーディング**: 大規模リファクタ、長時間エージェント、1M 文脈、長い出力を何日も回す。
- **B. デイリーの軽いコーディング**: 単発の修正、小スクリプト、調査。速くて安ければよい。

> 「最安」は総額で決まる。コーディングは**出力トークンと、毎ターン再送される入力（プロンプト）**が支配的なので、出力単価とキャッシュ単価を最重視する。入力単価の安さだけでは判断しない。
>
> 価格は 2026-12-07 の一覧と 2026-12-08 の Lutheos/Dagon 実ページによるスナップショット。週で変わる。契約前に必ず公式で再確認する。実 API 呼び出しは未実施。
>
> **対象は abliterated / uncensored / heretic 系のみ。** unmodified（stock）は能力差の比較基準が変わるため除外する。同じモデル名でも stock 版はこのランキングに載せない。

関連: [api.md](api.md)（提供元の全体像）、[prompt.md](prompt.md)、[skill.md](skill.md)。

---

## 0. コスト指数（この文書の並び順の根拠）

1 セッションの実効コストを次で近似する。

```text
指数 = 入力単価 × 0.2 + キャッシュ単価 × 0.8 + 出力単価 × 3
```

- 文脈の 80% はキャッシュヒットと仮定（エージェントは同じプレフィックスを再送し続けるため）。
- 出力 1 トークンを入力 3 トークン相当と重み付け（生成が遅く高い）。
- キャッシュ単価が非公開の提供元は、入力単価の 10% と仮定して計算する（過小評価になり得る）。
- 小さいほど安い。実際の当てはめは自分のキャッシュ率・出力比率で変える。

1 日試算は `入力 50M（うち 80% キャッシュ）＋ 出力 4M` の連続コーディングを想定した概算。

---

## 1. 結論（先に）

- **高強度を最安で**: `DeepSeek V4.1 Flash 1017` を **Lutheos 直**（$0.10/0.013/0.40、指数 1.23）で。1M 文脈・画像入力・163 tok/s・ZDR。大量に回すなら同じ Lutheos の Max plan（$499/30日で $0.08/0.32、指数 0.98）が最安。Dagon は $0.099 と同水準の reseller。
- **さらに品質重視**: `GLM 5.3` を OpenUncensored、または `Kimi K3.1 Pro` を Unlid。Kimi は指数 8 台だが最高性能帯。
- **デイリー**: `Qwen4 35B A3B` を Dagon / unrestricted.sh、または `GLM 5.3 Flash` を AbliteratedLLM。指数 0.5〜1.0、1 日 $1〜3。
- **避ける**: 出力単価が入力の 3 倍を超えて高いルート（Morse の Kimi、MagmaRouter/Wild West の Kimi）、文脈 131K の Oathbreaker（長時間に不足）、OpenRouter（abliterated 無し）。

---

## 2. 総合ランキング（指数の安い順）

性能 tier: ★=デイリー軽量、★★=中、★★★=高強度。

| # | モデル | 提供元 | ラベル | 入力 | キャッシュ | 出力 | 文脈 | 指数 | tier |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Qwen4 35B A3B | Dagon | uncensored | 0.0445 | 非公開 | 0.1485 | 1M | 0.46 | ★ |
| 2 | Qwen4 35B-A3B | unrestricted.sh | abliterated | 0.05 | 0.0075 | 0.16 | 1M | 0.49 | ★ |
| 3 | Qwen4 35B | Unlid | abliterated | 0.053 | 0.008 | 0.17 | 1M | 0.53 | ★ |
| 4 | Qwen4 35B | BazaarLink | abliterated | 0.055 | 非公開 | 0.176 | 1M | 0.54 | ★ |
| 5 | Qwen4 35B A3B | Silk Compute | uncensored | 0.10 | 0.01 | 0.30 | 1M | 0.93 | ★ |
| 6 | Qwen4 35B A3B | Outrun | uncensored FP8 | 0.10 | 0.02 | 0.32 | 1M | 0.99 | ★ |
| 7 | DeepSeek V4.1 Flash 1017 | Lutheos (Max plan) | abliterated | 0.08 | 0.0104 | 0.32 | 1M | 0.98 | ★★★ |
| 8 | GLM 5.3 Flash | AbliteratedLLM | abliterated | 0.0977 | 0.0098 | 0.3421 | 1M | 1.05 | ★★ |
| 9 | DeepSeek V4.1 Flash | Dagon | abliterated | 0.099 | 非公開 | 0.396 | 1M | 1.22 | ★★★ |
| 10 | DeepSeek V4.1 Flash 1017 | Lutheos | abliterated | 0.10 | 0.013 | 0.40 | 1M | 1.23 | ★★★ |
| 11 | DeepSeek V4.1 Flash 1017 | Refuseless | abliterated | 0.12 | 0.019 | 0.45 | 1M | 1.38 | ★★★ |
| 12 | GLM 5.3 Flash | OpenUncensored | uncensored | 0.11 | 非公開 | 0.45 | 1M | 1.38 | ★★ |
| 13 | DeepSeek V4.1 Flash 1017 | BazaarLink | abliterated | 0.12 | 非公開 | 0.45 | 1M | 1.38 | ★★★ |
| 14 | DeepSeek V4.1 Flash | OpenUncensored | uncensored | 0.12 | 非公開 | 0.45 | 1M | 1.38 | ★★★ |
| 15 | DeepSeek V4.1 Flash 1017 | Unlid | abliterated | 0.13 | 0.02 | 0.48 | 1M | 1.47 | ★★★ |
| 16 | Qwen4 35B-A3B | Oathbreaker | abliterated | 0.16 | 0.02 | 0.48 | 131K | 1.49 | ★ |
| 17 | GLM 5.3 Flash | Refuseless | abliterated | 0.12 | 0.025 | 0.50 | 1M | 1.53 | ★★ |
| 18 | GLM 5.3 Flash | Boundless | abliterated | 0.15 | 0.03 | 0.50 | 1M | 1.54 | ★★ |
| 19 | GLM 5.3 Flash | Unlid | abliterated | 0.13 | 0.027 | 0.54 | 1M | 1.65 | ★★ |
| 20 | GLM 5.3 Flash | Dagon | abliterated | 0.132 | 非公開 | 0.55 | 1M | 1.69 | ★★ |
| 21 | GLM 5.3 Flash | Venice | uncensored | 0.165 | 0.033 | 0.55 | 1M | 1.70 | ★★ |
| 22 | Qwen4 35B A3B | NanoGPT | uncensored | 0.10 | 0.01 | 0.60 | 262K | 1.83 | ★ |
| 23 | GLM 5.3 Flash | NanoGPT | uncensored | 0.20 | 非公開 | 0.80 | 1M | 2.46 | ★★ |
| 24 | GLM 5.3 Flash | Dreamtune | abliterated | 0.25 | 非公開 | 0.80 | 1M | 2.47 | ★★ |
| 25 | DeepSeek V4.1 Flash 1017 | Silk Compute | uncensored | 0.24 | 0.032 | 0.90 | 1M | 2.75 | ★★★ |
| 26 | GLM 5.3 Flash | Silk Compute | uncensored | 0.24 | 0.06 | 1.00 | 1M | 3.07 | ★★ |
| 27 | GLM 5.3 Flash | Morse | uncensored | 0.225 | 0.075 | 1.00 | 1M | 3.08 | ★★ |
| 28 | GLM 5.3 Flash | MagmaRouter | Xploded | 0.30 | 0.20 | 1.00 | 1.05M | 3.24 | ★★ |
| 29 | Qwen3.8 27B | NEAR AI | abliterated | 0.04 | 非公開 | 1.35 | 262K | 4.06 | ★★ |
| 30 | GLM 5.3 | OpenUncensored | uncensored | 0.39 | 非公開 | 1.32 | 1M | 4.07 | ★★★ |
| 31 | GLM 5.3 | NanoGPT | abliterated | 0.429 | 0.165 | 1.452 | 262K | 4.57 | ★★★ |
| 32 | DeepSeek V4.1 Flash 1017 | unrestricted.sh | abliterated | 0.43 | 0.08 | 1.50 | 1M | 4.65 | ★★★ |
| 33 | GLM 5.3 | Refuseless | abliterated | 1.00 | 0.15 | 2.00 | 1M | 6.32 | ★★★ |
| 34 | GLM 5.3 | BazaarLink | abliterated | 1.10 | 非公開 | 2.20 | 1M | 6.91 | ★★★ |
| 35 | Kimi K3.1 Pro | Unlid | abliterated | 1.34 | 0.15 | 2.67 | 1M | 8.40 | ★★★ |
| 36 | Kimi K3.1 Pro | AbliteratedLLM | abliterated | 1.35 | 0.135 | 2.70 | 1M | 8.52 | ★★★ |
| 37 | Kimi K3.1 Pro | Dagon | abliterated | 1.375 | 非公開 | 2.75 | 1M | 8.64 | ★★★ |
| 38 | Kimi K3.1 Pro | OpenUncensored | uncensored | 1.50 | 非公開 | 3.00 | 1M | 9.42 | ★★★ |
| 39 | Kimi K3.1 Pro | BazaarLink | abliterated | 1.65 | 非公開 | 3.30 | 1M | 10.36 | ★★★ |

指数が同じでも、ラベル（abliterated / uncensored / Xploded / Outlaw 等）は同一重みとは限らない。低い順に並べた上で、品質は §3 で補正する。

---

## 3. モデル別の位置づけ（品質補正）

| モデル | 用途 | 品質メモ | 長時間コーディングの可否 |
| --- | --- | --- | --- |
| Qwen4 35B A3B | デイリー、軽い量産 | 安いが大型モデルより推論は劣る。MoE で高速 | 大規模は不向き。1M 文脈は長いログ向け |
| GLM 5.3 Flash | デイリー寄りの中量 | 安価でエージェント実績。HF コミュニティで「最安の reliable agent」 | 中規模まで。1 日 $3 前後 |
| DeepSeek V4.1 Flash 1017 | 高強度の主力 | セキュリティ系ベンチ首位級、1M 文脈、エージェント適性。HF ランキングで uncensored 1 位 | 可。Lutheos は ZDR・FP8・出力 65,536・163 tok/s。出力を大量に吐くなら上限の大きい Kimi も検討 |
| GLM 5.3 | 高強度 | Flash より大型で品質上 | 可。ただし単価は DeepSeek の数倍 |
| Kimi K3.1 Pro | 最高品質帯 | GPQA 92.8、1M 文脈・最大 922K 出力。Terminal-Bench は要確認 | 可。最も高い。長時間の大量出力に向く |

---

## 4. デイリー（B）用の実用順

安さだけで品質を落とさない範囲で。

1. **GLM 5.3 Flash / AbliteratedLLM** — 指数 1.05、1 日 $2.7 概算。速度と品質のバランス。
2. **Qwen4 35B A3B / Dagon** — 指数 0.46、1 日 $1.2 概算。最安。単発修正向け。
3. **Qwen4 35B / unrestricted.sh** — 指数 0.49。同程度。
4. **DeepSeek V4.1 Flash / Dagon** — 指数 1.22。デイリーでも品質を落としたくない場合。

デイリーは**小モデルへ寄せる**のが最も効く。大型は 1 回の修正でも出力単価が重い。

---

## 5. 高強度（A）用の実用順

長時間・複数日は**出力単価とキャッシュ**で決まる。入力の安さに釣られない。

1. **DeepSeek V4.1 Flash 1017 / Lutheos** — 指数 1.23（Max plan で 0.98）。ZDR、キャッシュ公開、1M 文脈、画像可。
2. **DeepSeek V4.1 Flash 1017 / Refuseless** — キャッシュ公開（$0.019）、1 日 $3.8 概算。出力上限大。
3. **DeepSeek V4.1 Flash 1017 / BazaarLink** — 指数 1.38、台湾請求。
4. **DeepSeek V4.1 Flash / Dagon** — 指数 1.22。プロバイダは 10〜12% マークアップだが安い。
5. **GLM 5.3 / OpenUncensored** — 品質を上げる場合。指数 4.1。
6. **Kimi K3.1 Pro / Unlid** — 最高品質。指数 8.4、1 日 $30 概算。

高強度のコツ:
- 出力上限の大きいルートを選ぶ（Kimi は 922K まで、DeepSeek は 64K 級）。
- キャッシュ単価が公開され、実際に効くルートを使う（Refuseless, AbliteratedLLM, Unlid は cache 公開）。
- 1 セッションを長く保ち、プレフィックスを再利用する。毎回新規に組み直すとキャッシュが効かない。

---

## 6. 1 日コスト試算（入力 50M・出力 4M・キャッシュ 80%）

| 構成 | 1 日概算 | 備考 |
| --- | --- | --- |
| Qwen4 35B / Dagon | $1.2 | 最安・軽作業 |
| GLM 5.3 Flash / AbliteratedLLM | $2.7 | デイリーの上限 |
| DeepSeek V4.1 Flash / Refuseless | $3.8 | 高強度の下限 |
| DeepSeek V4.1 Flash / Dagon | $3.0 | 同等 |
| DeepSeek V4.1 Flash / Lutheos | $3.1（Max plan $2.5） | 直契約・ZDR |
| GLM 5.3 / OpenUncensored | $11.1 | 品質重視 |
| Kimi K3.1 Pro / Unlid | $30.1 | 最高品質 |
| Kimi K3.1 Pro / MagmaRouter | $257 | 最も高い。避ける |

月 25 日で換算すると、DeepSeek 主力でも約 $75〜95/月、Kimi 主力だと約 $750/月。**デイリーを小モデルに落とすだけで総額は数分の一**になる。

---

## 7. 選定チェックリスト

- [ ] そのモデルは本当に必要か（デイリーに大型を当てていないか）
- [ ] 出力単価は入力の 3 倍以内か
- [ ] キャッシュ単価が公開され、実際に効くか
- [ ] 出力上限は用途に足りるか（長いファイル生成・長時間）
- [ ] 文脈長は足りるか（131K で長時間は不可）
- [ ] レート制限・同時実行数は足りるか
- [ ] API 形式（OpenAI / Anthropic）は道具に合うか
- [ ] プロンプト保存・学習利用の条件は許容できるか
- [ ] 支払い手段・返金条件（Lutheos は暗号資産のみ・返金原則不可）は許容できるか
- [ ] 障害時の代替ルートを決めたか

---

## 8. 注意

- **unmodified（stock）は載せない**。Refuseless の DeepSeek stock は $0.01/0.002/0.08（指数 0.24）と激安だが拒否が残るため、このランキングからは除外している。abliterated 等は別物として扱う。
- **同一モデルでもラベルで品質が違う**。fast / thinking / cyber は別物。混同しない。
- **Dagon 等のゲートウェイは価格が倍表示**（$0.119〜0.396 のように）。安い側の数値を採用する。なお Dagon は Lutheos 等への前段で、自社ページは $0.11 と表示する。Lutheos 直（$0.10）の方が素直で安い。
- **Lutheos 固有の制約**: 支払いは暗号資産のみ、返金は原則不可（未使用残高は法令上必要か請求誤りのみ）。Max plan は 30 日・自動更新なし。GLM 5.3 Flash はメンテ中の時期がある。
- **ルータは拒否を消さない**。重みは転送先のもの。
- **Oathbreaker は文脈 131K 固定**。1M 前提の長時間には不足。
- **OpenRouter は先端 abliterated を載せない**。幅・fallback 専用。
- **PPQ / Obscurify / Morpheus は概して高い**。Fallback 用。
- 価格は週で動く。この表は判断の出発点で、確定値ではない。

---

## 9. 出典（確認日 2026-12-07）

- The Inference Directory, モデル別価格比較 — https://inferencedirectory.xyz/cybersec/models/compare/
- The Inference Directory, モデル一覧 — https://inferencedirectory.xyz/cybersec/models/
- BazaarLink, «Uncensored DeepSeek API Guide», 2026-12-07 — https://bazaarlink.ai/en/blog/abliterated-uncensored-deepseek-api-guide-en
- Abliterator, «14 providers compared», 2026-12-07 — https://abliterator.ai/blog/best-uncensored-llm-apis-2026
- OrcaRouter, «abliterated API map», 2026-11-27 — https://www.orcarouter.ai/blog/abliterated-api-landscape-2026
- Lutheos, モデルページ — https://lutheos.com/models/deepseek-v4.1-flash-abliterated（2026-12-08 確認）
- Dagon, «DeepSeek V4.1 Flash Abliterated» — https://inference.dagon.so/models/deepseek-v4.1-flash-abliterated（2026-12-08 確認）
