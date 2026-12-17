---
title: Campaign Webでの共同作業
description: Adobe Coworkerの概要、Adobe Campaign Webでの仕組み、使い方を説明します
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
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
source-wordcount: '444'
ht-degree: 1%
---
# Campaign Webでの共同作業 {#ai-features}

>[!BEGINSHADEBOX]

**このページでは、** Adobe Coworkerの概要、Adobe Campaignでの仕組み、および始め方について説明します。 次に、Coworkerをどこで開くか、何をするように求めるか、どのプロンプトから始めるか、どのガードレールで管理できるかなどを確認します。

>[!ENDSHADEBOX]

Adobe Coworkerは、Adobeの顧客体験向け会話型エクスペリエンスを提供しています。 Campaign Webでは、必要な内容を日常言語で記述し、同僚がワークフロー、配信、レポート、データモデルなどの実際のCampaign オブジェクトを検索、ビルド、チェック、レポートします。 何かを変更する前に承認を求められます。

Coworkerは、Campaign MCP サーバーを介してCampaign インスタンスに接続し、常に独自のAdobe ログイン権限とCampaign権限で動作します。

## クイックナビゲーション {#quick-navigation}

次のグループ化されたリンクを使用して、必要なトピックにジャンプします。

* **対話型AIと同僚：** [同僚について](#about-cx-coworker)、[仕組み](#how-it-works)、[入門](#get-started)、[同僚へのアクセス &#x200B;](coworker-access.md)
* **スキル：** [実行できること](coworker-what-you-can-do.md)、[提案されたプロンプト &#x200B;](coworker-what-you-can-do.md#suggested-prompts)、[例：アイデアからオファーの電子メールまで](coworker-what-you-can-do.md#example)
* **制御と安全性：** [組み込みのガードレール &#x200B;](coworker-guardrails.md#guardrails)、[現在のスコープ &#x200B;](coworker-guardrails.md#scope)
* **ヘルプ：** [FAQ](coworker-guardrails.md#faq)

## Cowakerについて {#about-cx-coworker}

Adobe Workfrontは、Adobeの会話型エクスペリエンスとビジネスアプリケーションを統合して業務の効率化を図り、Adobeのアプリケーション全体で顧客体験とマーケティングワークフローを自動化するのに役立ちます。 手作業による設定ステップを一度に実行する代わりに、ビジネス目標を自然言語で記述し、作業の計画、実行、検証を実施します。

詳しくは、同僚のドキュメントを参照してください。

* [同僚チャットの基本](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/ui-guide){target="_blank"} – 同僚チャットにアクセスして移動する方法、および各エクスペリエンスが利用できる場所。
* [同僚チャットの使用例](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} – すべてのCampaign スキル、その背後にあるツール、サンプルプロンプト。

## 仕組み {#how-it-works}

Campaign MCP サーバーは、CoworkerなどのAI アシスタントをAdobe Campaign インスタンスに直接接続します。

1. 質問したり、日常言語でタスクを説明したりします。
1. CoworkerはCampaign MCP サーバーにリクエストを送信し、それを安全なCampaign アクションに変換します。
1. Campaign MCP サーバーは、Campaign インスタンス（ワークフロー、配信、レポート、データモデル）でこれらのアクションを実行し、結果をCoworkerに返します。

全て自分のインスタンスで実行します。 すべてのアクションは、Adobe ログインとCampaign権限で実行されるため、Campaignで既に表示および実行が許可されているもののみを表示および実行できます。

## 基本を学ぶ {#get-started}

1. **Connect:** Coworkerは、アクセス可能なCampaign インスタンスを表示します。
1. **探索：**&#x200B;最初に、何が実行されているか、何が失敗したか、どのように実行したか、という質問から始めます。
1. **ワークフローと配信のドラフトを作成し、各変更を承認します。**
