# ローカル LLM 初心者向け 価格帯別推奨構成ガイド【新品のみ版】（2026年12月）

[← 総合ガイド（README）](../README.md) | [中古パーツ込み版](./with-used.md) | [検証環境の客観実測](./reference-benchmarks.md)

> [!NOTE] このガイドの位置づけ（新品パーツ・新品完成品のみ／2026-12-23 時点・税込）
> - **中古パーツを一切使わず**、メーカー保証・ショップ保証のある新品だけで組む・買うための 6 価格帯別ガイドです。
> - **結論**：新品縛りでは、**既存 PC への RTX 5060 Ti 16GB 増設（14〜16 万円）**、**30〜40 万円の 5060 Ti 16GB 自作／BTO**、**70〜100 万円の Mac Studio M5 Max（64〜128GB）** が 3 大スイートスポットになります。一方、**ゼロから 20 万円以下の新品一式**と **100〜150 万円帯** は 2026 年 12 月の相場では選びにくい帯域です。

## 新品のみ 6 価格帯 早見表

価格はすべて 2026 年 12 月中〜下旬の日本国内実売（税込・概算）。メモリ・GPU 価格は 1〜2 週間で数万円動くため、購入当日に再確認してください。

| 価格帯 | 新品のおすすめ本命 | 概算（税込） | 新品の対抗案 | 快適に動くモデル帯 |
|---|---|---:|---|---|
| **10〜20 万円** | **既存 PC に RTX 5060 Ti 16GB 増設**<br>（※ゼロから新品一式は 20 万円以下だと厳しい） | 約 14.4〜15.6 万円 | RX 9060 XT 16GB（9.0 万円・ROCm 向け）<br>Mac mini M6 16GB（15.0〜18.6 万円・窮屈） | Qwen4-35B-A3B（主力）<br>Muse Glimmer 1.5 30B（2〜3bit） |
| **30〜40 万円** | **完成品**：RTX 5060 Ti 16GB＋32GB BTO<br>**自作**：RTX 5060 Ti 16GB＋DDR4 **64GB** | 38.4 万円〜<br>約 34.1 万円（OS 別） | Mac mini M6 32GB・1TB（31.2 万円）<br>Mac mini M5 Pro 48GB（約 40.8 万円・計算値） | Qwen4 35B（約 87〜101 tok/s）<br>Glimmer 1.5（約 58〜64 tok/s）<br>Mistral 5 Nano 95B（64GB 自作なら余裕） |
| **50〜60 万円** | **自作（CUDA 32GB）**：RTX 5060 Ti 16GB×2＋DDR5 64GB<br>**完成品**：Mac mini M5 Pro 64GB・1TB | 約 59.8 万円<br>57.0 万円 | Ryzen AI Max+ 395・128GB（EVO-X2 約 58.8 万円）<br>5060 Ti 16GB×1＋DDR4 128GB 自作（約 45.4 万円） | 95B 級に余裕<br>128GB 機は DeepSeek 1214 1.5bpw を視野 |
| **70〜80 万円** | **Mac Studio M5 Max 64GB・1TB** | 約 65.4 万円（計算値） | Radeon AI PRO R9700 32GB 1 枚自作（約 72〜80 万円・CUDA 非対応） | Qwen4・Glimmer・Mistral 5 Nano 95B を静音・完成品で日常運用 |
| **90〜100 万円** | **Mac Studio M5 Max 128GB・1TB** | 約 94.2 万円（計算値） | Mac Studio M5 Ultra 64 コア 96GB（95.0 万円・帯域 2 倍） | 95B〜125B 級の長文脈運用<br>DeepSeek 1214 1.5bpw 圏内（余裕は小） |
| **100〜150 万円** | **専用機は置かず 90〜100 万円の M5 Max 128GB で止める**<br>（必ず 1 台選ぶなら M5 Ultra 80 コア 96GB） | （約 94.2 万円）<br>118.4 万円 | R9700 32GB×2＋DDR5 64GB 自作（約 108〜123 万円）<br>RTX 5090 32GB＋RAM 32GB 自作（約 149 万円・枠限界） | 5090 1 枚は 95B 級まで最速<br>（※5090 BTO 64GB は約 203 万円〜、M5 Ultra 256GB は約 167 万円で枠外） |

## 数値とエンジンの見方（要点）

- **prefill（読む速さ）** と **decode（書く速さ）** の単位は `tok/s`。実用の目安は、通常チャットで `decode 20+ / prefill 300+`、長文やコーディングエージェントで `decode 40+ / prefill 1,000+`、ほぼ待ちを感じない域で `100+ / 3,000+`。
- 速度区分は **公式**（開発元のリリース・文書）・**外部実測**（X / 記事 / GitHub 原文確認済み）・**参考**（未公開ファイル前提のためそのまま再現不可）に分ける。新品のみの構成そのものは筆者側で未実測。
- 最初のエンジンは GUI 付きで Windows / Mac / Linux 全対応の **[Strata 0.2.40](https://github.com/Niko1221/Strata/releases/tag/v0.2.40)** が最も始めやすい。Linux / Windows で PC 容量別の専用 GGUF（`12G32G` / `16G64G` / `32G96G` / `DGX Spark`）を 1 コマンド導入したい場合は **[Abyss 1.3.290](https://github.com/zephel01/Abyss/releases/tag/v1.3.290)**（[日本語 README](https://github.com/zephel01/Abyss/blob/main/README.ja.md)・macOS 非対応）も有力。次点で [Ollama 0.40.25](https://github.com/ollama/ollama/releases)（`qwen4` 既定は 37 GB のため量子化指定が必要）・[llama.cpp](https://github.com/ggml-org/llama.cpp)・NVIDIA 高速化向けの [Seppia 0.8.3](https://github.com/sfumato-ai/seppia/releases/tag/v0.8.3)。
- **クラウドモデルとの賢さ目安（[AA Intelligence Index v5.1](https://artificialanalysis.ai/leaderboards/models)）**：10〜40 万円帯の Qwen4（23.9 点）≒ Claude Haiku 5.5 Medium〜High（22.1〜26.3）/ GPT-6 Luna Max（24.4）、30〜80 万円帯の Glimmer 1.5（31.0）〜Mistral 5 Nano（33.3）≒ Claude Haiku 5.5 Xhigh〜Max（31.2〜34.1）/ GPT-6.1 Terra Medium（33.7）、90〜150 万円帯の DeepSeek 1214（37.7）≒ GPT-6.1 Terra High（37.9）/ GPT-6.3 Astra Low（38.6）。詳細比較表は [README](../README.md) を参照。

---

## 10〜20 万円（新品のみ）：既存 PC への GPU 増設が現実解

### おすすめ構成：手持ちのデスクトップ PC に RTX 5060 Ti 16GB を増設

| 部品 | 概算価格（税込） |
|---|---:|
| 新品 RTX 5060 Ti **16GB**（PNY 最安、[価格.com](https://kakaku.com/pc/videocard/ranking_0550/)） | 143,800 円 |
| 新品 電源 750W（既存電源が 600W 未満の場合のみ） | 12,546 円 |
| **合計** | **143,800〜156,346 円** |

- **前提条件**：本体 RAM 32GB 以上、ケース収容可、[NVIDIA](https://www.nvidia.com/ja-jp/geforce/graphics-cards/50-series/rtx-5060-family/) 推奨電源 600W 以上（TDP 180W、8pin×1）。
- **必ず 16GB 版を選ぶ**：同名の 8GB 版（89,800 円）は密モデルや長文脈に不向き。

### ゼロから新品一式を 20 万円以下で買いたい場合

- **2026 年 12 月の相場では、新品パーツのみで VRAM 12〜16GB＋RAM 32GB の PC 一式を 20 万円以下に収めるのは難しい**（DDR4 32GB だけでも 33,480 円に高騰しているため）。
- 20 万円以下に収まる新品完成品は **Mac mini M6 16GB**（256GB 149,800 円／512GB 185,800 円、[Apple 公式](https://www.apple.com/jp/shop/buy-mac/mac-mini)）のみだが、統合メモリ 16GB では Qwen4-35B-A3B（Compact 11.49GB）が起動下限ギリギリで実用的ではない。
- 新品でゼロから一式を組むなら、**約 27.9 万円（5060 Ti 16GB＋DDR4 32GB 自作）** または次の **30〜40 万円帯**（Mac mini M6 32GB 31.2 万円／BTO 38.4 万円〜）まで予算を上げる方が失敗しない。
- **AMD 対抗（既存 PC 増設）**：新品 **RX 9060 XT 16GB（90,442 円）** は新品 16GB で最安。Linux＋ROCm（ExLlamaV3）で Qwen4 64.2 tok/s の[外部実測](https://x.com/mapte_fireball/status/2135340255670616292)はあるが、初心者の情報量が少ないため AMD を理解して選ぶ人向け。

### 動くモデルと速度の目安（RTX 5060 Ti 16GB）

| モデル | decode | prefill | 区分・条件と出典 |
|---|---:|---:|---|
| Qwen4-35B-A3B | 約 101<br>（中央値 87.2） | 未確認 | **外部実測**。配布版・短入力で約 101（[agihunt 要約](https://agihunt.info/en/p/1a24cd847503307bb2c71781830)、※139 は自作再量子化版）。別報告で Strata 中央値 87.2（[X @localai_lab](https://x.com/localai_lab/status/2135059854553477142)） |
| Muse Glimmer 1.5 30B | 58〜64（公式）<br>49〜78（外部） | 未確認 / 約 1,100 | **公式**：[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)（IQ3_S 58 / IQ2_XS 64）。<br>**外部実測**：[llama.cpp IQ3_XXS・DFlash2・128K](https://x.com/amaty1864/status/2135301498556846302) で 49〜78 / 約 1,100（Windows 通常 llama.cpp は [Q4 約 18 / Q3 約 29](https://frees.jp/2026/12/20/muse-glimmer-15-llama-cpp-windows/)） |
| Mistral 5 Nano 95B | 85.3 | 2,200〜2,804 | **公式**。[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) Compact・128K（VRAM＋RAM 40GiB 目安、RAM 32〜64GB 推奨） |

---

## 30〜40 万円（新品のみ）：完成品 BTO・RAM 64GB 自作・Mac mini の 3 択

新品縛りでゼロから 1 台そろえる最初の本格的な実用帯。組み立て可否と静音性で 3 路線から選ぶ。

### おすすめ構成

| 路線 | 構成の概要 | 概算（税込） | 強み・向く人 | 注意点 |
|---|---|---:|---|---|
| **A. 新品完成品 BTO（最も手軽）** | RTX 5060 Ti 16GB＋RAM 32GB＋SSD 1TB 完成品（[PC セブン](https://pc-seven.co.jp/search/rtx5060ti16g+_32gb/)） | **383,680 円〜** | 組み立て不要・保証付き・届いてすぐ CUDA が使える | 最安構成の OS 有無は要確認。RAM 32GB のため 95B 級は余裕が小さめ |
| **B. 新品自作（RAM 64GB 狙い）** | RTX 5060 Ti 16GB（143,800）＋Ryzen 7 5700X（31,980）＋B550（16,973）＋**DDR4 64GB（95,980）**＋SSD 1TB（19,980）＋750W 電源（12,546）＋ケース等（仮 20,000） | **約 34.1 万円**（OS 別） | 35 万円未満で新品 **RAM 64GB** を確保でき、Mistral 5 Nano 95B にも余裕（DDR4 32GB なら約 27.9 万円） | 組み立てと OS 準備が必要。AM4 世代のため将来の CPU 拡張性は限定的 |
| **C. 静音・省スペース Mac** | Mac mini M6 32GB・1TB／Mac mini M5 Pro 48GB（計算値） | 311,800 円／約 407,800 円 | 極めて静か・省電力・設定が楽 | 同額の 5060 Ti 機より生成が遅い。購入後にメモリ増設不可 |

### 動くモデルと速度の目安（30〜40 万円・新品のみ）

- **RTX 5060 Ti 16GB（案 A / B）**：上の「10〜20 万円」の表と同じ（Qwen4 約 87〜101 tok/s、Glimmer 58〜64 tok/s、Mistral 5 Nano 公式 85.3 tok/s）。案 B の RAM 64GB なら Mistral 5 Nano（VRAM＋RAM 40GiB 目安）を安定して載せやすく、さらに [Abyss 1.3.290](https://github.com/zephel01/Abyss/releases/tag/v1.3.290) の `16G64G` パックで [Qwen3.8-Flash-Next（86.9 GB）](https://huggingface.co/zephel01/Qwen3.8-Flash-Next-IQ3_M-16G64G-GGUF)・[Ornith-1.5-122B（51.7 GB）](https://huggingface.co/zephel01/Ornith-1.5-122B-IQ3_XXS-16G64G-GGUF)・[DeepSeek V4 Flash 0731（61.7 GB）](https://huggingface.co/zephel01/DeepSeek-V4-Flash-0731-IQ1_S-16G64G-GGUF) や、Glimmer 1.5 軽量版（[Ora 3.1bpw 10.7 GB](https://github.com/zephel01/Abyss/releases/tag/v1.3.290) / [GSQ-RCO 10〜13.4 GB](https://github.com/zephel01/Abyss/releases/tag/v1.3.288)）も 1 コマンド導入できる。
- **Mac mini（案 C）**：

| モデル | 機種 | decode | prefill | 区分・条件と出典 |
|---|---|---:|---:|---|
| Qwen4-35B-A3B | M6 32GB | 105.4 | 未確認 | **公式**。独自エンジン・独自量子化・下書きあり（[紹介](https://x.com/petercat721/status/2135301788886597704)） |
| Qwen4-35B-A3B | M5 Pro 64GB（参考） | 61.8〜69.8 | 1,603〜2,071 | **外部実測**。[MLX 4bit・開発版](https://huggingface.co/datasets/pratikgx/qwen4-35b-a3b-m5-pro-mac-mini-bench/blob/main/README.md)（512〜32K） |
| Glimmer 4bit / Mistral 2bit | M5 Pro 48GB | 各 54 | 未確認 | **公式**。Magnitude 発表・4K コード（[Glimmer](https://x.com/tomgreenwald/status/2134120873103897029) / [Mistral](https://x.com/tomgreenwald/status/2134025605905797368)） |

---

## 50〜60 万円（新品のみ）：VRAM 32GB・RAM 64〜128GB へ広げる帯

### おすすめ構成（用途別 3 路線＋番外）

| 案 | 構成の内訳 | 概算（税込） | 向く人・強み | 弱い所 |
|---|---|---:|---|---|
| **A. 新品 CUDA 32GB 自作** | RTX 5060 Ti 16GB×2（287,600）＋Ryzen 7 9700X（41,531）＋X870 Taichi Creator（59,800）＋DDR5 64GB（139,980）＋SSD 2TB（36,473）＋1000W 電源（12,213）＋ケース等（仮 20,000） | **約 59.8 万円**（OS 別） | 新品・保証付きで合計 VRAM 32GB＋DDR5 64GB。Glimmer 4bit や 95B 級を CUDA で余裕運用 | 1 枚あたりの帯域は上位 GPU より細い。2 枚構成の設定と PCIe 帯域確認が必要 |
| **B. 静音・完成品 Mac** | Mac mini M5 Pro 64GB・1TB | **569,800 円** | 組み立て不要・静か・64GB 統合メモリ | 同価格帯の GPU 機より遅い。メモリ増設不可 |
| **C. 小型・128GB 統合メモリ** | Ryzen AI Max+ 395（Strix Halo）・128GB・2TB（例：GMKtec EVO-X2、[価格.com 検索](https://search.kakaku.com/%E3%83%91%E3%82%BD%E3%82%B3%E3%83%B3%20EVO-X2%E3%80%80128/)） | **約 58.8 万円** | 小型・省電力で 128GB 統合メモリ（DeepSeek 1214 1.5bpw を視野） | 密モデル（Glimmer 等）の生成が遅い。メモリ増設不可 |
| **番外：新品 1 枚＋DDR4 128GB 自作** | RTX 5060 Ti 16GB×1＋Ryzen 7 5700X＋B550＋DDR4 128GB（191,960）＋SSD 2TB＋750W＋ケース等 | 約 45.4 万円（OS 別） | 50 万円未満で新品 128GB RAM を確保 | DDR4 4 枚挿しはクロック低下リスク。この構成での DeepSeek 実測なし |

### 動くモデルと速度の目安（50〜60 万円・新品のみ）

| モデル | 構成 | decode | prefill | 区分・条件と出典 |
|---|---|---:|---:|---|
| Qwen4-35B-A3B | RTX 5060 Ti 16GB×2 | 156〜168 | 2,313〜6,384 | **外部実測**。[Strata 0.2.37・DFlash2](https://x.com/amaty1864/status/2135301498556846302)（RAM 64GB・1K〜16K）。2 枚での Glimmer/Mistral は未確認 |
| Qwen4-35B-A3B | Strix Halo（96GB 割当） | 75.8 | 1,025〜1,065 | **外部実測**。[Strata 0.1.73・Q4_K_XL・MTP](https://github.com/Niko1221/Strata/pull/8537)（PR 未反映で終了）。llama.cpp 64GB は約 43 |
| Muse Glimmer 1.5 30B | Strix Halo 128GB / 64GB | 35〜55（公式）<br>14〜21（外部） | 未確認 | **公式**：[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)（128GB）。**外部実測**：[llama.cpp（64GB）](https://x.com/saeedamiris/status/2135415434149015952) |
| Mistral 5 Nano 95B | Strix Halo | 55.8 | 約 700〜740 | **公式**。[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)・Compact・128K・Windows |

※ DeepSeek-V4.1-Flash-1214 は 64GB 向けの `1.25bpw` が未公開（404、[Strata #11061](https://github.com/Niko1221/Strata/issues/11061)）。現行最小 `1.50bpw` は **RAM 96〜128GB・NVMe SSD 約 224GB（約 208GiB）** が必要。

---

## 70〜80 万円（新品のみ）：Mac Studio M5 Max が本命

### おすすめ構成

- **本命（完成品・静音）：Mac Studio M5 Max（40 コア GPU）・64GB・SSD 1TB（約 65.4 万円・計算値）**
  - 本体 64GB・512GB：[599,800 円](https://gori.me/macstudio/169326) ＋ SSD 1TB 追加 54,000 円（計算値。[Apple 公式ストア](https://www.apple.com/jp/shop/buy-mac/mac-studio) で実額確認）。
  - 組み立て不要で 95B 級（Mistral 5 Nano）まで日常運用できる。余った予算は外付け SSD や将来投資へ。
- **対抗（新品自作・VRAM 32GB・高速）：Radeon AI PRO R9700 32GB 1 枚自作（約 72〜80 万円）**
  - R9700 32GB（[アプライド 359,700 円](https://www.applied.ne.jp/radeon-ai-pro-r9700/)〜[価格.com 430,875 円](https://kakaku.com/pc/videocard/ranking_0550/)）＋Ryzen 7 9700X＋X870＋DDR5 64GB＋SSD 2TB＋1200W 電源＋ケース。
  - 将来 2 枚へ増設できる土台になる一方、**CUDA 非対応**（画像・動画生成や追加学習ツールで制約）、Windows ドライバの待機時フリーズ報告（[llama.cpp #23443](https://github.com/ggml-org/llama.cpp/discussions/23443)）や Qwen4 停止不具合（[unsloth #21520](https://github.com/unslothai/unsloth/issues/21520)）に注意。
- ※ 新品 RTX 5070 Ti 16GB×2＋DDR5 64GB は GPU だけで 467,600 円、合計約 83 万円で枠を超える。

### 動くモデルと速度の目安（70〜80 万円・新品のみ）

値は `prefill / decode`（tok/s）。Mac の公式値は M5 Max 128GB 機のもので、64GB 版の実測は未確認。

| モデル | Mac Studio M5 Max（公式・外部） | Radeon AI PRO R9700 32GB 1 枚（公式） |
|---|---|---|
| Qwen4-35B-A3B | 公式（定型出力）：decode 約 246<br>外部（128GB・Splash 4bit）：[最大 392](https://zenn.dev/mamezou/articles/mac-studio-splash-ollama-migration) | 公式（[0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) 会話）：decode 約 202<br>（[0.2.33](https://github.com/Niko1221/Strata/releases/tag/v0.2.33) Ultra 約 145 / Balanced 約 156） |
| Muse Glimmer 1.5 30B | 公式（[0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)）：未掲載 / 43〜53（2bit）・30（3〜4bit） | 公式（[0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)）：未掲載 / 133（2bit）・104（3bit） |
| Mistral 5 Nano 95B | 公式（[0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)）：2,117〜1,699 / 96.2 | 公式（[0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)）：1,005〜1,134 / 118.5 |
| DeepSeek 1214（参考：1.25bpw 未公開） | 参考（128GB、[0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)）：757 / 31〜47 | 参考（[0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)）：310 / 40〜45 |

---

## 90〜100 万円（新品のみ）：Mac Studio M5 Max 128GB が完成形

### おすすめ構成

- **本命（容量重視）：Mac Studio M5 Max（40 コア GPU）・128GB・SSD 1TB（約 94.2 万円・計算値）**
  - 599,800 円＋メモリ＋64GB（[4,500 円/GB](https://gori.me/macstudio/169326)＝288,000 円）＋SSD 1TB（54,000 円）の計算値。国内の[運用記録](https://zenn.dev/mamezou/articles/mac-studio-splash-ollama-migration)にある「94 万円の Mac Studio M5 Max」とも整合。注文画面で実額確認。
- **対抗 A（速度重視）：Mac Studio M5 Ultra（64 コア GPU）・96GB・1TB（[949,800 円](https://www.apple.com/jp/shop/buy-mac/mac-studio)）**
  - メモリ帯域が M5 Max の約 2 倍で生成が速い。ただし容量が 32GB 少ないため、初心者には入るモデルが多い M5 Max 128GB を推す。
- **対抗 B（用途限定）：DGX Spark（Founders Edition / GB10 系、掲載 [98〜120 万円](https://gaming-st.com/news/dgx-spark-64gb-4999-japan-vs-128gb/)）**
  - 128GB＋CUDA だが 10 月調査で掲載全店在庫なし、かつ**生成が遅い**（Mistral 公式 46.4 / Glimmer 30 tok/s）。高負荷電源断の記録（[Gist](https://gist.github.com/tom-doerr/69bb88f14b832cfffe8cf7713023c252)）や、小型モデルは Mac mini の方が速いという企業導入報告（[X @kis](https://x.com/kis/status/2135548349055140332)）もあり、CUDA 開発検証向け。

### 動くモデルと速度の目安（90〜100 万円・新品のみ）

値は `prefill / decode`（tok/s）。

| モデル | Mac M5 Max 128GB | Mac M5 Ultra 96GB | DGX Spark（公式） |
|---|---|---|---|
| Qwen4-35B-A3B | 外部（Splash 4bit）：decode 最大 392 | 未確認 | 未確認 |
| Muse Glimmer 1.5 30B | 公式（[0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)）：未掲載 / 43〜53（2bit）・30（4bit） | 未確認 | 公式（[0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)）：未掲載 / 30（2bit）・43（4bit） |
| Mistral 5 Nano 95B | 公式（[0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)）：2,117〜1,699 / 96.2 | 外部：decode [99（16K で 88）](https://x.com/niklaslenz_ai/status/2134232947687387241) / [112〜138](https://x.com/CerebralCoding_/status/2133853141112115254) | 公式（[0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36)）：948〜999 / 46.4 |
| DeepSeek 1214（参考：1.25bpw 未公開） | 参考（[0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)）：757 / 31〜47（※1.5bpw は余裕小・未確認） | 未確認 | 参考（[0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)）：405 / 35〜60 |

---

## 100〜150 万円（新品のみ）：初心者は 90〜100 万円で止めるのが合理的

> [!IMPORTANT] 新品縛りの 100〜150 万円帯は「谷間」
> - **RTX 5090 32GB** はカード単体で約 128〜130 万円（[GAZLOG](https://gazlog.jp/entry/geforce-rtx-5090-supply-up-10x-in-north-america/)）、RAM 64GB 完成品 BTO は [約 203 万円〜](https://corespec-pc.com/column_gpu_price_trend.html) で枠外。
> - **Mac Studio M5 Ultra 256GB** は 96GB からの増設だけで [720,000 円](https://gori.me/macstudio/169326) かかり、合計約 167 万円で枠外。
> - **ASUS Ascent GX10 1TB（GB10）** は [Amazon で 150.6 万円](https://www.amazon.co.jp/dp/B0G1MQYHRD) で枠外。
> - **RTX PRO 4500 32GB** はカード単体約 110 万円（同じ 32GB の R9700 の約 3 倍）。
>
> したがって新品だけで選ぶ初心者は、**90〜100 万円の Mac Studio M5 Max 128GB で止めて予算を残す**判断が最も合理的（メモリ高騰は 2027 年に鈍化・後半横ばいの可能性という[予測](https://eetimes.itmedia.co.jp/ee/articles/2612/17/news021.html)もある）。

### あえて新品だけで 100〜150 万円を使う場合の 3 択

| 案 | 構成の概要 | 概算（税込） | 強み | 弱い所 |
|---|---|---:|---|---|
| **A. 完成品・最速 Mac** | **Mac Studio M5 Ultra（80 コア GPU）・96GB・1TB** | [1,183,800 円](https://www.apple.com/jp/shop/buy-mac/mac-studio) | 組み立て不要・極太帯域で 95B 級が高速 | 容量は 96GB（M5 Max 128GB より 32GB 少ない） |
| **B. 新品 VRAM 64GB 自作** | **Radeon AI PRO R9700 32GB×2＋DDR5 64GB** | 約 108〜123 万円 | 新品・保証付きで VRAM 64GB | 2 枚構成の実測が少ない。CUDA 非対応 |
| **C. 1 枚最速自作** | **RTX 5090 32GB＋RAM 32GB 自作** | 約 149 万円 | 1 枚では圧倒的最速（Mistral 公式 368 / Qwen4 約 501 / Glimmer 183〜210） | 数万円の値動きで 150 万円超え。RAM 32GB のため 100B 超のオフロードに余裕がない |

### 動くモデルと速度の目安（RTX 5090 32GB 1 枚・公式）

| モデル | decode（公式） | prefill（公式） | 条件と出典 |
|---|---:|---:|---|
| Qwen4-35B-A3B | 約 501（Strata 434〜528）<br>848（Seppia NVFP4） | 35,387（Seppia） | [Strata 文書](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md) / [Seppia README](https://github.com/sfumato-ai/seppia) |
| Muse Glimmer 1.5 30B | 183（2bit）/ 210（4bit） | 未掲載 | [Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38) |
| Mistral 5 Nano 95B | 367.8 | 4,849〜10,304 | [Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) Compact・128K（ただし RAM 32GB 機では余裕小） |
| DeepSeek 1214（参考：1.25bpw 未公開） | 57〜91 | 1,188〜2,308 | [Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)（RAM 32GB では 1.5bpw の実用不可） |

## 新品のみ構成で特に注意すべき点

1. **メモリ高騰（2026 年 12 月）**：DDR5 64GB 約 14.0 万円・128GB 約 51.8 万円、DDR4 64GB 約 9.6 万円（[価格.com](https://kakaku.com/pc/pc-memory/ranking_0520/)・[AKIBA PC Hotline](https://akiba-pc.watch.impress.co.jp/docs/price/monthly_repo/2163416.html)）。Mac や小型機は後からメモリを増設できないため、最初に必要量を見切る。
2. **RTX 5060 Ti の 8GB 版に注意**：必ず **16GB** 表記を確認する。
3. **Ollama の `qwen4` 既定は 37GB**：16〜24GB の GPU には全載りしない。量子化タグを指定するか Strata / llama.cpp を使う。
4. **R9700 は CUDA 非対応**：画像・動画生成や学習もやるなら NVIDIA か Mac との使い分けを検討する。

## 未確認事項（新品のみ版・2026-12-23）

- Mac mini M5 Pro 48GB（407,800 円）、Mac Studio M5 Max 64GB・1TB（653,800 円）、M5 Max 128GB・1TB（941,800 円）の注文画面での確定額（本文は計算値）
- M5 Max 64GB での速度、R9700×2 の速度、RTX 5060 Ti×2 の Glimmer/Mistral 速度、公開版 DeepSeek 1.50bpw の速度、GB10 機の 12 月下旬在庫

## 主な出典（新品のみ版）

- **価格・製品**：[価格.com GPU](https://kakaku.com/pc/videocard/ranking_0550/)・[メモリ](https://kakaku.com/pc/pc-memory/ranking_0520/)・[CPU](https://kakaku.com/pc/cpu/ranking_0510/)・[マザーボード](https://kakaku.com/pc/motherboard/ranking_0540/)・[SSD](https://kakaku.com/pc/ssd/ranking_0537/)・[電源](https://kakaku.com/pc/power-supply/ranking_0590/)・[AKIBA PC Hotline メモリ相場](https://akiba-pc.watch.impress.co.jp/docs/price/monthly_repo/2163416.html)・[PC セブン（5060 Ti 16GB BTO）](https://pc-seven.co.jp/search/rtx5060ti16g+_32gb/)・[Apple 公式 Mac mini](https://www.apple.com/jp/shop/buy-mac/mac-mini) / [Mac Studio](https://www.apple.com/jp/shop/buy-mac/mac-studio)・[ゴリミー構成別価格](https://gori.me/macstudio/169326)・[アプライド R9700](https://www.applied.ne.jp/radeon-ai-pro-r9700/)・[CORE SPEC 5090](https://corespec-pc.com/column_gpu_price_trend.html)・[GAZLOG 5090](https://gazlog.jp/entry/geforce-rtx-5090-supply-up-10x-in-north-america/)・[GB10 国内掲載](https://gaming-st.com/news/dgx-spark-64gb-4999-japan-vs-128gb/)・[Amazon GX10](https://www.amazon.co.jp/dp/B0G1MQYHRD)・[EE Times 2027 年メモリ見通し](https://eetimes.itmedia.co.jp/ee/articles/2612/17/news021.html)
- **公式・外部速度**：[Strata Releases（0.2.33〜0.2.40）](https://github.com/Niko1221/Strata/releases)・[Seppia](https://github.com/sfumato-ai/seppia)・[Ollama qwen4](https://ollama.com/library/qwen4)・各表のリンク先（全一覧は [README の出典一覧](../README.md#%E4%B8%BB%E3%81%AA%E5%87%BA%E5%85%B82026-12-23-%E5%8E%9F%E6%96%87%E7%A2%BA%E8%AA%8D%E6%B8%88%E3%81%BF) も参照）
