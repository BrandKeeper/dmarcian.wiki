## Detail Viewerとは？
詳細ビューアーは、さまざまな方法で DMARC データを探索し、電子メール ソースを DMARC に準拠させる方法を通知できる包括的なデータ検出ツールです。

## データフィルタリング
アプリケーションで最も頻繁に使用される要素の 1 つである詳細ビューアーは、DMARC の展開作業を支援する強力なデータ フィルタリング リソースであり、時間とリソースを節約します。次のフィルタリング オプションを使用すると、成功、認証のギャップ、送信パターンなどを特定する能力が向上します。
![DV-filters-collapsed-1024x257](https://user-images.githubusercontent.com/102941051/222097162-2bf71fdc-5df0-4f0d-b7f6-25e5f3607f72.png)

基本的なフィルタリングの検索パラメータでは、次のような選択肢が表示されます。

| 項目 | 説明 |
| ---- | ---- |
| **Domain**| ドメインで検索 |
| **Reporters** | レポート送信元を検索する
| **IP/CIDR** | IPアドレスまたはCIDRによる検索
| **Timeframe** | 結果を表示したい日付を入力します
| **Compliance** | **All Results**: 準拠・非準拠のデータをすべて表示 <br>**Show impact of policy**：DMARCポリシーの影響を受けるメッセージを表示します。<br>**Show non-compliant email**：DMARCに失敗したメッセージを表示します。<br>**Show compliant email**：DMARCに合格したメッセージを表示します。|

Advanced Filtersビューを有効にすると、次のような拡張セクションが表示されます。
![DV-filters-collapsed-1024x257](https://user-images.githubusercontent.com/102941051/222098533-8f6d1ff6-3f33-442e-b09b-dd5e6e53c25d.png)

高度なフィルターにより、時間の節約と、より複雑なDMARCプロジェクトに必要なデータ探索の両方の手段を提供します。

アドバンストフィルターには以下の項目があります。
| 項目 | 説明 |
| ---- | ---- |
| **Source** | 管理またはトラブルシューティングのために、お客様に代わって送信するソースの精選されたリストを切り分けます|
| **SPF Alignment** | 特定のメールストリームがSPFによってDMARCのコンプライアンス要件を満たしているかどうかの結果|
| **DKIM Alignment** | 特定のメールストリームがDKIMによってDMARCのコンプライアンス要件を満たしているかどうかの結果|
| **PTR/Server Name** | メッセージを送信したIPアドレスのサーバー名（例：IPアドレスのDNS PTR検索結果）|
| **SPF Raw Result** | 受信者が行ったSPFチェックの結果(例：SPFは成功したか/失敗したか/その他)|
| **DKIM Raw Result** | 受信者が行った生のDKIMチェック結果(例：DKIMは合格か不合格かその他か)|
| **Country** | サーバーが設置されていると思われる国名。|
| **SPF Mail From** | SPFを通すために使用されたドメイン。このフィールドは、Envelope-From、bounce domain、Return-Pathとも呼ばれる|
| **DMARC Policy Applied** | メール受信者がメッセージに適用した DMARC ポリシー（ある場合）|


## Email通数

## DMARCデータ

## 
