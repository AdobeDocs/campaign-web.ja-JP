---
audience: end-user
title: 配信レポート
description: 配信レポートへのアクセス方法と使用方法について説明します
exl-id: 3f76298f-dc0d-4055-b89d-f11d64fcd66d
TQID: 'https://experienceleague.adobe.com/9TSWj4qGMvMRkNIT6zqMxXsYlxi4vNtUcNOnBKjjZ-g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 01252df5ef63ee2453f94f658da4ddcd42779259
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 100%
---
# 配信レポートの基本を学ぶ {#reports}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_deliveries_selection"
>title="配信の集計レポート"
>abstract="集計データレポートを表示する配信を 2 つ以上選択します。"

**配信レポート**&#x200B;には、各チャネル間の&#x200B;**配信**&#x200B;のみに焦点を当てた詳細なインサイトとデータが表示されます。 個々の配信のパフォーマンス、有効性、結果に関する詳細情報が提供され、包括的な概要が得られます。

各チャネルのレポートと関連指標の完全なリストについて詳しくは、下記のページを参照してください。

* [メール配信レポート](email-report.md)
* [SMS 配信レポート](sms-report.md)
* [プッシュ配信レポート](push-report.md)
* [ダイレクトメール配信レポート](direct-mail.md)

## レポートダッシュボードの管理 {#manage-reports}

Adobe Campaign には、配信ごとにアクセス可能な複数のタイプのレポートが用意されています。 これらのレポートは、メッセージの影響とパフォーマンスをビルトインのダッシュボードで測定し、視覚化します。

レポートを表示および管理するには、次の手順に従います。

1. 特定の配信に関するレポートを生成するには、**[!UICONTROL 配信]**&#x200B;メニューに移動し、レポートする配信を選択します。

1. **[!UICONTROL 配信]**&#x200B;ダッシュボードで、「**[!UICONTROL レポート]**」をクリックします。

   ![「レポート」オプションを示す配信ダッシュボード](assets/manage_delivery_report_1.png){zoomable="yes"}

   また、配信リストの配信名の横にある 3 つのドットの「**その他のアクション**」ボタンを使用し、「**[!UICONTROL レポートを表示]**」を選択します。

   ![「その他のアクション」ボタンがハイライト表示された配信リスト](assets/manage_delivery_report_2.png){zoomable="yes"}

1. 左側のメニューで、リストからレポートを選択します。

   ![左側のパネルのレポート選択メニュー](assets/manage_delivery_report_3.png){zoomable="yes"}

1. 配信を繰り返し行う場合は、「**[!UICONTROL 配信を選択]**」をクリックして、レポートする特定の配信を選択します。

   また、「**[!UICONTROL コンタクト日]**」を選択して、レポートに期間を適用することもできます。

   ![「コンタクト日」オプションを使用した繰り返し配信の選択](assets/delivery-recurring.png){zoomable="yes"}

1. **[!UICONTROL URL とクリックストリーム]**&#x200B;から、**[!UICONTROL 上位訪問リンク]**&#x200B;または&#x200B;**[!UICONTROL 期間]**&#x200B;を選択します。

   「**[!UICONTROL 表示条件]**」オプションを使用すると、URL、ラベルまたはカテゴリでフィルタリングできます。

   ![URL、ラベルまたはカテゴリをフィルタリングする「表示条件」オプション](assets/manage_delivery_report_5.png){zoomable="yes"}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_deliveries_overview"
>title="LINE 配信の概要"
>abstract="LINE 配信の配信予定メッセージ、配信済みメッセージ、配信エラーを表示します。"

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_targeted_population"
>title="LINE ターゲット母集団"
>abstract="**ターゲット母集団**&#x200B;グラフおよび表には、LINE オーディエンスに関連するデータ（配信メッセージ数と除外件数）が表示されます。"

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_overall_stats"
>title="LINE の全体的な統計"
>abstract="**全体的な統計**&#x200B;レポートには、送信された LINE メッセージのデータ（成功およびエラー）が表示されます。"

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_line_exclusions"
>title="LINE の除外"
>abstract="**除外**&#x200B;グラフと表には、除外されたプロファイルが LINE メッセージを受信できなかった理由が表示されます。"

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_line"
>title="LINE 配信スループット"
>abstract="**配信スループット**&#x200B;レポートには、指定した期間内の LINE メッセージの配信速度が表示されます。"
