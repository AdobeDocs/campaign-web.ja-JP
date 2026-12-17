---
title: ガードレールとFAQ
description: Adobe CampaignでAdobe Coworkerを使用する際に制御できるガードレール、現在の範囲、および頻繁な質問について説明します
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---
# ガードレールとFAQ {#coworker-guardrails}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、Coworkerがユーザーのコントロールを維持する方法、今日のサポート内容、よくある質問に対する回答を説明します。

>[!ENDSHADEBOX]

## 組み込みのガードレール {#guardrails}

共同作業は強力で、常にコントロールできます。

* **すべての変更を承認します：** Campaignに書き込んだものは、最初に承認を求めます。
* **最初にプレビュー：** ドラフト、シミュレーション、データベースのプレビューは、何かが実際になる前に表示されます。
* **お客様の権限が適用されます：** AdobeへのログインとCampaignの権限によって、許可される内容が決まります。
* **保護オブジェクト：**&#x200B;組み込みのテンプレートとワークフロー、および実行中のワークフローは編集できません。 ドラフト配信と停止したワークフローのみを編集できます。
* **誤って送信することはありません：**&#x200B;同僚は配信を準備できますが、送信やスケジュールを設定することはできません。 Campaignでの滞在の送信。
* **安全な編集：** オブジェクトを上書きすると、バックアップが保持され、他のユーザーがその間にオブジェクトを変更した場合、編集は拒否されます。
* **書き込み前の検証：** リンク、参照、チャネル、スキーマ定義は、保存される前にチェックされます。
* **データの最小化：** ログテキストで顧客データを引用できるため、ログサンプルはデフォルトでオフになっています。

## 現在の範囲 {#scope}

**現在サポート中**

* 電子メール、SMS、iOSプッシュ通知、Androidプッシュ配信。
* マーケティング配信とテンプレート：
* アクセスできる任意のCampaign インスタンス。

**まだサポートされていないか、設計されています**

* Campaignでの送信とスケジュールの滞在。
* ダイレクトメールとソーシャルチャネルはまだサポートされていません。
* トランザクションメッセージ（メッセージセンター）は、まもなく送信されます。
* AIで生成されたドラフトを確認する：複雑なフィルターは、Campaignで最終的な調整が必要な場合があります。

## FAQ {#faq}

* **同僚がサポートするCampaign バージョンはどれですか？**

  共同作業スキルは、Adobe Campaign v8で動作します。 Campaign Classic v7およびCampaign Standardはサポートされていません。

* **同僚は配信を送信できますか？**

  いいえ。 チームメンバーは配信を作成、準備し、ターゲティングとパーソナライゼーションを確認できますが、送信とスケジュールの設定はCampaign内で保持されます。

* **同僚は自分の承認なしに自分のデータを変更できますか？**

  いいえ。 Campaignに書き込む内容は、最初に承認を求め、Campaignの権限はすべてのアクションに適用されます。

* **Campaignのスキルとツールの完全なリストはどこにありますか？**

  [Coworker Chatの使用例：Campaign](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}を参照してください。
