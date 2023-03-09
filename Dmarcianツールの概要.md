## Dmarcian の利用開始にあたって
dmarcianのアカウントを使い始めるのに役立つように、この概要を作成しました。

dmarcianのプラットフォームは、DMARC XMLレポートデータの収集と処理を自動化し、、ベストプラクティスに従って電子メールを送信できるようにします。 DMARCデータは、ドメインのなりすましの可能性や、SPFやDKIMの認証設定の問題を監視するために使用されます。dmarcianは、ドメインネームシステム（DNS）設定にあるDMARCレコードから生成されたXMLファイルを使いやすいフォーマットで解釈し、メールエコシステムを管理できるようにします。

dmarcianのプラットフォームはDMARCデータをリアルタイムで収集・処理するため、メール配信の流れを可視化し、ドメインの使用状況を監視することが可能です。DMARC技術を活用することで、あなたが送信するメールが本物であることを確認し、あなたのドメインからフィッシングやなりすましが行われる可能性を防止することができます。

このプロセスは、DMARCレコードを公開することによって、あなたにに代わって電子メールを送信するソースを検出することから始まります。

## DMARC レコードの公開
dmarcianのプラットフォームを利用する最善の方法は、DMARCレコードをdmarcianのアカウントに向けることです。これにより、DMARCレポートが直接dmarcianアカウントに届き、その傾向を観察したり、新しい脅威が発生したときに警告を受けたりすることができるようになります。ドメイン用のXMLレポートをすでにお持ちの場合は、必要に応じてアカウントにアップロードすることができます。

また、dmarcianでは[DMARCレコードを生成するためのツール](https://dmarcian.com/dmarc-record-wizard/)を用意しています。すでに公開している場合は、適切に[フォーマット](https://dmarcian.com/dmarc-inspector/)されているかを確認できます。 まだ公開していない場合は、この[手順](https://dmarcian.com/how-to-publish-a-dmarc-record/)に従ってください。

DMARCのデータは24時間サイクルで生成されるため、数日後には十分なデータが収集され、意味のあるレポートの生成が開始されます。 DMARCレコードを公開してから 48時間以上経過してもデータが表示されない場合は、この[アドバイス](https://dmarcian.com/no-xml-reports/)を参考にしてください。

DMARC は DKIM と SPF に基づいて構築されているため、これらのいずれかをまだ展開していない場合は、役立つ[ツール](https://dmarcian.com/dmarc-tools/)がdmarcianにあります。

もっと詳しく知る：

* [DMARC の使用を開始する](https://dmarcian.com/getting-started-with-dmarc/)
* [DMARC レポートの違い: RUA と RUF](https://dmarcian.com/rua-vs-ruf/)
* [SPF とは: Sender Policy Framework と、メールにとって重要な理由](https://dmarcian.com/what-is-spf/)
* [DKIMとは何ですか? DomainKeys 識別メール](https://dmarcian.com/what-is-dkim/)

## DmarcianのDMARC 管理プラットフォーム
![DomainOverview_Overall_090321-top-1024x331](https://user-images.githubusercontent.com/102941051/223911564-bfea8e2e-3503-40f2-a78c-d1d138f6aa54.png)

情報がアカウントに流入すると、ドメインがインターネット上でどのように使用されているかが視覚的に表示されます。 [Domain Overview](https://github.com/BrandKeeper/dmarcian/wiki/%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%81%AE%E6%A6%82%E8%A6%81)にアクセスして、ドメインの状態を評価できます。 そこから、DMARC、SPF、DKIM の状態を表示し、ドメインのボリュームを判断できます。

![DomainOverview_Overall_090321-bottom-1024x474](https://user-images.githubusercontent.com/102941051/223916971-81215ff7-a9db-4b12-88cd-ec7165687916.png)

dmarcianのSource Viewerは、あなたのメールドメインを使用しているメールソースをクラス最高の形で可視化します。DMARCでメールドメインを保護する前に、メールのすべての送信元がDMARCに準拠したメールを送信するように設定され、整列されている必要があります。dmarcianのSource Viewerはメールの送信元とそのコンプライアンスレベルを確認することができます。各送信元のSPFとDKIMのパーセンテージをクリックすると、その送信元をDMARCに準拠するように設定する方法についての詳細が表示されます。
![SourceViewer_2021-09-03-1024x300](https://user-images.githubusercontent.com/102941051/223917850-b3a8a9ac-0a38-45d8-b22b-ce8bff47038a.png)


DMARC Manager ナビゲーション タブからもリンクされている[Detail Viewer](https://github.com/BrandKeeper/dmarcian/wiki/Detail-Viewer%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)を使用すると、指定した粒度でDMARCデータをさまざまな方法で調べることができます。ページの上半分には、データのタイムラインが表示され、日付セレクタ、ドメインおよびデータプロバイダピッカなどの検索パラメータ、および潜在的なDMARCポリシーに基づいて異なる結果を明らかにするフィルタが表示されます。
![DetailViewer_Search_090321-1024x175](https://user-images.githubusercontent.com/102941051/223917890-d9660375-8efe-4d86-9496-be9344e650bf.jpg)


Detail Viewerの下半分には、4つのハイレベルなタブに分類されたデータが表示されます（下図）。「DMARC Capable（準拠の送信元）」「Non-compliant Sources（非準拠の送信元）」「Forwarders（転送の送信元）」「Threat/Unknown（脅威/未知の送信元）」です（データの分類方法については、[こちら](https://dmarcian.com/how-does-dmarcian-identify-sourcesforwardingthreat/)をご覧ください）。各タブには、インフラストラクチャのグループと DMARC コンプライアンスの詳細が表示され、展開して各メッセージフローの詳細を表示できます。 このデータは、あなたのドメインを使用しているメールストリームがメール受信者にどのように認識されているかを明らかにします。
![DetailViewer_090321-1024x407](https://user-images.githubusercontent.com/102941051/223917913-bc3899f1-c758-489b-9b4d-0921b4233dc1.png)


これは始まりにすぎません。dmarcianのプラットフォームは機能が豊富で、それを直接体験する最良の方法です。

### 出典元
[Getting started with dmarcian](https://dmarcian.com/getting-started-with-dmarcian/)
