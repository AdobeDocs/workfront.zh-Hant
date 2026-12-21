---
title: CX Enterprise Coworker中的Workfront技能和功能
content-type: reference
description: 瞭解Adobe Workfront中可供同事使用的技能和功能。
author: Becky
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 67d5ab98bdddbf4ed82724c2c0138d70ee3d2793
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 2%
---
# CX Enterprise Coworker中的Workfront技能和功能

>[!IMPORTANT]
>
>AI助理在2027年4月15日後將不再可用。

本文列出Workfront中CX Enterprise Coworker目前可用的功能和技能。

## 功能

以下是Workfront中同事的一般功能。 若要讓同事提出逐步計畫並暫停您的核准，再採取行動，請在聊天輸入方塊中開啟計畫模式。

* **尋找並報告工作。** 以簡單語言搜尋並列出專案、任務、問題、使用者和投資組合。
* **工作摘要。** 概述專案、任務和問題，包括「本專案的最後一週」。
* **建立和管理工作。** 建立、更新及刪除專案、任務及工作分派，包括從範本建立的專案。
* **管理核准。** 新增或移除參與者和階段、設定截止日期、傳送提醒，以及建立或套用核准範本。
<!--
Pushed to the Jan 7 release. Uncomment at release.
* **Make approval decisions.** Approve or reject approvals on your behalf.
* **Manage grouped approvals.** Create and update grouped approvals.
-->
* **使用Workfront Planning。** 查詢及管理記錄、記錄型別和檢視，包括使用Planning Designer。
* **使用構思空間（測試版）。** 集思廣益，建立行銷活動簡報，並進行研究。
* **回答產品問題。** 從Workfront檔案中擷取指示和參考資訊。
* **跨Adobe工作。** 從右側面板存取其他Adobe產品，或跳至完整的Co-worker介面。
* **遵循許可權。** 將動作限製為您在Workfront中已允許執行的操作，預設為唯讀存取。

## 技能

這些技能所涵蓋的技能可在同事中透過對話介面取得，您不需要直接呼叫這些技能。 不過，如果您確實要直接呼叫技能，可以在「同事」面板中輸入斜線`/`並輸入技能名稱，以呼叫技能。

對於範例提示，請參閱文章[使用Adobe Workfront MCP伺服器](/help/quicksilver/ai-in-workfront/workfront-mcp-server/use-workfront-mcp-server.md)中的提示。

* [Workfront規劃技能](#workfront-planning-skills)
* [Workfront技能](#workfront-skills)

### Workfront規劃技能

* [Workfront Planning解決方案設計師](#workfront-planning-solution-architect)
* [管理Workfront Planning](#manage-workfront-planning)
* [創意力空間（測試版）技能](#ideation-space-beta-skills)

#### Workfront Planning解決方案設計師

名稱： `wf-planning-solution-architect`

此技能可回答與Workfront規劃相關的問題，包括但不限於：

* Workspace設計
* 公式欄位語法
* API篩選
* 記錄連線
* 自動化選項
* 報告
* 存取權和許可權
* 整合
* 依定價層級區分的產品限制

#### 管理Workfront Planning

名稱： `manage-workfront-planning`

此技能可查詢和管理Workfront Planning物件，例如：

* 工作區
* 區段
* 記錄類型
* 欄位
* 檢視
* 記錄
* 業務規則

#### 創意力空間（測試版）技能

>[!NOTE]
>
>創意空間目前以Workfront Planning的附加功能提供予Beta版。
>
>如需有關創意力空間的詳細資訊，請參閱[開始使用Adobe Workfront計畫的創意力空間](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md)。

構思空間是Adobe由AI支援的戰略構思功能，直接內建在Workfront Planning中。 它為行銷團隊提供結構化、以資料為根據的行銷活動策略起點，並以組織真實績效歷史記錄為基礎的AI產生簡報，取代手動研究和猜測。

同事有多種技能可使用Workfront規劃構思空間。 這些涵蓋的動作包括：

<!--list duplicated in: help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-prompts-and-best-practices.md-->

* 行銷活動構想 — 使用您附加的來原始檔和其他來源，在行銷活動和其他主題的畫布上集思廣益並產生構想卡片。 這是構思的主要起點。
* Campaign對話 — 在Ideation Space應用程式中以對話方式處理行銷活動想法。
* 行銷活動簡報 — 建置並調整結構化的行銷活動簡報，並加上護欄，確保簡報完整且順利進行。
* 檔案問答 — 針對您附加至創意工作階段的檔案提出問題。
* 研究 — 拉入研究，在畫布上為您的創意提供資訊。
* 入門提示 — 取得建議的提示，以開始或擴大您的構思。
* 開啟畫布 — 啟動或跳至創意空間畫布（從應用程式外部的常規聊天開始時使用）。

### Workfront技能

* [管理Workfront物件](#manage-workfront-objects)
* [查詢Workfront資料](#query-workfront-data)

#### 管理Workfront物件

名稱： `manage-workfront-objects`

此技能會建立和更新Workfront專案、任務、問題、投資組合和計畫。 範例包括但不限於：

* 建立專案
* 新增任務
* 設定計畫日期
* 指派任務

#### 查詢Workfront資料

名稱： `query-workfront-data`

此技能可尋找、列出及報告Workfront物件。 以下是此類Workfront物件的部分範例，但清單並不完整：

* 專案
* 任務
* 問題
* 使用者
* 專案組合



