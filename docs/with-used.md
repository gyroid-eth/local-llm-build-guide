# ローカル LLM 初心者向け 価格帯別推奨構成ガイド【中古パーツ込み版】（2026年12月）

[← 総合ガイド（README）](../README.md) | [新品のみ版](./new-only.md) | [検証環境の客観実測](./reference-benchmarks.md)

> [!NOTE] このガイドの位置づけ（中古パーツ込み・コスパ／大容量特化／2026-12-23 時点・税込）
> - **中古 GPU（RTX 3060 / RTX 3090）・中古 PC・中古サーバー部品（EPYC）** を積極活用し、同じ予算で最大の VRAM・RAM 容量と生成速度を引き出す 6 価格帯別ガイドです。
> - **結論**：中古を許容できるなら、**12.5 万円（中古 3060 機＋32GB）→ 36 万円（中古 3090 自作）→ 54 万円（＋DDR4 128GB）→ 73〜90 万円（中古 3090×2）→ 108〜116 万円（中古 3090×2＋EPYC＋DDR4 ECC 256GB サーバー）** と、6 価格帯すべてに強い CUDA 構成がきれいに階段状に並びます。

## 中古パーツ込み 6 価格帯 早見表

価格はすべて 2026 年 12 月中〜下旬の日本国内実売・中古相場（税込・概算）。中古相場とメモリ価格は変動が大きいため、購入当日に在庫と成約価格を再確認してください。

| 価格帯 | 中古込みのおすすめ本命 | 概算（税込） | GPU / メモリ構成 | 主に快適に動くモデル帯 |
|---|---|---:|---|---|
| **10〜20 万円** | **PC なし**：中古 RTX 3060 12GB 機＋DDR4 32GB<br>**既存 PC あり**：中古 3060 単体 or 新品 5060 Ti 16GB | 約 12.5 万円<br>4.5〜5.8 万 / 14.4〜15.6 万円 | VRAM 12GB（or 16GB）<br>RAM 32GB | Qwen4-35B-A3B（主力）<br>Muse Glimmer 1.5 30B（2〜3bit） |
| **30〜40 万円** | **中古 RTX 3090 24GB 自作（AM4）** | 約 36.2 万円（OS 別） | VRAM 24GB<br>DDR4 32GB | **Qwen4 検証実測 244〜280 tok/s**<br>**Glimmer 4bit 検証実測 71〜85 tok/s** |
| **50〜60 万円** | **中古 RTX 3090 24GB＋DDR4 128GB 自作** | 約 53.7 万円（OS 別） | VRAM 24GB<br>**DDR4 128GB** | 上記＋Mistral 5 Nano 95B に大余裕<br>DeepSeek 1214 1.5bpw を視野 |
| **70〜80 万円** | **中古 RTX 3090 24GB×2＋DDR5 32GB 自作** | 約 73〜79 万円（OS 別） | **VRAM 48GB**<br>DDR5 32GB | 2 モデル同時常駐（例：Mistral＋Glimmer）<br>Mistral 5 Nano 1M 文脈（検証実測 81〜114） |
| **90〜100 万円** | **中古 RTX 3090 24GB×2＋DDR4 128GB（AM4 自作）** | 約 81〜90 万円（OS 別・板は概算） | **VRAM 48GB**<br>**DDR4 128GB** | **Qwen3.8 125B（検証実測 89〜95 tok/s）**<br>DeepSeek 1214 1.5bpw を CUDA で運用 |
| **100〜150 万円** | **中古 RTX 3090×2＋中古 EPYC 7002 系＋DDR4 ECC 256GB サーバー** | 約 108〜116 万円（CPU・板は概算） | **VRAM 48GB（最大 4 枚拡張可）**<br>**DDR4 ECC 256GB** | **DeepSeek 1214 Q2・1M（検証実測 42〜44）**<br>**GLM-5.3 744B（検証実測 44〜47）** |

## 数値の見方と中古構成の前提

- **検証環境実測** は、筆者側の検証機（RTX 3090 24GB×1〜2・各 250W 制限・48 コア EPYC・DDR4-2400 ECC 8ch 256GB・Linux）での測定値。詳細は [`docs/reference-benchmarks.md`](./reference-benchmarks.md)。一般のデスクトップ PC（2ch メモリ・32〜128GB）では、特に RAM オフロードが絡む 95B 超モデルで検証環境実測より遅くなりうる。
- **公式** はエンジン作者のリリース値、**外部実測** は原文確認済みの外部報告、**参考** は未公開の 1.25bpw ファイル前提のため今すぐ再現できない値。
- 中古 GPU は **保証が短い（1 週間〜1 か月程度）・使用履歴が不明・消費電力と発熱が大きい（3090 は 1 枚 350W・長さ 300〜330mm）** というリスクを必ず織り込む。
- **クラウドモデルとの賢さ目安（[AA Intelligence Index v5.1](https://artificialanalysis.ai/leaderboards/models)）**：10〜20 万円の Qwen4（23.9）≒ Claude Haiku 5.5 Medium〜High（22.1〜26.3）/ GPT-6 Luna Max（24.4）、30〜80 万円の Glimmer 1.5（31.0）〜Mistral 5 Nano（33.3）≒ Claude Haiku 5.5 Xhigh〜Max（31.2〜34.1）/ GPT-6.1 Terra Medium（33.7）、90〜150 万円の DeepSeek 1214（37.7）≒ GPT-6.1 Terra High（37.9）/ GPT-6.3 Astra Low（38.6）。詳細比較表は [README](../README.md) を参照。
- **Linux / Windows で大型 MoE を狙うなら [Abyss 1.3.290](https://github.com/zephel01/Abyss/releases/tag/v1.3.290)（[日本語 README](https://github.com/zephel01/Abyss/blob/main/README.ja.md)）も有力**：PC 容量別 GGUF（`12G32G` / `24G64G` / `32G96G`）の 1 コマンド導入に加え、DeepSeek 1214 の公開済み [LDLQ `132G/139G`](https://github.com/zephel01/Abyss/releases/tag/v1.3.268)・[unsloth `UD-IQ1_M`](https://github.com/zephel01/Abyss/releases/tag/v1.3.267) や Mistral 5 Nano の [imatrix `Q6_K-MXFP4`](https://github.com/zephel01/Abyss/releases/tag/v1.3.287) にも対応している。

---

## 10〜20 万円（中古込み）：最安で 35B 級を始める入門帯

### おすすめ構成

- **構成 A（PC なし・最安一式）：中古 RTX 3060 12GB 搭載 PC＋DDR4 32GB 換装（約 12.5 万円）**

| 部品 | 概算価格（税込） |
|---|---:|
| 中古ゲーミング PC（i5-11400・RAM 16GB・SSD 1TB・RTX 3060 12GB・並品、[ドスパラ中古](https://www.dospara.co.jp/SBR1514?prefn1=txGraphicFilter&prefv1=GeForce%20RTX%203060&srule=03)） | 91,800 円 |
| 新品 DDR4 32GB（16GB×2）へ換装（[価格.com](https://kakaku.com/pc/pc-memory/ranking_0520/)） | 33,480 円 |
| **合計** | **125,280 円** |

※ 中古 PC は 1 点物だが、9〜12 万円台で RTX 3060 12GB 搭載機が複数流通している。

- **構成 B（既存デスクトップ PC あり）**：
  - 最安狙い：**中古 RTX 3060 12GB 単体（45,000〜58,000 円、[プライスランク](https://price-rank.com/p/9661?condition=used)）**
  - 速度重視：**新品 RTX 5060 Ti 16GB 増設（143,800〜156,346 円）**（中古 3090 単体は 22〜25 万円のためこの枠をわずかに超える）

### 動くモデルと速度の目安（RTX 3060 12GB / 5060 Ti 16GB）

| モデル | GPU | decode | prefill | 区分・条件と出典 |
|---|---|---:|---:|---|
| Qwen4-35B-A3B | RTX 3060 12GB | 42.5〜54.1<br>（下書きあり 68〜83） | 1,741〜1,836 | **公式**。[Strata 0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) Compact・Linux・4K〜16K。下書き DFlash2/MTP 有効時は [0.2.29](https://github.com/Niko1221/Strata/releases/tag/v0.2.29)/[0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28) で 68〜83（GSQ 2bit で 133） |
| Qwen4-35B-A3B | RTX 5060 Ti 16GB | 約 101（中央値 87.2） | 未確認 | **外部実測**。配布版・短入力で約 101（[agihunt 要約](https://agihunt.info/en/p/1a24cd847503307bb2c71781830)）、Strata 中央値 87.2（[X @localai_lab](https://x.com/localai_lab/status/2135059854553477142)） |
| Muse Glimmer 1.5 30B | RTX 3060 12GB | 約 43（公式）/ 約 22（外部） | 未確認 / 約 570 | **公式**：[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38) IQ2_XS。<br>**外部実測**：[llama.cpp IQ2_XXS・328K](https://x.com/DogukanUrker/status/2134136071789109670) |
| Muse Glimmer 1.5 30B | RTX 5060 Ti 16GB | 58〜64（公式）/ 49〜78（外部） | 未確認 / 約 1,100 | **公式**：[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)（IQ3_S / IQ2_XS）。**外部実測**：[llama.cpp IQ3_XXS・DFlash2](https://x.com/amaty1864/status/2135301498556846302) |
| Mistral 5 Nano 95B | RTX 3060 12GB / 5060 Ti 16GB | 54.8 / 85.3 | 1,381〜1,623 / 2,200〜2,804 | **公式**。[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) Compact・128K（3060 12GB＋RAM 32GB は合計 40GiB 目安に対し余裕小） |

---

## 30〜40 万円（中古込み）：中古 RTX 3090 24GB 自作がコスパ最強

新品 BTO（5060 Ti 16GB：38.4 万円〜）より安い金額で、**VRAM 24GB・メモリ帯域 936 GB/s** を手に入れられる最重要スイートスポット。

### おすすめ構成：中古 RTX 3090 24GB 自作（約 36.2 万円・OS 別）

| 部品 | 概算価格（税込） |
|---|---:|
| 中古 RTX 3090 24GB（直近成約 22〜25 万円、[プライスランク](https://price-rank.com/p/9362/buy)） | 230,000 円 |
| 新品 Ryzen 7 5700X（[価格.com](https://kakaku.com/pc/cpu/ranking_0510/)） | 31,980 円 |
| 新品 B550 マザーボード（[価格.com](https://kakaku.com/pc/motherboard/ranking_0540/)） | 16,973 円 |
| 新品 DDR4 32GB（16GB×2） | 33,480 円 |
| 新品 NVMe SSD 1TB（[価格.com](https://kakaku.com/pc/ssd/ranking_0537/)） | 19,980 円 |
| 新品 電源 850W（[価格.com](https://kakaku.com/pc/power-supply/ranking_0590/)） | 9,729 円 |
| 新品 ケース・CPU クーラー（仮） | 20,000 円 |
| **合計（OS 別）** | **約 362,000 円（3090 相場で 35〜38 万円）** |

※ DDR4 64GB（95,980 円）へ上げると約 42.4 万円でわずかに 40 万円を超えるが、Mistral 5 Nano 95B を主力にするなら価値がある。

### 動くモデルと速度の目安（RTX 3090 24GB 1 枚）

| モデル | decode | prefill | 区分・条件と出典 |
|---|---:|---:|---|
| Qwen4-35B-A3B | **244〜280** | **5,437〜7,714** | **[検証環境実測](./reference-benchmarks.md)**。[Seppia](https://github.com/sfumato-ai/seppia/releases) 0.8.0・Q4_K_M 調整版・DFlash2・256K（512〜46K） |
| Muse Glimmer 1.5 30B | **71〜85**（公式 4bit）<br>**71〜76**（調整版） | **1,069〜1,176**<br>**1,032〜1,126** | **[検証環境実測](./reference-benchmarks.md)**。[llama.cpp](https://github.com/ggml-org/llama.cpp)・250W 制限・4K〜65K（短いコード 226）。[Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38) は公式 70〜95 に対し検証実測 59〜75（調整版 53〜55） |
| Mistral 5 Nano 95B | **109〜126**（検証実測）<br>146.6（公式） | **2,826〜3,374**<br>3,052〜3,185 | **[検証環境実測](./reference-benchmarks.md)**：[Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)・256K・GPU 画像処理・**RAM 256GB 機**。<br>**公式**：[Strata 0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) Compact・128K（RAM 32GB 機では余裕小） |

- **物理注意**：RTX 3090 は標準 TDP 350W・カード長 300〜330mm・3 スロット厚が多い。電源 750W〜850W 以上とケース内寸を先に確認する（[購入ガイド](https://ai-hardware-zukan.com/used-rtx-3090-24gb-local-ai-buying-guide/)）。実運用では 250W 程度へ電力制限しても速度低下は小さく静かになる。

---

## 50〜60 万円（中古込み）：3090 に DDR4 128GB を積んで大容量モデルへ

> [!NOTE] 1 枚の速度目的なら 36 万円構成で十分
> 50〜60 万円帯で増えるのは主に **RAM 容量（32GB → 128GB）** であり、Qwen4 や Glimmer のような 24GB VRAM に収まるモデルの速度は 30〜40 万円帯と変わらない。

### おすすめ構成：中古 RTX 3090 24GB＋DDR4 128GB 自作（約 53.7 万円・OS 別）

| 部品 | 概算価格（税込） |
|---|---:|
| 中古 RTX 3090 24GB | 230,000 円 |
| 新品 Ryzen 7 5700X＋B550 マザーボード（メモリ 4 スロット） | 48,953 円 |
| 新品 DDR4 128GB（32GB×2 キット×2 組） | 191,960 円 |
| 新品 NVMe SSD 2TB | 36,473 円 |
| 新品 電源 850W＋ケース・クーラー（後者仮 20,000 円） | 29,729 円 |
| **合計（OS 別）** | **約 537,000 円** |

- **狙えるモデル**：30〜40 万円帯の全モデルに加え、Mistral 5 Nano 95B（Compact / Ultra）や Qwen3.8-Flash-Next（125B）に大きな余裕ができ、**DeepSeek-V4.1-Flash-1214（1.50bpw：重み 96.7GiB、付属込み SSD 約 224GB）** がメモリ要件（RAM 96〜128GB）に入る。
- **注意**：
  - [Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39) の公式表では 3090 の DeepSeek 1.5bpw が decode 22〜25（prefill 約 580〜990 は未公開 [1.25bpw（#11061）](https://github.com/Niko1221/Strata/issues/11061) と共通欄）だが、**3090＋一般 DDR4 128GB 構成での実測は未確認**。DeepSeek 目的で買う場合は最新実測を先に確認する。
  - DDR4 4 枚挿しは定格クロックで安定しない場合があるため、マザーボードの QVL（対応表）を確認する。

---

## 70〜80 万円（中古込み）：中古 RTX 3090×2（VRAM 48GB）へ到達

### おすすめ構成：中古 RTX 3090 24GB×2＋DDR5 32GB 自作（約 73〜79 万円・OS 別）

| 部品 | 概算価格（税込） |
|---|---:|
| 中古 RTX 3090 24GB×2（1 枚 22〜25 万円、[プライスランク](https://price-rank.com/p/9362/buy)・[kappa-kobuta](https://kappa-kobuta.com/used-gpu-price-ranking/)） | 440,000〜500,000 円 |
| 新品 Ryzen 7 9700X（41,585）＋X870 マザーボード（59,800） | 約 101,400 円 |
| 新品 DDR5 32GB | 65,980 円 |
| 新品 NVMe SSD 2TB（46,349）＋電源 1200W（57,580 例）＋大型ケース等 | 約 124,000 円 |
| **合計（OS 別）** | **約 73〜79 万円** |

※ DDR5 64GB（139,980 円）にすると約 80 万円をわずかに超える。静音・手間ゼロ優先の新品比較相手は Mac Studio M5 Max 64GB（約 65.4 万円）。

### VRAM 48GB（3090×2）でできるようになること

- **2 モデルの同時常駐**：GPU 0 に Mistral 5 Nano 95B（検証実測 109〜126 tok/s）、GPU 1 に Muse Glimmer 1.5 30B（検証実測 71〜85 tok/s）など、役割別に 2 本常駐させて即切り替えられる。
- **Mistral 5 Nano 95B の 1M 超長文脈**：検証環境の 2×3090 実測（Maya 1.2.30・1M）で **decode 81〜114 / prefill 997〜2,035 tok/s**。
- **物理注意**：3090×2 は定格で GPU だけで **700W**。2 枚を物理的に収容できるスロット間隔のマザーボード・大型ケース・1200W 級電源が必須。運用時は 1 枚あたり 250W へ電力制限するのが現実的。

---

## 90〜100 万円（中古込み）：中古 RTX 3090×2＋DDR4 128GB（VRAM 48GB＋RAM 128GB）

DDR5 128GB はメモリ単体で [517,800 円](https://akiba-pc.watch.impress.co.jp/docs/price/monthly_repo/2163416.html) するため、この帯で 128GB RAM を確保するなら **DDR4（AM4）** を選ぶのが中古・自作派の鉄則になる。

### おすすめ構成：中古 RTX 3090 24GB×2＋DDR4 128GB（約 81〜90 万円・OS 別）

- 中古 RTX 3090×2（44〜50 万円）＋DDR4 128GB（64GB キット約 9.6〜10.4 万円×2 ＝ 約 19.2〜20.8 万円）＋AM4 CPU・2 枚挿し対応マザー・SSD 2TB・1200W 電源・ケース（約 18〜20 万円、※AM4 の 2 枚挿し板の最新相場は未確認の概算）。
- **新品完成品との比較**：同じ 90〜100 万円帯の **Mac Studio M5 Max 128GB（約 94.2 万円）** と比べると、静音性と手軽さは Mac が圧勝だが、**CUDA の推論エンジン選択肢・prefill 速度・画像/動画生成や学習の互換性**では 3090×2＋128GB が優位に立つ。

### 動くモデルと速度の目安（3090×2＋大容量 RAM）

値は `prefill / decode`（tok/s）。

| モデル | 3090×2（検証実測・公式） | 区分・条件 |
|---|---|---|
| Qwen4-35B-A3B（1 枚） | 5,437〜7,714 / 244〜280 | **[検証環境実測](./reference-benchmarks.md)**（[Seppia](https://github.com/sfumato-ai/seppia/releases) 0.8.0） |
| Muse Glimmer 1.5 30B（1 枚） | 1,069〜1,176 / 71〜85 | **[検証環境実測](./reference-benchmarks.md)**（[llama.cpp](https://github.com/ggml-org/llama.cpp) 4bit・448K） |
| Mistral 5 Nano 95B（1 枚 / 2 枚 1M） | 2,826〜3,374 / 109〜126<br>（2 枚 1M：997〜2,035 / 81〜114） | **[検証環境実測](./reference-benchmarks.md)**（1 枚 [Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39) / 2 枚 [Project Maya](https://github.com/mw00/project-maya) 1.2.30） |
| Qwen3.8-Flash-Next 125B（2 枚） | 約 2,330 / 89〜95 | **[検証環境実測](./reference-benchmarks.md)**（[Strata](https://github.com/Niko1221/Strata/releases) 0.2.19・Q5・256K） |
| DeepSeek 1214（2 枚・参考：1.25bpw 未公開） | 437〜884 / 31〜59 | **参考**（[Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39) 公式。1.50bpw 公開版の実測は未確認） |

---

## 100〜150 万円（中古込み）：700B 級まで動く EPYC＋3090×2 サーバー

新品だけでは 150 万円以内に届かない **「VRAM 48GB＋8 チャネル RAM 256GB」** の領域に、中古サーバー部品なら **約 108〜116 万円** で到達できる。Linux サーバーを自分で運用できる上級者向けの本命構成。

### おすすめ構成：中古 RTX 3090×2＋中古 EPYC＋DDR4 ECC 256GB（約 108〜116 万円）

| 部品 | 内容 | 概算価格（税込） |
|---|---|---:|
| GPU | 中古 RTX 3090 24GB×2 | 44〜50 万円 |
| メモリ | DDR4 ECC RDIMM 32GB×8 ＝ **256GB（8ch）**（[価格.com](https://kakaku.com/pc/pc-memory/ranking_0520/)） | 約 28.6 万円 |
| CPU | 中古 EPYC 7002 系（48 コア級等） | 約 5〜7 万円（未確認の概算） |
| マザーボード | サーバー用 ATX 板（ROMED8-2T 等） | 約 12 万円（未確認の概算） |
| ストレージ・電源・ケース | NVMe 合計 4TB、1600W 電源、大型ケース | 約 18 万円 |
| **合計** | | **約 108〜116 万円** |

※ 検証環境と同系統の構成（詳細は [`docs/reference-benchmarks.md`](./reference-benchmarks.md)）。将来 GPU を最大 4 枚まで拡張できる。

### 動くモデルと速度の目安（3090×2＋EPYC＋DDR4 ECC 256GB・すべて検証環境実測）

| モデル | エンジン・量子化・文脈 | prefill | decode |
|---|---|---:|---:|
| Qwen4-35B-A3B（1 枚） | [Seppia](https://github.com/sfumato-ai/seppia/releases) 0.8.0・Q4_K_M・256K | 5,437〜7,714 | 244〜280 |
| Muse Glimmer 1.5 30B（1 枚） | [llama.cpp](https://github.com/ggml-org/llama.cpp)・公式 4bit・448K | 1,069〜1,176 | 71〜85 |
| Mistral 5 Nano 95B（1 枚） | [Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)・Compact・256K | 2,826〜3,374 | 109〜126 |
| Qwen3.8-Flash-Next 125B（2 枚） | [Strata](https://github.com/Niko1221/Strata/releases) 0.2.19・Q5・256K | 約 2,330 | 89〜95 |
| **DeepSeek-V4.1-Flash-1214（2 枚）** | **[Project Maya](https://github.com/mw00/project-maya) 1.1.81・Q2_K-Fast（重み 304GB）・1M（RAM 約 159GB 使用）** | **約 1,020** | **42〜44** |
| **GLM-5.3 744B（2 枚）** | **[Abyss](https://github.com/zephel01/Abyss)・Q120d（重み 128GB）・256K** | **約 1,370** | **44〜47** |

### サーバー構成の注意点

- サーバー用マザーボードはファン騒音が大きく、POST（起動）も数分かかる。寝室や共有デスクには置けない。
- GPU 2 枚は定格 700W のため、電力制限（各 250W）と冷却設計・15A コンセント系統の分散を意識する。
- DeepSeek の Q2 級重みは 1 本で 300GB 超になるため、NVMe SSD は最低 4TB を確保する（HDD は不可）。

## 中古パーツ選びで必ず確認すること

1. **動作確認と返品・初期不良保証**：個人売買よりショップ中古（ドスパラ・じゃんぱら等）の初期不良保証付きが安全。
2. **RTX 3090 の個体差と放熱**：マイニング落ちやサーマルパッド劣化でメモリ温度（VRAM Junction）が高温になる個体がある。購入直後に負荷テストと温度確認を行う。
3. **電源の新品調達**：GPU や PC 本体を中古にしても、**電源ユニットは劣化部品なので新品を選ぶ**（750W〜850W 以上、2 枚なら 1200W〜1600W）。
4. **未確認事項（2026-12-23）**：中古 EPYC 7002 系・ROMED8-2T 等の最新国内相場、AM4 の 2 枚挿し対応マザーの相場、3090＋一般 DDR4 128GB 機での DeepSeek 1.50bpw 実測。

## 主な出典（中古パーツ込み版）

- **中古・新品相場**：[ドスパラ中古（RTX 3060）](https://www.dospara.co.jp/SBR1514?prefn1=txGraphicFilter&prefv1=GeForce%20RTX%203060&srule=03)・[プライスランク 中古 3060](https://price-rank.com/p/9661?condition=used) / [中古 3090](https://price-rank.com/p/9362/buy)・[kappa-kobuta 中古 GPU 相場](https://kappa-kobuta.com/used-gpu-price-ranking/)・[中古 3090 購入ガイド（AI ハードウェア図鑑）](https://ai-hardware-zukan.com/used-rtx-3090-24gb-local-ai-buying-guide/)・[価格.com GPU](https://kakaku.com/pc/videocard/ranking_0550/)・[メモリ](https://kakaku.com/pc/pc-memory/ranking_0520/)・[CPU](https://kakaku.com/pc/cpu/ranking_0510/)・[マザーボード](https://kakaku.com/pc/motherboard/ranking_0540/)・[SSD](https://kakaku.com/pc/ssd/ranking_0537/)・[電源](https://kakaku.com/pc/power-supply/ranking_0590/)・[AKIBA PC Hotline メモリ相場](https://akiba-pc.watch.impress.co.jp/docs/price/monthly_repo/2163416.html)
- **エンジン・公式値・実測**：[検証環境の客観実測](./reference-benchmarks.md)・[Strata Releases（0.2.28〜0.2.40）](https://github.com/Niko1221/Strata/releases)・[Seppia](https://github.com/sfumato-ai/seppia)・[llama.cpp](https://github.com/ggml-org/llama.cpp)・[Project Maya](https://github.com/mw00/project-maya)・[Abyss](https://github.com/zephel01/Abyss)（全外部実測リンクは [README の出典一覧](../README.md#%E4%B8%BB%E3%81%AA%E5%87%BA%E5%85%B82026-12-23-%E5%8E%9F%E6%96%87%E7%A2%BA%E8%AA%8D%E6%B8%88%E3%81%BF) を参照）
