# 検証環境（リファレンス構成）の客観ベンチマークデータ

[← 総合ガイド（README）](../README.md) | [新品のみ版](./new-only.md) | [中古パーツ込み版](./with-used.md)

本ガイド内で「検証環境実測」として引用している実測値の測定環境・使用エンジン・モデル・条件を、一次ソース（エンジンおよび公開ベンチマークの公式ページ）へのリンク付きでまとめています。

## リファレンス検証機のハードウェア仕様

| 項目 | 仕様 |
|---|---|
| CPU | AMD EPYC 7002 系（48 コア） |
| メモリ | DDR4-2400 ECC RDIMM 256 GB（32 GB × 8、8 チャネル） |
| GPU | NVIDIA GeForce RTX 3090 24 GB × 2（各 250 W 電力制限で運用） |
| ストレージ | NVMe SSD |
| OS | Linux |

> [!NOTE] 一般のデスクトップ PC へ当てはめる際の注意
> - 検証機は **8 チャネル DDR4 ECC 256 GB＋48 コアサーバー CPU** を搭載しているため、一般の 2 チャネル DDR4 / DDR5 デスクトップ PC では、特に 95B 以上の RAM オフロードを伴うモデルで本表より遅くなりえます。
> - 一方、RTX 3090 は定格 350 W ではなく **各 250 W に電力制限** して測定しています。

---

## モデル別 推論速度の実測一覧（2026 年 11〜12 月測定）

単位はすべて `tok/s`。入力条件は各モデルのテストスイート（4K〜65K 等）における実測レンジ。

| モデル | 使用 GPU | エンジン・設定・重み | 文脈長 | prefill (tok/s) | decode (tok/s) | 測定日 | 備考 |
|---|---:|---|---|---|---|---|---|
| **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** | 1 枚 | [Seppia 0.8.0](https://github.com/sfumato-ai/seppia/releases)・Q4_K_M 調整版・DFlash2 | 256K | 5,437〜7,714 | 244〜280 | 2026-12-19 | 512〜46K 入力 |
| **Muse Glimmer 1.5 30B** | 1 枚 | [llama.cpp](https://github.com/ggml-org/llama.cpp)・公式 4-bit (INT4) | 448K | 1,069〜1,176 | 71〜85 | 2026-12-20 | 4K〜65K 中央値（短いコード 226、98K 初回応答 98 秒、最大 VRAM 23,762 MiB） |
| **Muse Glimmer 1.5 30B** | 1 枚 | [llama.cpp](https://github.com/ggml-org/llama.cpp)・コミュニティ調整版（orcarouter Mix-18G） | 160K 測定（240K 運用） | 1,032〜1,126 | 71〜76 | 2026-12-19 | 256K では画像入力時に VRAM 不足のため 240K へ調整 |
| **Muse Glimmer 1.5 30B** | 1 枚 | [Strata 0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38)・公式 4-bit | 256K | 740〜796 | 59〜75 | 2026-12-23 | 短いコード 156、31K 会話切替時に毎回約 40 秒の再計算（調整版は decode 53〜55）。同時実行混線の既知報告：[Strata #10851](https://github.com/Niko1221/Strata/issues/10851) |
| **Mistral 5 Nano 95B** | 1 枚 | [Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)・Compact 調整版・GPU 画像処理 | 256K | 2,826〜3,374 | 109〜126 | 2026-12-23 | 15K 複数ターン TTFT 0.17〜0.34 秒、最大 VRAM 24,012 MiB（余剰約 0.5 GB） |
| **Mistral 5 Nano 95B** | 2 枚 | [Project Maya](https://github.com/mw00/project-maya) 1.2.30・MTP | 1M | 997〜2,035 | 81〜114 | 2026-12 | 2 GPU での 1M 超長文脈運用 |
| **Qwen3.8-Flash-Next 125B** | 2 枚 | [Strata](https://github.com/Niko1221/Strata/releases) 0.2.19・Q5 | 256K | 約 2,330 | 89〜95 | 2026-11-22 | 2 GPU 構成 |
| **DeepSeek-V4.1-Flash-1214** | 2 枚 | [Project Maya](https://github.com/mw00/project-maya) 1.1.81・Q2_K-Fast（重み 304 GB） | 1M | 4K: 574 / 16K: 1,019 / 64K: 1,260 | 42〜44 | 2026-12-16 | RAM 約 159 GB 使用 |
| **GLM-5.3 744B** | 2 枚 | [Abyss](https://github.com/zephel01/Abyss)・Q120d（重み 128 GB） | 256K | 約 1,370（16K） | 44〜47 | 2026-12-02 | 700B 級 MoE の 2 GPU + 256 GB RAM 動作 |

---

## コーディング実用評価で見えた「tok/s だけでは測れない差」

公開スコアは [Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)（元の高精度重みでの値）。検証環境で行ったコーディング評価（2 種）では、**同じ課題でもモデルごとの出力トークン量が最大 4 倍違う**ことが確認されました。

| モデル | 公開スコア (AA v5.1) | 実バグ修正 5 題（合格・合計時間） | 自作ベンチ v2（総合・満点率） | 自作ベンチ v2（所要時間・総出力トークン） |
|---|---:|---|---|---|
| DeepSeek-V4.1-Flash-1214 | [38](https://artificialanalysis.ai/models/deepseek-v4-1-flash) | 4/5・50 分 37 秒 | 0.57・38% | 160 分・31.7 万（7 回中 6 回が時間切れ） |
| Mistral 5 Nano 95B | [33](https://artificialanalysis.ai/models/mistral-5-0-nano) | 4/5・31 分 15 秒 | 0.99・88% | 122 分・46.1 万 |
| Muse Glimmer 1.5 30B（公式） | [31](https://artificialanalysis.ai/models/muse-glimmer-1-5) | 4/5・19 分 27 秒 | 1.00・94% | 76 分・23.4 万 |
| Qwen4-35B-A3B | [24](https://artificialanalysis.ai/models/qwen4-35b-a3b) | 4/5・55 分 21 秒 | 0.98・75% | 102 分・97.0 万 |
| 参考：Claude Haiku 5.5（クラウド） | [34](https://artificialanalysis.ai/models/claude-haiku-5-5) | — | — | — |

- **実バグ修正 5 題**：不合格の 1 題は 4 モデル共通（採点基準が過度に厳しかった題）のため、この 5 題では合否差は出ていない。
- **自作ベンチ v2（4 題 7 回 1 巡）**：
  - Qwen4-35B-A3B は decode が Glimmer の約 3 倍速いが、出力が約 4 倍（97.0 万 vs 23.4 万トークン）に膨らみ、合計完了時間は Glimmer より長かった（102 分 vs 76 分）。
  - DeepSeek-V4.1-Flash-1214 の時間切れ 6 回は、制限を外して書き切らせて採点したところすべて満点だった。スコア低下の原因は賢さではなく生成速度である。
  - 所要時間は同時実行等の影響を含みうる参考値。

## 2 GPU 運用の実例（役割分担）

RTX 3090 × 2（VRAM 48 GB）の環境では、1 モデルを 2 枚にまたがせるだけでなく、次のように **1 枚ずつ別モデルを常駐させて使い分ける** 構成も実用的です。

- **GPU 0**：Mistral 5 Nano 95B（[Strata 0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39)・256K・109〜126 tok/s）— 総合タスク・長文・画像対応
- **GPU 1**：Muse Glimmer 1.5 30B（[llama.cpp](https://github.com/ggml-org/llama.cpp)・240K〜448K・71〜85 tok/s）— 簡潔な出力が活きるコーディング・エージェント用途

## 関連エンジン・公開ベンチマーク出典

- [Strata Releases](https://github.com/Niko1221/Strata/releases)（[v0.2.36](https://github.com/Niko1221/Strata/releases/tag/v0.2.36) / [v0.2.38](https://github.com/Niko1221/Strata/releases/tag/v0.2.38) / [v0.2.39](https://github.com/Niko1221/Strata/releases/tag/v0.2.39) / [v0.2.40](https://github.com/Niko1221/Strata/releases/tag/v0.2.40)）
- [Seppia Releases](https://github.com/sfumato-ai/seppia/releases)（最新 [v0.8.3](https://github.com/sfumato-ai/seppia/releases/tag/v0.8.3)）
- [llama.cpp](https://github.com/ggml-org/llama.cpp) / [Project Maya](https://github.com/mw00/project-maya) / [Abyss](https://github.com/zephel01/Abyss)
- [Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)
