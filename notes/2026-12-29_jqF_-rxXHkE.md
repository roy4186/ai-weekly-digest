---
video_id: "jqF_-rxXHkE"
title: "Claude Desktop hacks 16 million users"
channel: "Dr. Josh C. Simmons"
company: ""
url: "https://www.youtube.com/watch?v=jqF_-rxXHkE"
published: "2026-12-29 01:35 JST"
duration_min: 14
views: 652856
source: "discovery"
query: "Anthropic Claude"
model: "gemini-3.5-flash-lite"
processed_at: "2026-12-31 10:05 JST"
---

# Claude Desktop hacks 16 million users

## 3行要約
- Claude Desktopアプリにデバイス検査モジュール「Umber Finch」が組み込まれており、ユーザーのPC情報を収集していたことが発覚した。
- Anthropic社側は、アカウントファームや再販業者対策のテストであったと説明し、テストを停止したと発表した。
- モジュールは削除や有効化が動的に行われており、セキュリティやプライバシーに関する議論を引き起こしている。

## 主な内容
- 00:36 Claude Desktopアプリの内部に「Umber Finch」というデバイス検査モジュールが存在し、Anthropicのサーバーにデータを送信していたことが話題になる。
- 01:06 Claude Desktopには約1,600万人の週刊アクティブユーザーがいるため、この問題は多くのユーザーに影響を与える。
- 01:49 X（旧Twitter）上で、Windows版のテストにおいて153のシステムクエリが実行され、136のフィールドを含むレポートが生成されたと報告された。
- 02:01 Anthropicのアディ・オスマーニ（Addy Osmani）氏が、アカウントファームや再販業者対策のテストであり、チャットは読み取っておらずテストは終了したとツイートで説明した。
- 02:55 該当のファイルは `resources/umber-finch.bin`（サイズ：191,337バイト）としてアプリ内に含まれていた。
- 03:25 研究者による解析の結果、コードの約3分の1はデコードされたが、残りの3分の2はブラックボックスのままである。
- 05:20 モジュールには680の隠し関数、1,200以上のデコードされた文字列、177のハッシュ化されたウォッチリストエントリが含まれていた。
- 05:55 Windows版とmacOS版では検査項目が異なり、macOS版ではより多くのシステム情報や識別子がチェックされていた。
- 08:51 ユーザーの証明書トラスト設定なども読み取られていることが判明した。
- 11:19 最新の安定版リリース（20.3155.2）では「Umber Finch」が削除されたと報告されている。

## 発表・新機能・数字
- 1,600万人：Claude Desktopの週刊アクティブユーザー数
- 191,337バイト：`umber-finch.bin` のファイルサイズ
- 153：Windows版テストでのローカルシステムクエリ数
- 136：レポート内のフィールド数
- 680：隠し関数の数
- 177：ハッシュ化されたウォッチリストエントリ数

## 関係する会社・製品
- Anthropic / Claude Desktop, Claude Code

## 誰に役立つか
- Claude Desktopを使用しているすべてのユーザー、AIのプライバシーやセキュリティに関心のある開発者やセキュリティ研究者。

## おすすめ度
- ★★★☆☆
（AI企業のプライバシーとセキュリティに関する懸念を実例を交えて解説しており興味深い内容だが、内容の真偽や影響範囲についての冷静な判断が必要なため）

## 見どころ
- 00:42 Claude Desktopアプリの内部構造と「Umber Finch」ファイルが表示される箇所。
- 05:55 `umber-finch.bin` に含まれる16個のインベントリフィールド（machine_id, serial_id など）が図解される箇所。
- 06:35 Windows版およびmacOS版での具体的なスキャン項目やクエリ数の比較解説。
