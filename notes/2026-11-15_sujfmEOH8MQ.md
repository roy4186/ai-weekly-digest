---
video_id: "sujfmEOH8MQ"
title: "【保存版】Runpod Pods入門。RTX 4090を借りて画像生成とLLMを動かす。料金の見方と止め方まで実演《ComfyUI・Ollama》"
channel: "チャエン【AI研究所】〜仕事で使える最新のAI情報を発信〜 Byデジライズ"
company: "other"
url: "https://www.youtube.com/watch?v=sujfmEOH8MQ"
published: "2026-11-15 09:00 JST"
duration_min: 16
views: 2379
source: "channel"
query: ""
model: "gemini-3.5-flash-lite"
processed_at: "2026-11-16 08:58 JST"
---

# 【保存版】Runpod Pods入門。RTX 4090を借りて画像生成とLLMを動かす。料金の見方と止め方まで実演《ComfyUI・Ollama》

```markdown
## 3行要約
- クラウドGPUサービス「Runpod Pods」を利用して、手元のPCでは動かない重いオープンモデル（ComfyUIやOllamaなど）を動かす手法を解説。
- RTX 4090などのGPUを秒単位（1時間$0.89など）で借りて、画像生成やLLMの実行を実演。
- 使用後は必ず「Stop」または「Terminate」で停止・削除し、課金を防ぐ注意点を解説。

## 主な内容
- 01:07 クローズドモデルとオープンモデルの違い、それぞれのメリット・デメリットを解説。
- 02:30 いま話題のオープンモデル（Kimi K3.1 Pro、DeepSeek V4.1、GLM-5.3、Qwen3.8、Gemma 4、gpt-ossなど）を紹介。
- 03:22 オープンモデルを自分で動かすメリット（データ外部流出防止、料金を気にせず使える、カスタマイズ可能など）を説明。
- 04:58 オープンモデルを使う3つの方法（自分のPC、各社のAPI、クラウドGPU）を比較。
- 07:20 GPU専用のクラウド「Runpod Pods」の特徴や、RTX 4090などの料金設定を解説。
- 08:36 RunpodのPodを7ステップで立ち上げ、「ComfyUI」を使って画像生成を実演。
- 10:14 公式のPyTorchテンプレートとOllamaを使い、オープンモデル（gpt-oss 20B）を動かす実演。
- 11:50 ストレージとネットワークボリュウムの仕組みや違いについて説明。
- 12:30 使い終わった後の「Stop（一時停止）」と「Terminate（完全削除）」の手順と違いを解説。
- 13:30 始める前に知っておくべき4つの注意点（GPUの空き状況、Linuxコンテナであること、ネットワークボリュウムの扱い、クレジット残高の通知設定）。

## 発表・新機能・数字
- RTX 4090（24GB VRAM）の料金：$0.89/時（2026年11月時点。実演時はSecure Cloudで$0.89/時、Community Cloudで$0.34/時）
- RTX 5090（32GB VRAM）：$1.19/時
- A40（48GB VRAM）：$0.59/時
- H100 PCIe（80GB VRAM）：$2.89/時
- Runpodのデプロイから起動までの時間：約34秒
- ComfyUIでの画像生成時間：約0.46秒
- gpt-oss 20Bのダウンロード時間：約20秒

## 関係する会社・製品
- Anthropic: Claude
- OpenAI: ChatGPT, gpt-oss
- Google: Gemini, Gemma
- その他: Runpod (Runpod Pods), ComfyUI, Ollama, Kimi (Moonshot AI), DeepSeek, Z AI (GLM), Alibaba (Qwen), Minimax, Mistral

## 誰に役立つか
手元のPCのスペック不足で重い画像生成AIや大規模言語モデル（LLM）のオープンモデルを動かせず、クラウドGPUの利用方法やコスト管理を知りたいエンジニアやクリエイター。

## おすすめ度
★★★★★
（クラウドGPUの選定から実際の立ち上げ、モデルの動かし方、料金発生を防ぐための停止・削除手順まで網羅的に実演されており非常に分かりやすいため）

## 見どころ
- 08:36 「Runpod Pods」を使い、テンプレートからComfyUIを選択して約34秒でGPU環境を起動する手順。
- 10:14 Web端末上でOllamaとgpt-oss 20Bを使い、オープンモデルを動作させて日本語の質問に約1.3秒で回答を得る実演。
- 12:30 予期せぬ課金を防ぐために重要な「Stop（一時停止）」と「Terminate（完全削除）」の使い分けの解説。
```
