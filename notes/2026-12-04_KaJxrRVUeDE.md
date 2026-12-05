---
video_id: "KaJxrRVUeDE"
title: "Built-in delegation with Responses"
channel: "OpenAI"
company: "openai"
url: "https://www.youtube.com/watch?v=KaJxrRVUeDE"
published: "2026-12-04 11:50 JST"
duration_min: 3
views: 2814
source: "channel"
query: ""
model: "gemini-3.5-flash-lite"
processed_at: "2026-12-05 11:27 JST"
---

# Built-in delegation with Responses

## 3行要約
- GPT Liveがユーザーとの会話を維持しながら、バックエンドモデルへ処理を委任する仕組みを解説。
- バックエンドとの接続方法には「組み込み統合」と「クライアント委任」の2種類が存在する。
- Responses委任では、モデルの選択、指示、ツールの指定を独立して設定可能。

## 主な内容
- 00:00 GPT Liveにおける委任（Lesson 5: Built-in delegation with Responses）の概要説明。
- 00:05 GPT Liveが会話を続けながら、バックエンドモデルに作業を委任する仕組み。
- 00:33 バックエンド接続の2つの方法：組み込み統合とクライアント委任。
- 00:41 組み込み統合（Built-in integration）の動作と、会話コンテキストの自動共有について。
- 00:59 クライアント委任（Client delegation）による、アプリケーション側でのコンテキスト準備と処理の実行。
- 01:16 どちらのアプローチでもアプリケーション側が権限管理、カスタムツール、アクティビティ記録を保持する仕組み。
- 01:42 Responses委任におけるバックエンドモデルの選択、指示、ツールの設定方法。
- 02:13 GPT Liveの委任時における組み込み統合のデータフロー（Sideband WebSocketを通じたイベントとツール呼び出しの処理）。
- 03:05 次回レッスン（Built-in delegation with Decisions）の予告。

## 発表・新機能・数字
- 特になし

## 関係する会社・製品
- OpenAI / GPT Live, Responses

## 誰に役立つか
- OpenAIのAPIを使用してGPT LiveやAIエージェント、カスタムツールの統合を開発しているエンジニア。

## おすすめ度
- ★★★★☆（GPT Liveとバックエンドモデルの連携方法が図解付きで体系的に説明されているため）

## 見どころ
- 00:05 GPT Liveからバックエンドモデルへ処理が委任され、結果が返るまでの流れ。
- 00:33 2つの接続方法（組み込み統合とクライアント委任）の違い。
- 02:13 Sideband WebSocketを用いたGPT Liveとサーバー間の詳細なデータフロー解説。
