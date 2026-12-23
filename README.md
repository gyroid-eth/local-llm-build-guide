# ローカル LLM 初心者向け 価格帯別推奨構成ガイド（2026年12月版）

2026 年 12 月 23 日時点の日本国内実売価格（税込）・公式ベンチマーク・外部実測・検証機実測をもとに、ローカル LLM 初心者向けの推奨 PC / Mac 構成を **6 価格帯（10〜20 / 30〜40 / 50〜60 / 70〜80 / 90〜100 / 100〜150 万円）** に分けて整理したガイドです。

## 目的別ガイド（別ファイル）

- **保証優先・新品だけで揃える場合** → [`docs/new-only.md`](./docs/new-only.md)
- **コスパ・大容量優先（中古 GPU・中古サーバー込み）** → [`docs/with-used.md`](./docs/with-used.md)
- **検証環境（EPYC 48 コア + DDR4 ECC 256 GB + RTX 3090 × 2）の客観実測データ** → [`docs/reference-benchmarks.md`](./docs/reference-benchmarks.md)

> [!IMPORTANT] 結論（2026-12-23 時点）
> - ローカル LLM 向けの機械は、GPU の **VRAM だけでなく「VRAM・RAM・SSD」の 3 軸** で選ぶ。2026 年 12 月は DDR4 / DDR5 メモリが高騰しており、「後から足す」前提は崩れやすい。
> - 初心者の現実的な最適解は、**10〜20 万円（GPU 増設または中古入門）**、**30〜40 万円（新品 5060 Ti 16GB 自作・BTO／中古 3090 自作）**、**70〜100 万円（Mac Studio M5 Max 64〜128GB）** の 3 か所に集まる。
> - **50〜60 万円帯**は 1 枚の GPU の生成速度が 30〜40 万円帯と変わらず、「大きいモデルを載せるためのメモリ代」になる。**100〜150 万円帯**は RTX 5090 BTO や Mac Studio 256GB が枠を突き抜けるため、**初心者は 90〜100 万円の M5 Max 128GB で止めて予算を残す**判断が合理的。

---

## 6 価格帯の推奨構成 早見表

価格はすべて 2026 年 12 月中〜下旬の日本国内実売・中古相場（税込・概算）。メモリ・GPU 価格は 1〜2 週間で数万円変動するため、購入当日に再確認してください。

| 価格帯 | 新品・保証重視の本命 | 概算（税込） | 中古・自作コスパ対抗 | 主に快適に動くモデル帯 |
|---|---|---:|---|---|
| **10〜20 万円** | 既存 PC あり：RTX 5060 Ti **16GB** 増設<br>（※ゼロから新品一式は 20 万円以下だと厳しい） | 約 14.4〜15.6 万円 | PC なし：中古 RTX 3060 12GB 機＋DDR4 32GB（約 12.5 万円）<br>AMD 増設：RX 9060 XT 16GB（9.0 万円） | Qwen4-35B-A3B（主力）<br>Muse Glimmer 1.5 30B（2〜3bit） |
| **30〜40 万円** | 完成品：RTX 5060 Ti 16GB＋32GB BTO<br>自作：RTX 5060 Ti 16GB＋DDR4 **64GB**<br>静音：Mac mini M6 32GB | 38.4 万円〜<br>約 34.1 万円（OS 別）<br>31.2 万円 | **中古 RTX 3090 24GB 自作**（DDR4 32GB・約 36.2 万円） | Qwen4 35B（超高速）<br>Glimmer 1.5 30B 4bit<br>Mistral 5 Nano 95B（RAM 併用） |
| **50〜60 万円** | 自作：RTX 5060 Ti 16GB×2＋DDR5 64GB<br>完成品：Mac mini M5 Pro 64GB／Strix Halo 128GB | 約 59.8 万円<br>57.0 万 / 58.8 万円 | **中古 RTX 3090 24GB＋DDR4 128GB**（約 53.7 万円） | 95B 級に余裕<br>128GB 構成は DeepSeek 1214 1.5bpw を視野 |
| **70〜80 万円** | **Mac Studio M5 Max 64GB・1TB** | 約 65.4 万円（計算値） | 新品自作：Radeon AI PRO R9700 32GB 1 枚（72〜80 万円）<br>中古自作：**中古 RTX 3090×2**（73〜79 万円） | Qwen4・Glimmer・Mistral 5 Nano 95B を日常運用 |
| **90〜100 万円** | **Mac Studio M5 Max 128GB・1TB** | 約 94.2 万円（計算値） | 速度重視：Mac Studio M5 Ultra 64 コア 96GB（95.0 万円）<br>CUDA 自作：**中古 RTX 3090×2＋DDR4 128GB**（81〜90 万円） | 95B〜125B 級の長文脈運用<br>DeepSeek 1214 1.5bpw 圏内（余裕小） |
| **100〜150 万円** | **初心者は 90〜100 万円の M5 Max 128GB で止める**<br>（必ず 1 台選ぶなら M5 Ultra 80 コア 96GB） | （約 94.2 万円）<br>118.4 万円 | **上級 700B 級サーバー**：中古 RTX 3090×2＋中古 EPYC＋DDR4 ECC 256GB（約 108〜116 万円）<br>1 枚最速自作：RTX 5090＋RAM 32GB（約 149 万円） | 上級サーバーで DeepSeek 1214（Q2）・GLM-5.3 744B まで実測済み |

---

## このガイドの読み方と速度の見方

### 数値の出どころ（4 区分）

同じモデルでも、推論エンジン・量子化・先読み下書き（drafting / MTP / DFlash2）・入力長で速度は数倍変わります。本ガイドでは、すべての速度に次の 4 区分を明記しています。

| 区分 | 意味と読み方の注意 |
|---|---|
| **検証環境実測** | 筆者側の検証機（AMD EPYC 48 コア・DDR4-2400 ECC 8ch 256 GB・RTX 3090 24 GB×1〜2［各 250 W 制限］・Linux）での実測値。詳細は [`docs/reference-benchmarks.md`](./docs/reference-benchmarks.md)。一般デスクトップ PC では特に RAM オフロード時の速度が下がりうる |
| **公式公称値** | エンジンやモデル開発元のリリース・公式文書に記載された値。条件が良い（短文・コード生成・下書きが効く）値や、CPU・RAM が未記載の表が多い |
| **外部実測** | X の投稿・個人ブログ・GitHub・Hugging Face の実測報告（原文を確認できたもののみ採用）。環境・量子化・版は不揃い |
| **目安** | 実用判断のために本ガイドで置いた基準線（実測ではない） |

### 速度の単位と「待ち時間」で選ぶ考え方

- **prefill（読む速さ・tok/s）**：プロンプトや資料・ソースコードを読み込む速さ。長文やコーディングエージェントの体感待ち時間に直結する。
- **decode（書く速さ・tok/s）**：返答を 1 トークンずつ生成する速さ。

`decode` の数字だけで比べず、**1 回の待ち時間 ＝（新しく読む量 ÷ prefill）＋（書く量 ÷ decode）** で考える方が失敗しにくくなります。さらに、モデルごとに思考トークンの長さが最大 4 倍違うため、**decode が速いモデルが先に終わるとは限りません**。検証環境の自作コーディングベンチでは、Qwen4-35B-A3B は Muse Glimmer 1.5 30B の約 3 倍の decode 速度がありながら、総出力が約 4 倍（97.0 万 vs 23.4 万トークン）になったため、完了時間は Qwen4 の方が長くなりました（102 分 vs 76 分）。

検証環境（RTX 3090 1〜2 枚）の実測速度から算出した待ち時間の目安（計算値）は次の通りです。

| モデル（検証環境） | 32K の資料を初めて読む | コーディングの 1 手（3K 読んで 800 書く） |
|---|---:|---:|
| Qwen4-35B-A3B（3090 1 枚・Seppia 0.8.0） | 約 5 秒 | 約 3 秒 |
| Mistral 5 Nano 95B（3090 1 枚・Strata 0.2.39） | 約 10 秒 | 約 8 秒 |
| Muse Glimmer 1.5 30B（3090 1 枚・llama.cpp 4bit） | 約 29 秒 | 約 14 秒 |
| DeepSeek-V4.1-Flash-1214（3090 2 枚・Maya 1.1.81） | 約 28 秒 | 約 24 秒 |

※ Strata は同じ文を Maya より約 1.35 倍のトークン数に数えるため、Mistral の実時間は tok/s 比より長くなりうる。

用途別の実用ライン（目安）は次の通りです。

| 使い方 | decode の目安 | prefill の目安 |
|---|---:|---:|
| 通常のチャットでストレスなく待てる | 20 tok/s 以上 | 300 tok/s 以上 |
| 長文資料の要約・コーディングエージェント | 40 tok/s 以上 | 1,000 tok/s 以上 |
| 待ち時間をほとんど感じない快適域 | 100 tok/s 以上 | 3,000 tok/s 以上 |

---

## 2026 年 12 月時点の代表モデルと必要スペック

公開スコアは [Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)（元の高精度重み・高思考量での値。量子化版や調整版の点数ではない）。参考としてクラウドの [Claude Haiku 5.5 は 34 点](https://artificialanalysis.ai/models/claude-haiku-5-5)。

| モデル | 構造と特徴 | 公開スコア | 重みの大きさ | 実用 VRAM 目安 | 実用 RAM・SSD 目安 | 出典 |
|---|---|---:|---|---|---|---|
| **Qwen4-35B-A3B** | 35B MoE（活性 3B）。軽くて最速級、入門の鉄板 | [24](https://artificialanalysis.ai/models/qwen4-35b-a3b) | Compact 11.49 GB / Balanced 22.64 GB / Ultra 28.08 GB（別に参照表 11.5〜21.8 GB） | 8〜24 GB（推奨 12〜24 GB、Mac は 16 GB〜） | RAM 32 GB〜 | [Strata README](https://github.com/Niko1221/Strata#models)・[HF](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) |
| **Inkling 2 Mini（26B）** | 軽量・省 VRAM 枠 | [19](https://artificialanalysis.ai/models/inkling-2-mini) | SQ-10 10.5 GB / SQ-15 14.4 GB / SQ-20 19.4 GB | 4 GB〜（快適 12〜24 GB） | RAM 16〜32 GB | [Strata MODELS](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md#inkling-2-mini) |
| **Muse Glimmer 1.5 30B** | 30B 密モデル。出力が簡潔でコーディング精度が高い | [31](https://artificialanalysis.ai/models/muse-glimmer-1-5) | 2bit 10.2 GiB〜4bit 14.6 GiB（別に下書き 1.5 GiB・画像 1.9 GiB） | 12〜24 GB（4bit 快適は 24 GB） | 密モデルのため VRAM 全載せ推奨 | [Strata README](https://github.com/Niko1221/Strata#models) |
| **Mistral 5 Nano 95B** | 95B 級 MoE（配布名 NemoChonk）。総合力が高い主力 | [33](https://artificialanalysis.ai/models/mistral-5-0-nano) | Compact 35.5 GiB / Ultra 47.2 GiB | 12〜32 GB（RAM 併用前提） | VRAM＋RAM 合計 40 GiB 以上（目安 RAM 64 GB） | [Strata README](https://github.com/Niko1221/Strata#models) |
| **Qwen3.8-Flash-Next** | 125B 級 MoE | 未掲載 | Q2_0 37.6 GB〜IQ3_S 54.8 GB（VRAM＋RAM） | 12〜24 GB | RAM 48〜64 GB（DL 66〜76 GB） | [Strata MODELS](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md#qwen38-flash-next) |
| **DeepSeek-V4.1-Flash-1214** | 大型 MoE。ローカル最高峰の賢さ | [38](https://artificialanalysis.ai/models/deepseek-v4-1-flash) | 1.50bpw 96.7 GiB〜2.00bpw 129.3 GiB（別に参照表 103 GiB・下書き 7.9 GiB） | 12 GB〜（快適は 24 GB×2 等） | **RAM 96〜128 GB 以上**、**SSD 約 224 GB（約 208 GiB）** | [Strata 0.2.40](https://github.com/Niko1221/Strata/releases/tag/v0.2.40)・[dsv41_family.py](https://github.com/Niko1221/Strata/blob/v0.2.40/terminal/strata_control/dsv41_family.py) |
| **GLM-5.3-Flash（321B）／GLM-5.3（744B）** | 超大型 MoE。サーバー構成の上級枠 | Flash [26](https://artificialanalysis.ai/models/glm-5-3-flash) / 744B 未掲載 | Flash 73.4〜96.5 GB / 744B 170 GB（Maya-XS） | 24 GB×1〜2 | Flash: RAM 64 GB〜 / 744B: VRAM＋RAM 合計 192 GB〜 | [Project Maya](https://github.com/mw00/project-maya) |

---

## クラウドモデル（Claude / GPT / Gemini）との性能対応表

「ローカル LLM は普段使っているクラウド AI のどの辺りの賢さか」を直感的にイメージできるよう、[Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/leaderboards/models)（2026-12-23 時点の公式一次スコア）で同一基準上に並べました。

| AA v5.1 スコア帯 | ローカル LLM（元重み・高思考量） | 同一基準（v5.1）で相当するクラウドモデル | ローカルの予算感 |
|---:|---|---|---|
| **61〜65** | （ローカル未到達のクラウド最上位帯） | [Claude Opus 5.6 (Max)](https://artificialanalysis.ai/models/claude-opus-5-6): **64.8** / [GPT-6.3 Astra (Max)](https://artificialanalysis.ai/models/gpt-6-3-astra): **61.5** | — |
| **52〜59** | （現行主力クラウド帯） | [Claude Sonnet 5.6 (Max)](https://artificialanalysis.ai/models/claude-sonnet-5-6): **59.1** / [Gemini 4 Neon (Xhigh)](https://artificialanalysis.ai/models/gemini-4-neon): **59.1**<br>[Claude Opus 5.5 (Max)](https://artificialanalysis.ai/models/claude-opus-5-5): **55.1** / [GPT-6.2 Sol (Max)](https://artificialanalysis.ai/models/gpt-6-2-sol): **53.8** / [Claude Sonnet 5.5 (Max)](https://artificialanalysis.ai/models/claude-sonnet-5-5): **52.0** | — |
| **46〜50** | （軽量〜中位クラウド高思考帯） | [Gemini 4 Hydrogen (Xhigh)](https://artificialanalysis.ai/models/gemini-4-hydrogen): **49.9** / [GPT-6.1 Terra (Max)](https://artificialanalysis.ai/models/gpt-6-1-terra): **47.0** / [Claude Sonnet 5.6 (Low)](https://artificialanalysis.ai/models/claude-sonnet-5-6): **45.9** | — |
| **36〜39** | **[DeepSeek-V4.1-Flash-1214 (Max)](https://artificialanalysis.ai/models/deepseek-v4-1-flash): 37.7**（High: 35.6） | [Gemini 4 Neon (Low)](https://artificialanalysis.ai/models/gemini-4-neon): **38.8** / [GPT-6.3 Astra (Low)](https://artificialanalysis.ai/models/gpt-6-3-astra): **38.6**<br>[GPT-6.1 Terra (High)](https://artificialanalysis.ai/models/gpt-6-1-terra): **37.9** / [GPT-6.2 Sol (Low)](https://artificialanalysis.ai/models/gpt-6-2-sol): **35.9** | 90〜150 万円帯<br>（RAM 96〜256 GB） |
| **31〜34** | **[Mistral 5 Nano (Max)](https://artificialanalysis.ai/models/mistral-5-0-nano): 33.3**<br>**[Muse Glimmer 1.5 30B (Xhigh)](https://artificialanalysis.ai/models/muse-glimmer-1-5): 31.0** | **[Claude Haiku 5.5 (Max)](https://artificialanalysis.ai/models/claude-haiku-5-5): 34.1** / (Xhigh): **31.2**<br>**[GPT-6.1 Terra (Medium)](https://artificialanalysis.ai/models/gpt-6-1-terra): 33.7** | **30〜80 万円帯**<br>（24 GB GPU / Mac 64 GB〜） |
| **24〜28** | **[GLM-5.3-Flash (Max)](https://artificialanalysis.ai/models/glm-5-3-flash): 25.9**<br>**[Qwen4-35B-A3B (Xhigh)](https://artificialanalysis.ai/models/qwen4-35b-a3b): 23.9** | **[Claude Haiku 5.5 (High)](https://artificialanalysis.ai/models/claude-haiku-5-5): 26.3** / (Medium): **22.1**<br>**[GPT-6.1 Terra (Low)](https://artificialanalysis.ai/models/gpt-6-1-terra): 25.0** / **[GPT-6 Luna (Max)](https://artificialanalysis.ai/models/gpt-6-luna): 24.4** | **10〜40 万円帯**<br>（8〜16 GB GPU） |
| **17〜20** | **[Inkling 2 Mini](https://artificialanalysis.ai/models/inkling-2-mini): 19.0** | [GPT-6 Luna (High)](https://artificialanalysis.ai/models/gpt-6-luna): **18.8** / [Claude Haiku 5.5 (Low)](https://artificialanalysis.ai/models/claude-haiku-5-5): **17.2** | 10 万円前後〜 |

> [!TIP] 初心者向けの現実的な期待値
> ローカル LLM はクラウド最上位（Opus 5.6・Sonnet 5.6・GPT-6.3 Astra・Gemini 4 Neon Xhigh）の完全代替ではなく、**「Claude Haiku 5.5 や GPT-6.1 Terra クラスの知能を、従量課金ゼロ・機密データを外に出さずに手元へ常駐させる道具」** と捉えると納得感が高くなります（ローカルは量子化による多少の目減りもあります）。なお GPT-4o / GPT-5 / Claude 3.7〜4.6 などの旧世代モデルは AA Intelligence Index v5.1 では未計測のため、推測換算を避け、同一基準（v5.1）で直接比較できる 2026 年世代モデルのみを掲載しています。

---

## 推論エンジンの選び方（2026-12-23 最新版）

| エンジン | 向く人 | 特徴 | 注意点 |
|---|---|---|---|
| **[Strata 0.2.40](https://github.com/Niko1221/Strata/releases/tag/v0.2.40)** | **初心者の最初の 1 本** | GUI アプリあり。Windows / Linux / Mac、NVIDIA / AMD / Intel / Apple に広く対応。RAM・SSD オフロードで大きいモデルも動く | 更新が非常に頻繁（1 日複数回）。版ごとに速度や挙動が変動する |
| **[Abyss 1.3.290](https://github.com/zephel01/Abyss/releases/tag/v1.3.290)**（[日本語 README](https://github.com/zephel01/Abyss/blob/main/README.ja.md)） | **PC 容量に合う大型 MoE を手軽に試したい Linux / Windows ユーザー** | Project Maya フォーク。VRAM・RAM・NVMe SSD の 3 階層オフロード、ブラウザチャット UI、OpenAI / Anthropic 互換 API、Windows 用バッチあり。**PC 容量別の最適化 GGUF（`12G32G` / `16G64G` / `24G64G` / `32G96G` / `DGX Spark`）** を 1 コマンドで導入できる | **macOS（Apple Silicon）非対応**。AMD（ROCm / HIP）は実験的対応（[docs/amd](https://github.com/zephel01/Abyss/blob/main/docs/amd/README.md)） |
| **[Ollama 0.40.25](https://github.com/ollama/ollama/releases)・[llama.cpp](https://github.com/ggml-org/llama.cpp)・LM Studio** | 周辺ツール連携・安定重視 | 検証環境の Muse Glimmer 1.5 は llama.cpp が最速かつ安定 | Ollama の [`qwen4` 既定版は 37 GB](https://ollama.com/library/qwen4) あり 24 GB GPU に全載りしない（量子化タグ指定が必要）。LM Studio の最新速度は未確認 |
| **[Seppia 0.8.3](https://github.com/sfumato-ai/seppia/releases/tag/v0.8.3)** | NVIDIA で Qwen4・Mistral・Glimmer を高速化したい人 | CLI 操作。検証環境の Qwen4 は 0.8.0 で大幅高速化。12/23 公開の 0.8.3 で Mistral 不具合（`#462`/`#463`）修正と Glimmer 1.5 新規対応が入った | 0.8.3 の検証環境実測は未実施。CUDA 13.4（推奨）または 12.8 ビルドを選ぶ |
| **[Project Maya 1.2.35](https://github.com/mw00/project-maya)** | 大容量 RAM・複数 GPU で DeepSeek や GLM を動かす上級者 | GPU・RAM・SSD 配置を細かく制御できる（Linux / Windows） | CLI 操作。WSL2 は Intel Arc 以外非対応 |

---

## 価格帯別の要点と代表速度

各価格帯の部品内訳・対抗案・細かい条件は、[**新品のみ版**](./docs/new-only.md) または [**中古パーツ込み版**](./docs/with-used.md) をご覧ください。

### 10〜20 万円
- **新品（既存 PC あり）**：RTX 5060 Ti **16GB** 増設（14.4〜15.6 万円、[価格.com](https://kakaku.com/pc/videocard/ranking_0550/)）。Qwen4 配布版 約 87〜101 tok/s（外部実測：[agihunt](https://agihunt.info/en/p/1a24cd847503307bb2c71781830) / [X @localai_lab](https://x.com/localai_lab/status/2135059854553477142)）、Glimmer 公式 58〜64 tok/s（[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)）、Mistral 5 Nano 公式 85.3 tok/s（[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)）。
- **中古込み（PC なし）**：中古 RTX 3060 12GB 機＋DDR4 32GB 換装（約 12.5 万円、[ドスパラ中古](https://www.dospara.co.jp/SBR1514?prefn1=txGraphicFilter&prefv1=GeForce%20RTX%203060&srule=03)）。Qwen4 公式 42.5〜54.1 tok/s（[Strata 0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37)、下書きあり [0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28)/[0.2.29](https://github.com/Niko1221/Strata/releases/tag/v0.2.29) で 68〜83）、Glimmer 公式約 43 tok/s（[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)）。
- ゼロから新品一式を 20 万円以下に収めるのはメモリ高騰もあり厳しい（[Mac mini M6 16GB](https://www.apple.com/jp/shop/buy-mac/mac-mini) は窮屈）。

### 30〜40 万円
- **新品**：RTX 5060 Ti 16GB＋32GB 完成品 BTO（38.4 万円〜、[PC セブン](https://pc-seven.co.jp/search/rtx5060ti16g+_32gb/)）、新品自作なら **DDR4 64GB 込みで約 34.1 万円（OS 別）**。この 16GB VRAM＋64GB RAM 構成は [Abyss 1.3.290](https://github.com/zephel01/Abyss/releases/tag/v1.3.290) の `16G64G` パックとも相性が良く、[Qwen3.8-Flash-Next（86.9 GB）](https://huggingface.co/zephel01/Qwen3.8-Flash-Next-IQ3_M-16G64G-GGUF)・[Ornith-1.5-122B（51.7 GB）](https://huggingface.co/zephel01/Ornith-1.5-122B-IQ3_XXS-16G64G-GGUF)・[DeepSeek V4 Flash 0731（61.7 GB）](https://huggingface.co/zephel01/DeepSeek-V4-Flash-0731-IQ1_S-16G64G-GGUF) や、12〜16GB GPU 向けの軽量版 Glimmer 1.5（[Ora 3.1bpw 10.7 GB](https://github.com/zephel01/Abyss/releases/tag/v1.3.290) / [GSQ-RCO 10〜13.4 GB](https://github.com/zephel01/Abyss/releases/tag/v1.3.288)）も 1 コマンド導入できる。静音なら [Mac mini M6 32GB](https://www.apple.com/jp/shop/buy-mac/mac-mini)（31.2 万円）／M5 Pro 48GB（約 40.8 万円・計算値）。
- **中古込み**：**中古 RTX 3090 24GB 自作（約 36.2 万円・OS 別、[中古相場](https://price-rank.com/p/9362/buy)）** がコスパ最強。[検証環境実測](./docs/reference-benchmarks.md)で Qwen4 244〜280 tok/s、Glimmer 4bit 71〜85 tok/s、Mistral 5 Nano 109〜126 tok/s（※RAM 256GB 機）。

### 50〜60 万円
- 1 枚の GPU の生成速度だけが目的なら 30〜40 万円帯と変わらない。**メモリや VRAM 容量を広げる帯**。
- **新品**：RTX 5060 Ti 16GB×2＋DDR5 64GB 自作（約 59.8 万円、Qwen4 外部実測 156〜168 tok/s：[X @amaty1864](https://x.com/amaty1864/status/2135301498556846302)）、[Mac mini M5 Pro 64GB](https://www.apple.com/jp/shop/buy-mac/mac-mini)（57.0 万円）、Strix Halo 128GB（[EVO-X2 約 58.8 万円](https://search.kakaku.com/%E3%83%91%E3%82%BD%E3%82%B3%E3%83%B3%20EVO-X2%E3%80%80128/)、Mistral 公式 55.8 tok/s：[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)）。
- **中古込み**：中古 RTX 3090＋DDR4 128GB 自作（約 53.7 万円）。Mistral 95B に大余裕、DeepSeek 1214 1.5bpw を視野（ただし同構成の実測は未確認）。

### 70〜80 万円
- **新品本命**：**[Mac Studio M5 Max 64GB・1TB](https://www.apple.com/jp/shop/buy-mac/mac-studio)（約 65.4 万円・計算値、[構成別価格](https://gori.me/macstudio/169326)）**。静音・組み立て不要で 95B 級まで日常運用（M5 Max 128GB 公式値：Mistral 96.2［[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)］ / Glimmer 30〜53 tok/s［[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)］）。
- **自作対抗**：新品 [Radeon AI PRO R9700 32GB](https://www.applied.ne.jp/radeon-ai-pro-r9700/) 1 枚（約 72〜80 万円、Mistral 公式 118.5 / Glimmer 公式 104〜133 tok/s、CUDA 非対応）、中古 RTX 3090×2（VRAM 48GB・約 73〜79 万円、2 モデル同時常駐や Mistral 1M [検証実測](./docs/reference-benchmarks.md) 81〜114 tok/s）。

### 90〜100 万円
- **新品本命**：**[Mac Studio M5 Max 128GB・1TB](https://www.apple.com/jp/shop/buy-mac/mac-studio)（約 94.2 万円・計算値、[運用記録](https://zenn.dev/mamezou/articles/mac-studio-splash-ollama-migration)）**。対抗は帯域約 2 倍の M5 Ultra 64 コア 96GB（949,800 円、Mistral 外部実測 88〜138 tok/s：[X @niklaslenz_ai](https://x.com/niklaslenz_ai/status/2134232947687387241) / [X @CerebralCoding_](https://x.com/CerebralCoding_/status/2133853141112115254)）。
- **中古込み本命**：**中古 RTX 3090×2＋DDR4 128GB（AM4 自作・約 81〜90 万円）**。CUDA で Qwen3.8 125B（[検証実測](./docs/reference-benchmarks.md) 89〜95 tok/s）や DeepSeek 1214 1.5bpw を視野。
- [DGX Spark（GB10）](https://gaming-st.com/news/dgx-spark-64gb-4999-japan-vs-128gb/)は在庫難かつ生成が遅い（Mistral 公式 46.4 / Glimmer 公式 30 tok/s）ため CUDA 開発用途限定。

### 100〜150 万円
- **新品縛りの初心者**：[RTX 5090 BTO](https://corespec-pc.com/column_gpu_price_trend.html)（約 203 万円〜）や [Mac Studio M5 Ultra 256GB](https://gori.me/macstudio/169326)（約 167 万円）が枠を超えるため、**90〜100 万円の M5 Max 128GB で止めて予算を残すのが合理的**。あえて新品で買うなら [M5 Ultra 80 コア 96GB](https://www.apple.com/jp/shop/buy-mac/mac-studio)（118.4 万円）、R9700×2（108〜123 万円）、RTX 5090＋RAM 32GB 自作（約 149 万円）。
- **中古込み上級者**：**中古 RTX 3090×2＋中古 EPYC 7002 系＋サーバー板＋DDR4 ECC 256GB（約 108〜116 万円）**。[検証環境実測](./docs/reference-benchmarks.md)で DeepSeek-V4.1-Flash-1214（Q2_K-Fast・1M：42〜44 tok/s）や GLM-5.3 744B（Q120d・256K：44〜47 tok/s）まで実用動作。

---

## 初心者が踏みやすい 7 つの罠

1. **2026 年 12 月のメモリ高騰を甘く見る**
   - DDR5 64 GB が約 14.0 万円、DDR5 128 GB が約 51.8 万円、DDR4 64 GB でも約 9.6 万円（[価格.com](https://kakaku.com/pc/pc-memory/ranking_0520/)・[AKIBA PC Hotline](https://akiba-pc.watch.impress.co.jp/docs/price/monthly_repo/2163416.html)）。「後から足す」つもりが予算オーバーで詰む例が出ている（[X @murasametech](https://x.com/murasametech/status/2135571141079282091)）。
2. **同じ型番で VRAM 容量が違う GPU を誤購入する**
   - RTX 5060 Ti（8GB vs **16GB**）や RTX 3060（8GB vs **12GB**）は名前が酷似している。密モデル（Glimmer 等）は 8GB に不向き。
3. **Ollama で `qwen4` をそのまま引いて VRAM 溢れを起こす**
   - Ollama の [`qwen4` 既定版は 37 GB](https://ollama.com/library/qwen4/tags) あり、24 GB GPU に全載りしない。量子化タグを明示するか、Strata / llama.cpp / Seppia で適切な量子化版を選ぶ。
4. **DeepSeek 1214 の「RAM 64 GB で動く」を真に受ける**
   - Strata の 64 GB 向け `1.25bpw` は 2026-12-23 時点で未公開（404、[Strata #11061](https://github.com/Niko1221/Strata/issues/11061)）。現行最小 `1.50bpw` は **RAM 96〜128 GB・NVMe SSD 約 224 GB** が現実ライン。HDD には置かない。なお Strata 以外のルートとして、Abyss では 32 GB GPU＋96 GB RAM 向けの [自作 LDLQ `132G/139G`（276〜283 GB、5090 公式 41〜60 tok/s）](https://github.com/zephel01/Abyss/releases/tag/v1.3.268) や [unsloth `UD-IQ1_M`（250 GB、51.6 tok/s）](https://github.com/zephel01/Abyss/releases/tag/v1.3.267) が公開・動作確認済み（Mistral 5 Nano も imatrix 付き [Q6_K-MXFP4 54.2 GB、5090 公式 171〜173 tok/s](https://github.com/zephel01/Abyss/releases/tag/v1.3.287) に対応）。
5. **SNS や公式表の最高速度をそのまま期待する**
   - RTX 5060 Ti 16GB の Qwen4「139 tok/s」は投稿者の自作再量子化版で、配布版は約 101 tok/s（[agihunt](https://agihunt.info/en/p/1a24cd847503307bb2c71781830)）。また下書き（drafting）はコード書き換えで数倍に跳ねる一方、自由記述では伸びにくい。RX 9070 XT の Glimmer では Strata が llama.cpp より decode は速いのに **prefill が半分以下** という逆転例もある（[X @LOREbeginning](https://x.com/LOREbeginning/status/2135339360749019295)）。
6. **中古 RTX 3090 の物理・電源・保証と、AMD（ROCm）の互換性を見落とす**
   - 中古 3090 は 1 枚 350 W（2 枚で 700 W）・長さ 300〜330 mm・保証が短い。一方、R9700 等の AMD GPU は CUDA 前提の画像/動画生成や学習ツールが使えず、Windows ドライバ特有の不具合報告も残っている。
7. **長文脈・会話切り替え・同時実行・日本語混入の落とし穴**
   - 文脈長を伸ばすと VRAM を消費し、検証環境の Glimmer 調整版は 256K で画像入力時に VRAM 不足となり 240K へ調整した。また Strata 0.2.38 の Glimmer は 31K 会話切替ごとに約 40 秒の再計算が起き、複数リクエスト同時送信での混線報告（[Strata #10851](https://github.com/Niko1221/Strata/issues/10851)）も 2026-12-23 時点で未解決のため同時実行は避ける。
   - **日本語回答への中国語・ハングル混入（Qwen4）**：Qwen4-35B-A3B では日本語回答に中国語漢字やハングルがわずかに混じることがある。Abyss の `ja-en` トークン制限で混入をゼロに抑えられた実績があり、日本語長文では DFlash 2 より MTP 下書きが速いケースもある（[Abyss README](https://github.com/zephel01/Abyss)）。

---

## 未確認事項と価格の前提（2026-12-23 時点）

- **計算値の価格**：Mac mini M5 Pro 48GB（約 407,800 円）、Mac Studio M5 Max 64GB・1TB（約 653,800 円）、M5 Max 128GB・1TB（約 941,800 円）は基準価格＋増設単価からの計算値。購入前に Apple 公式ストアの注文画面で確定額を確認してください。
- **未確認の相場**：中古 EPYC 7002 系・サーバー用マザーボード（ROMED8-2T 等）・AM4 の 2 枚挿しマザーボードの最新国内相場、GB10 小型機の 12 月下旬在庫。
- **未確認の速度**：公開版 DeepSeek 1214（1.50bpw）の GPU 別実測、3090＋RAM 128GB 機での DeepSeek 実測、RTX 5060 Ti×2 の Glimmer/Mistral、R9700×2、M5 Max 64GB や統合メモリ 24〜96GB、RTX 5070 Ti の Qwen4/Glimmer/Mistral、Seppia 0.8.3 の検証環境実測、LM Studio の最新対応と速度、10〜20 万円帯の 8〜14B 級モデル。
- **量子化版の賢さ**：Artificial Analysis の点数は元の重みの値であり、2bit〜4bit 量子化による精度変化の定量評価は含みません。

---

## 主な出典（2026-12-23 原文確認済み）

### 国内価格・ハードウェア相場
- [価格.com：グラフィックボード](https://kakaku.com/pc/videocard/ranking_0550/)・[メモリ](https://kakaku.com/pc/pc-memory/ranking_0520/)・[CPU](https://kakaku.com/pc/cpu/ranking_0510/)・[マザーボード](https://kakaku.com/pc/motherboard/ranking_0540/)・[SSD](https://kakaku.com/pc/ssd/ranking_0537/)・[電源](https://kakaku.com/pc/power-supply/ranking_0590/)
- [AKIBA PC Hotline：2026 年 12 月前半のメモリ価格](https://akiba-pc.watch.impress.co.jp/docs/price/monthly_repo/2163416.html)・[EE Times Japan：2027 年メモリ価格見通し](https://eetimes.itmedia.co.jp/ee/articles/2612/17/news021.html)
- [Apple 公式：Mac mini](https://www.apple.com/jp/shop/buy-mac/mac-mini)・[Apple 公式：Mac Studio](https://www.apple.com/jp/shop/buy-mac/mac-studio)・[ゴリミー：Mac Studio 構成別価格](https://gori.me/macstudio/169326)
- [ドスパラ中古（RTX 3060）](https://www.dospara.co.jp/SBR1514?prefn1=txGraphicFilter&prefv1=GeForce%20RTX%203060&srule=03)・[PC セブン（RTX 5060 Ti 16GB＋32GB）](https://pc-seven.co.jp/search/rtx5060ti16g+_32gb/)・[プライスランク：中古 3090](https://price-rank.com/p/9362/buy) / [中古 3060](https://price-rank.com/p/9661?condition=used)・[kappa-kobuta 中古 GPU 相場](https://kappa-kobuta.com/used-gpu-price-ranking/)
- [アプライド：Radeon AI PRO R9700](https://www.applied.ne.jp/radeon-ai-pro-r9700/)・[CORE SPEC：RTX 5090 価格推移](https://corespec-pc.com/column_gpu_price_trend.html)・[GAZLOG：RTX 5090 供給と価格](https://gazlog.jp/entry/geforce-rtx-5090-supply-up-10x-in-north-america/)・[ゲーミングスタイル：GB10 国内価格](https://gaming-st.com/news/dgx-spark-64gb-4999-japan-vs-128gb/)・[Amazon：ASUS Ascent GX10 1TB](https://www.amazon.co.jp/dp/B0G1MQYHRD)

### エンジン公式・モデル要件・スコア
- [Strata Releases](https://github.com/Niko1221/Strata/releases)（[v0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28) / [v0.2.29](https://github.com/Niko1221/Strata/releases/tag/v0.2.29) / [v0.2.33](https://github.com/Niko1221/Strata/releases/tag/v0.2.33) / [v0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) / [v0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) / [v0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38) / [v0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39) / [v0.2.40](https://github.com/Niko1221/Strata/releases/tag/v0.2.40)）・[Strata #11061（1.25bpw 欠品）](https://github.com/Niko1221/Strata/issues/11061)・[Strata #10851（Glimmer 同時実行）](https://github.com/Niko1221/Strata/issues/10851)
- [Seppia v0.8.3](https://github.com/sfumato-ai/seppia/releases/tag/v0.8.3)・[Abyss v1.3.290](https://github.com/zephel01/Abyss/releases/tag/v1.3.290)（[日本語 README](https://github.com/zephel01/Abyss/blob/main/README.ja.md)・[AMD HIP docs](https://github.com/zephel01/Abyss/blob/main/docs/amd/README.md)・[DGX Spark docs](https://github.com/zephel01/Abyss/blob/main/docs/DGX-SPARK.md)）・[Project Maya](https://github.com/mw00/project-maya)・[Ollama qwen4](https://ollama.com/library/qwen4)・[llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)（[Models Leaderboard](https://artificialanalysis.ai/leaderboards/models)）

### 外部実測・コミュニティ報告（原文確認済み）
- **GPU 実測**：[RTX 3060 8GB Qwen4（GitHub）](https://github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks)・[RTX 5060 Ti 16GB Qwen4（agihunt）](https://agihunt.info/en/p/1a24cd847503307bb2c71781830)・[RTX 5060 Ti Qwen4 中央値（X @localai_lab）](https://x.com/localai_lab/status/2135059854553477142)・[RTX 5060 Ti×1/×2 Glimmer & Qwen4（X @amaty1864）](https://x.com/amaty1864/status/2135301498556846302)・[RTX 5060 Ti Windows llama.cpp（frees.jp）](https://frees.jp/2026/12/20/muse-glimmer-15-llama-cpp-windows/)・[RTX 3060 12GB Glimmer（X @DogukanUrker）](https://x.com/DogukanUrker/status/2134136071789109670)・[RX 9060 XT 16GB Qwen4（X @mapte_fireball）](https://x.com/mapte_fireball/status/2135340255670616292)・[RX 9070 XT prefill 比較（X @LOREbeginning）](https://x.com/LOREbeginning/status/2135339360749019295)
- **Apple Silicon / Strix Halo / GB10 実測・運用**：[Mac mini M5 Pro MLX Qwen4（HF）](https://huggingface.co/datasets/pratikgx/qwen4-35b-a3b-m5-pro-mac-mini-bench/blob/main/README.md)・[Mac Studio M5 Max 運用記録（Zenn）](https://zenn.dev/mamezou/articles/mac-studio-splash-ollama-migration)・[M5 Ultra Mistral 5 Nano（X @niklaslenz_ai](https://x.com/niklaslenz_ai/status/2134232947687387241) / [X @CerebralCoding_）](https://x.com/CerebralCoding_/status/2133853141112115254)・[Magnitude M5 Pro 発表（Glimmer](https://x.com/tomgreenwald/status/2134120873103897029) / [Mistral）](https://x.com/tomgreenwald/status/2134025605905797368)・[M6 32GB Qwen4（X @petercat721）](https://x.com/petercat721/status/2135301788886597704)・[Strix Halo 96GB Strata（PR #8537）](https://github.com/Niko1221/Strata/pull/8537)・[Strix Halo 64GB llama.cpp（X @saeedamiris）](https://x.com/saeedamiris/status/2135415434149015952)・[DGX Spark 40 台導入（X @kis）](https://x.com/kis/status/2135548349055140332)・[GB10 電源断回避（Gist）](https://gist.github.com/tom-doerr/69bb88f14b832cfffe8cf7713023c252)
- **不具合・注意点**：[R9700 Windows ドライバ待機問題（llama.cpp #23443）](https://github.com/ggml-org/llama.cpp/discussions/23443)・[R9700 Qwen4 停止（unsloth #21520）](https://github.com/unslothai/unsloth/issues/21520)・[中古 3090 購入ガイド（AI ハードウェア図鑑）](https://ai-hardware-zukan.com/used-rtx-3090-24gb-local-ai-buying-guide/)・[メモリ高騰で詰まった投稿（X @murasametech）](https://x.com/murasametech/status/2135571141079282091)
