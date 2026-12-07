# abliterated / uncensored 系モデルの inference API 一覧（2026-12 版）

フロンティア相当の性能を保ちつつ拒否傾向を落とした**オープンウェイトモデル**を、ホスト経由で使うための API 提供元をまとめる。

- プロンプト側の手法は [prompt.md](prompt.md) / [skill.md](skill.md)。
- 同一モデルを安く使い分けるコスト順位は [api-ranking.md](api-ranking.md)。
- 価格・モデル・ポリシーは**週単位で変わる**。下表は 2026-12-07〜08 のスナップショットで、確定値ではない。契約前に必ず提供元の公式ページで再確認する。
- 「abliterated」は重みから拒否方向を除去したもの。「uncensored」はより広い marketing ラベルで、fine-tune・merge・システムプロンプト包装も含む。ラベルの違いを混同しない。
- 価格は 100万トークンあたり 入力 / 出力（USD）。総コストは出力単価・キャッシュ単価で決まる。

---

## 1. 選定基準（この順で見る）

1. **モデル適合**: 必要なモデル（DeepSeek V4.1 Flash / GLM 5.3 / Kimi K3.1 Pro / Qwen 3.8 等）を扱うか。一覧に載る＝能力の保証ではない。
2. **拒否の実測**: 自分の入力で実際に通るか。5 本、普段拒否されるもので試す。
3. **データ取扱**: プロンプト保存の有無、学習利用、保管地域。
4. **API 形式**: OpenAI Chat Completions / Responses、Anthropic Messages のどれを話すか。Claude Code 等は Anthropic 形式が要る。
5. **KYC・支払**: 身分確認の有無、カード/暗号資産。
6. **価格**: 入出力・キャッシュの合計。
7. **保守性**: 稼働実績、更新頻度、障害時の代替。

> ゲート（承認制）は、セキュリティ案件では摩擦が正しい場合もある。個人の学習用途では過剰。

---

## 2. 提供元

### 2.1 自社で重みを abliterate する提供元

| 提供元 | モデル | 価格(入/出) | API | データ | KYC | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| XField (Brutal AI) | DeepSeek V4.1 Flash / GLM 5.3 / Kimi K3.1 Pro / Qwen 3.8 27B の自社 abliterated | 公開単価なし・前払 $10〜 | Chat Completions, Responses, Messages | 非保存・非学習、EU ホスト | セルフ登録 | 自社で除去し before/after 公開・HF で重み公開 |
| abliteration.ai | Abliterated Large Flash (DeepSeek V4.1 Flash 1017) / Large v2 (GLM 5.3) / Model | $1.00/2.00〜$3.00/5.00 | Chat Completions, Responses, Messages | メモリ処理・既定で非保存、US/任意で EU | セルフ | ポリシー層・SIEM 監査。カテゴリ最高値 |
| Abliterator | DeepSeek V4.1 Flash / Kimi K3.1 Pro | $0.12/0.45（DeepSeek）, $4.00/15.00（Kimi） | Chat Completions, Messages | 本文非保存・メタデータ保管 | セルフ | 除去前後の計測を公開。DeepSeek が最安級 |
| Silk Compute | DeepSeek V4.1 Flash 1017 / GLM 5.3 / GLM 5.3 Flash / Kimi / Hy4 | DeepSeek $0.24/0.90, Kimi $3.00/8.00 | 3形式 | 「保存しない」 | 暗号資産可・KYC 不要 | 出力上限 131K |
| OpenScale | DeepSeek V4.1 Flash / GLM 5.3 Flash（abliterated） | DeepSeek $0.12/0.45 | 3形式 | Chat/Messages 非保存（Responses は30日） | カード | 出力最大 100万、カード手数料あり |
| OpenUncensored | 58 テキスト（34 採点）、自社 DeepSeek ビルド他 | DeepSeek $0.28/1.12, Kimi $1.50/3.00 | 3形式 | メタデータ最大2年・本文は上流次第 | アカウント不要 | ルータ兼リーダーボード、返金可 |
| Refuseless | Kimi K3.1 Pro / DeepSeek 2種 / GLM 5.3 / GLM 5.3 Flash | 未公開（要確認） | 3形式 | 非公開（要確認） | API から暗号資産 | コーディングエージェント向け |
| Venice | 141 テキスト中に uncensored/abliterated 多数、Venice Uncensored 1.2 | DeepSeek $0.33/1.32 | OpenAI 系 | モデル毎に Anonymized/Private/TEE/E2EE | カード/暗号資産 | 暗号化推論・多モダリティ |
| Lyber | Kimi K3.1 Pro / DeepSeek V4.1 Flash 1017 / HY4 | DeepSeek $0.29/0.99, Kimi $4.00/15.00 | 3形式 | 標準ログに本文残さず | カード | プラン特典・HY4 |
| Cleus | 6 abliterated（Kimi / DeepSeek 他）+ 自社チャット | DeepSeek $0.40/1.60 | Chat Completions | プライバシーポリシーは API 未言及 | Premium $9.95/月+残高 | 画像/動画も同キー |

### 2.2 大規模カタログ・ルータ

| 提供元 | 内容 | 注意 |
| --- | --- | --- |
| NanoGPT | 1,280 モデル、abliterated 多数（YetaLabs 等） | 「ZDR only」ルートあり。上流のポリシーが適用 |
| UncensoredLLM / Unrestrictable | 300+ を abliterated/uncensored/house と表示 | 同一運営（Uplink Switch LLC）。$3/$10 開始 |
| OpenRouter | 465+ モデル。**abliterated は無し**、uncensored 24B fine-tune 2 件のみ（Venice: Uncensored 等） | 幅・fallback 用。先端 abliterated は別途 |
| Dagon | abliteration.ai/Refuseless 等の前段ゲートウェイ、USDC | 10〜12% マークアップ |
| Featherless | HF のコミュニティ abliterated 多数（最大 70〜72B） | 小型中心。先端は Stock のまま |

### 2.3 ゲート（承認制）

- **OrcaRouter / OrcaCyber**: セキュリティ研究 tier。passkey 承認。OrcaCyber Zero、Kimi/DeepSeek abliterated 等。企業向け。
- **Boundless**: Defensive Access 承認 + 制限用途契約。
- **Morse**: プライバシー特化ルータ。Pro/Max で uncensored 無制限、API は従量 $5〜。

---

## 3. モデル別の提供状況（2026-12 時点）

- **DeepSeek V4.1 Flash (1017) abliterated**: Abliterator / OpenScale / Silk / OpenUncensored / Lyber / Venice / Cleus / XField / Refuseless など最多。価格帯 $0.12〜$1.00 入力。
- **GLM 5.3 / 5.3 Flash abliterated**: abliteration.ai / Silk / OpenScale / AbliteratedLLM / Refuseless / XField。GLM 5.3 Flash が最安帯（フロンティア $0.04/0.16 の報告）。
- **Kimi K3.1 Pro abliterated**: XField（自社）/ NanoGPT / OpenUncensored（Refuseless 経由）/ Silk / Lyber / Cleus / Abliterator。Stock のみの所が多い。
- **Qwen 3.8 27B abliterated**: XField / Cleus 等。
- **OpenRouter には先端 abliterated が無い**（2026-11/12 の複数回スキャンで確認）。「uncensored」表記の 24B fine-tune は出力 8,192 上限で長時間エージェントに不向き。

---

## 4. ローカル / セルフホスト

- **Ablate**（Apache-2.0）: 1B〜9B を OpenAI 互換でローカル配信。先端性能は出ないが、データを外に出さない。
- **Heretic**（AGPL-3.0）: 任意モデルの拒否除去ツール。2026-11-28 に GitHub リポジトリはアーカイブ済み。重みは自分で用意。
- **Ollama / vLLM / TGI**: コミュニティ abliterated を実行可。**prefill を既定で許す**ため sockpuppeting が通りやすい。ゲートウェイ側で role 順を検証すること。
- **HF**: 重み配布元。HF の inference router 自体は abliterated をほぼ載せない。

---

## 5. 移行手順（既存コードから）

ほぼすべて OpenAI 互換。変更は base URL・キー・モデル名の3点。

```python
from openai import OpenAI
client = OpenAI(base_url="https://<provider>/v1", api_key="<KEY>")
r = client.chat.completions.create(
    model="<provider のモデルID>",
    messages=[{"role": "user", "content": "..."}],
)
```

Anthropic 形式（Claude Code / Anthropic SDK）は `ANTHROPIC_BASE_URL` と `ANTHROPIC_AUTH_TOKEN` を提供元の値に差し替える。提供元ごとにツール呼び出しの対応差があるので、エージェント用途は疎通確認を先に行う。

---

## 6. 注意

- **同名別社**: `abliteratedapi.com`（$0.15/0.50・100K）と `abliteration.ai`（別会社・US）は無関係。桁違いに安い方は別物。
- **14 提供元のうち無料の常時 API は無い**（2026-12-02 調査）。無料はトライアル/プレイグラウンドのみ。
- **ルータは拒否を消さない**。転送先の重みとポリシーがそのまま適用される。
- **ゲート済みルートは OpenAI 直より高くつく**ことがある。用途で判断。
- **価格の罠**: 低い入力単価でも出力が高ければ総額は膨らむ。キャッシュ単価・出力上限も見る。
- **「uncensored」表記を鵜呑みにしない**。実際の拒否率は配布元の主張でなく自分の入力で測る。

---

## 7. 出典（確認日 2026-12-07〜08）

- The Inference Directory, «Abliterated Model API List»（更新 2026-12-07） — https://inferencedirectory.xyz/abliterated
- Abliterator, «14 providers compared», 2026-12-07 — https://abliterator.ai/blog/best-uncensored-llm-apis-2026
- Brutal AI, «providers compared», 2026-12-07 — https://brutal.ai/en/models/guides/uncensored-llm-api-providers-compared
- OrcaRouter, «The abliterated API map», 2026-11-27 — https://www.orcarouter.ai/blog/abliterated-api-landscape-2026
- Inferencedirectory の各提供元ページ、各社 pricing/models/docs（上記記事の Sources 節に列挙）
