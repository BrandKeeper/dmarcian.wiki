## Detail Viewer （詳細ビューアー）とは？
Detail Viewerは、DMARCデータを様々な方法で探索し、メールソースをDMARCに準拠させるための方法をお知らせする、包括的なデータ発見ツールです。

## Data Filtering （データフィルタリング）
Detail Viewer は DMARC の導入作業を支援する強力なデータフィルタリングリソースであり、時間とリソースを節約することができるアプリケーションの最も頻繁に使用される要素の1つです。以下のフィルタリングオプションを使用すると、成功例、認証のギャップ、送信パターンなどを特定する能力が高まります。
![DV-filters-collapsed-1024x257](https://user-images.githubusercontent.com/102941051/222097162-2bf71fdc-5df0-4f0d-b7f6-25e5f3607f72.png)

基本的なフィルタリングの検索パラメータでは、次のような選択肢が表示されます。

| 項目 | 説明 |
| ---- | ---- |
| **Domain**| 特定のドメインで検索する |
| **Reporters** | どのソースからレポートが送信されているかを検索する
| **IP/CIDR** | IPアドレスまたはCIDRによる検索する
| **Timeframe** | 結果を確認したい日付を入力する
| **Compliance** | **All Results**: 準拠・非準拠のデータをすべて表示する <br>**Show impact of policy**：DMARCポリシーの影響を受けるメッセージを表示する<br>**Show non-compliant email**：DMARCに失敗したメッセージを表示する<br>**Show compliant email**：DMARCに合格したメッセージを表示する|

Advanced Filters （高度なフィルター） ビューを有効にすると、次のような拡張セクションが表示されます。
![DV-filters-collapsed-1024x257](https://user-images.githubusercontent.com/102941051/222098533-8f6d1ff6-3f33-442e-b09b-dd5e6e53c25d.png)

Advanced Filters により、時間の節約と、より複雑なDMARCプロジェクトに必要なデータ探索の両方の手段を提供します。

Advanced Filters には以下の項目があります。
| 項目 | 説明 |
| ---- | ---- |
| **Source** | 管理またはトラブルシューティングのため、あらかじめ定義されている送信プロバイダーをプルダウンから選択してリストを切り分ける|
| **SPF Alignment** | 特定のメールストリームがSPFによってDMARCのコンプライアンス要件を満たしているかどうかの結果|
| **DKIM Alignment** | 特定のメールストリームがDKIMによってDMARCのコンプライアンス要件を満たしているかどうかの結果|
| **PTR/Server Name** | メッセージを送信したIPアドレスのサーバー名（例：IPアドレスのDNS PTR検索結果）|
| **SPF Raw Result** | 受信者によって実行されたSPFチェックの結果(例：SPFは成功したか/失敗したか/その他)|
| **DKIM Raw Result** | 受信者によって実行されたDKIMチェック結果(例：DKIMは合格か不合格かその他か)|
| **Country** | サーバーが設置されていると推定される国名|
| **SPF Mail From** | SPFを通過させるために使用されたドメイン。このフィールドは、Envelope-From、bounce domain、Return-Pathとも呼ばれる|
| **DMARC Policy Applied** | メール受信者が適用した DMARC ポリシー（データが存在する場合）|


## Email Volume（メール通数）
![Detail-Viewer-middle-section](https://user-images.githubusercontent.com/102941051/222113578-727c1b0d-cdc4-427c-8b7c-dbf286b306b5.png)
Detail Viewer の中段には、カテゴリ別の電子メール ボリュームが表示されます。ここでは、メール通数とそれらがどのカテゴリに分類されるかを簡単に確認することができます。Email Volume とは、お客様のドメインから送信されたメール通数です。画像にマウスオーバーすることで、詳細情報を抽出することができます。

## DMARC Data
![Detail-Viewer-bottom-section](https://user-images.githubusercontent.com/102941051/222114169-7237eda9-a302-432e-b8e2-e52d84d90f3e.png)
Detail Viewer の下部には、ソースごとにグループ化された DMARCデータが表示されます。

このセクションには4つのナビゲーションタブがあり、DMARCデータを分類する4つのハイレベルなカテゴリが表示されます。4つのカテゴリは次の通りです。

**DMARC Capable（準拠の送信元）**

DMARCに準拠したメールを送信することが可能と判定されているメール送信元です。[dmarcian tools](https://dmarcian.com/dmarc-tools/)で表示する場合、DMARC 対応のソースには、ソースに関連付けられた電子メールの現在の DMARC 準拠レベルを示す統計が付随することがよくあります。たとえば、25% の DMARC 準拠率は、このソースの 25% が DMARC を通過していることを意味します。

**Non-compliant Sources（非準拠の送信元）**

DMARC準拠のメールを送信することができないメール送信元です。「Non Compliant Sources」に表示されるサービスを利用している場合は、「DMARC準拠のメールを代理送信する方法」を参照してください。<br>
https://dmarcian.com/how-to-send-dmarc-compliant-email-on-behalf-of-others/

**Forwarders**

フォワーディングは、john@example.org、ジョンが自分のメールを別のメールアドレスに転送するように設定した場合に起こります。転送のもう一つの例は、メーリングリストがメールを転送する方法です。メールの受信者（DMARC XMLレポートを生成するエンティティ）の観点からは、あなたのメールはあなたとは全く関係のないインフラから出ているように見えます。転送元］タブには、お客様の代わりにメールを転送している転送元と、その転送元がDMARCを通過しているかどうかが表示されます。転送されたメールは、DKIMによってのみ認証されますが、メッセージがさまざまな種類のインフラを通して転送されるため、DKIM署名が不注意に壊れる可能性があります。転送された電子メールの場合、DMARCのコンプライアンスは、転送者を通過する際のDKIM署名の「生存率」と同じです。DMARCのコンプライアンス率を高めるには、DMARC対応ソースでサポートされている限り、多くのメールにDKIM署名をするようにしてください。これにより、転送されたメッセージは、仲介者が本文や重要なヘッダーを変更していない限り、次のホップでDMARCチェックをパスすることができます。

**Threat/Unknown** - Threat/Unknownのソースは、詐欺的なものか、正当なものとして識別される必要があるものである。dmarcian developmentが不明なソースを識別するために、ソースの横にある「正当なものとして識別する」ボタンをクリックして、より多くの情報を提供します。

ナビゲーションタブの下にあるグラフは、選択したデータカテゴリーを時系列に可視化したものです。
![Detail-Viewer-Graph](https://user-images.githubusercontent.com/102941051/222400259-1649452a-dbb2-496e-a6fa-697369ed0dc7.png)

このグラフの下には、ソースのリストが表示され、それぞれを展開すると、サーバー名とデータカラムが表示されます。カラムヘッダーにマウスオーバーするか、ページの右側にある「カラムの意味」タブをクリックするか、[ナレッジベースの関連記事](https://dmarcian.com/explanation-of-csv-columns-in-data-exports/)を読んで、ヘッダーとDMARCレポートとの関連性を学ぶことができます。
![Detail-Viewer-showing-sources](https://user-images.githubusercontent.com/102941051/222400523-33064b22-dad8-4536-b81b-33d5a6e1a345.png)

レポーター」列のレポーターをクリックすると、ポップオーバーで表示される便利な並べ替えや、青いプラス記号にマウスオーバーすると非表示にした列のデータを表示する新しい列があります（下図参照）。これは、特定の行をすばやく確認したい場合に、好みの列の表示オプションを調整することなく利用できる便利な機能です。
![Detail-Viewer-hidden-fields](https://user-images.githubusercontent.com/102941051/222400602-d0cc158d-2fe3-4e78-b89d-ce29001d64a5.png)

Detail Viewerに表示されるデータは、現在のDMARCコンプライアンスレベル、ギャップ、メールフローで使用されるSPFとDKIMの値を表しています。アライメントという用語と、メッセージがDMARC準拠の状態を達成する方法について、しっかりと理解しておくとよいでしょう。データの解釈は最初は難しく感じるかもしれませんが、各列の意味を理解し、フィルタリングを実践できるようになれば、道は開けるはずです。

DMARCを理解し、導入するためのお手伝いをさせていただきますので、Detail Viewerについてご不明な点がありましたら、ご連絡ください。