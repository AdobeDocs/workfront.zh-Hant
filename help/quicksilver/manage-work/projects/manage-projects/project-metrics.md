---
content-type: overview;how-to-procedural
product-area: projects
keywords: 分析，量度，專案，任務，受指派人，完成，狀態，過期，近期
navigation-topic: manage-projects
title: 瞭解專案量度
description: 專案量度可讓您以視覺效果呈現專案中發生的事件，讓您快速評估專案的需求和狀態。 瞭解如何解讀專案左側面板中的量度區域。
author: Alina
feature: Work Management
exl-id: 54c2a59d-9f6b-4126-9526-5169aeda8517
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/ebZ7z4dnpQUN0i0zbEuyqx0tZBbDfTJWgqw743E2a2U
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: be65ef36-43e4-48e1-a062-caa3778e15be
    internal-label: Agile
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc4a98977aa187128daed5091bce6982d5978c32
workflow-type: tm+mt
source-wordcount: '1248'
ht-degree: 2%
---
# 瞭解專案量度

專案量度以圖表格式提供您專案執行方式的一般檢視。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 封裝</td> 
   <td> <p>任何</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td> <p>淺色或更高</p>
   <p>評論或以上</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>檢視專案的存取權</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">物件許可權</td> 
   <td> <p>檢視專案的許可權</p> </td> 
  </tr> 
 </tbody> 
</table>

*如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Workfront license*</td> 
   <td> <p>New: Light or higher </p>
   <p>Current: Review or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configuration</td> 
   <td> <p>View access to Projects</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to a project</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## 先決條件

若要從專案的左側面板存取量度區域，您必須：

* 在版面配置範本的專案區域中啟用左側面板選項量度。

  若要瞭解Workfront管理員或群組管理員如何使用配置範本來自訂左側面板，請參閱[使用配置範本來自訂左側面板](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md)。

## 專案量度區域概觀

專案量度可讓您以視覺效果呈現專案中發生的事件，讓您快速評估專案的需求和狀態。

![專案量度](assets/project-metrics-full-screen-350x238.png)

在量度區域中，您可以檢視專案的整體健康情況，以及：

* 工作進行中或停止的位置
* 誰擁有指派給他們的未完成工作專案
* 逾期或接近計畫完成日期的任務或問題詳細資訊

已完成、未完成及逾期的工作、工作橫條圖、環形圖、受指派人橫條圖，以及按一下清單時便會開啟。

<!--old: You can also drill in to each chart to look more closely at tasks or issues in a specific category.-->

若要深入瞭解檢視這些工作或問題，請參閱[檢視量度詳細資料](#view-metrics-details)。

<!--
this was deprecated: 
>[!TIP]
>
>To see metrics at a higher level for a group of projects within a program, portfolio, etc., navigate to the Enhanced analytics area.  
>To learn more about Enhanced analytics, see [Enhanced analytics overview](../../../enhanced-analytics/enhanced-analytics-overview.md).
-->

## 專案KPI

關鍵績效指標(KPI)會顯示在量度區域的頂端。

![專案量度](assets/project-metrics-kpis-350x52.png)

這些KPI可劃分為下列類別：

| KPI類別 | 定義 |
|---|---|
| 已完成的任務 | **已完成的工作**&#x200B;顯示處於完成狀態的任務數目。 此數字也包含具有自訂狀態（等同於完成）的任務。 |
| 未完成的任務 | **未完成任務**&#x200B;顯示未處於「完成」或「已關閉」狀態，或等同於「完成」狀態的任務數。 |
| 逾期任務 | **逾期任務**&#x200B;顯示超過計畫完成日期且未處於「完成」或「已關閉」狀態，或等同於「完成」或「已關閉」狀態的任務數。 |
| 任務總數 | **總任務**&#x200B;顯示專案中無子任務的任務數。 父系任務不會計算在內。<!--old: shows the total number of tasks in the project--> |

>[!TIP]
>
>若要顯示特定重要績效指標的工作專案清單，請按一下該重要績效指標。 在該清單中，您可以按一下特定工作專案以在新的索引標籤中檢視更多詳細資訊。\
>![已完成的工作](assets/completed-tasks-dialog-350x75.png)\
>如需詳細資訊，請參閱[檢視量度詳細資料](#view-metrics-details)。

## 任務或問題長條圖

在專案KPI下方顯示的長條圖中，您可以檢視專案中工作專案的狀態或優先順序。 預設會選取工作檢視。

在此圖表中選取狀態時，您可以檢視專案中所有任務或問題的狀態。 每個狀態都會分組到圖表中的長條圖中。 所有預設系統狀態和自訂狀態都會顯示在此圖表中。

![依狀態的任務問題](assets/project-metrics-task-issue-by-status-350x120.png)

在此圖表中選取優先順序時，您可以檢視專案中任務或問題的所有優先順序。

![依優先順序的任務和問題](assets/project-metrics-task-issue-by-priority-350x121.png)

>[!TIP]
>
>若要顯示具有特定狀態或優先順序的工作專案清單，請按一下圖表中的長條圖。 在該清單中，您可以按一下特定工作專案以在新的索引標籤中檢視更多詳細資訊。\
>![已完成的工作方塊](assets/completed-tasks-dialog-350x75.png)\
>如需詳細資訊，請參閱[檢視量度詳細資料](#view-metrics-details)。

## 環形圖

位於專案KPI下方的環形圖可讓您檢視專案中已完成工作專案與未完成工作專案的比率。

![按完成狀態排列的任務或問題](assets/tasks-issues-by-complete-status-350x250.png)

在圖表上方的下拉式功能表中，您可以選取下列物件：

| 物件 | 說明 |
|---|---|
| 所有任務 | 選取&#x200B;**任務**&#x200B;會顯示專案中無子任務<!--old: shows you the total number of tasks in the project-->的任務數量，以及已完成和未完成任務之間的比率。 父系任務不會計算在內。 |
| 所有問題 | 選取&#x200B;**個問題**&#x200B;會顯示專案中的問題總數，以及已完成和未完成問題之間的比率。 |

>[!TIP]
>
>若要顯示已完成或未完成的工作專案清單，請按一下環形圖中的該區段。 在該清單中，您可以按一下特定工作專案以在新的索引標籤中檢視更多詳細資訊。\
>![已完成的工作方塊](assets/completed-tasks-dialog-350x75.png)\
>如需詳細資訊，請參閱[檢視量度詳細資料](#view-metrics-details)。

## 被指定者長條圖

受指派人長條圖顯示指派給專案中每個人的任務數量。 此數字會因您從下拉式功能表中選取的類別而異。

![受指派者的任務和問題](assets/tasks-issues-by-assignee-350x104.png)

您可以選擇檢視下列類別中專案的作業指派：

| 完成 | 選取&#x200B;**完成**&#x200B;會顯示指派給每位使用者已完成的工作數量。 |
|---|---|
| 未完成 | 選取&#x200B;**未完成**&#x200B;會顯示指派給每個使用者但尚未完成的任務數目。 |
| 近期 | 選取「**近期**」會顯示指派給每個使用者但尚未達到計劃開始日期的任務數。 |
| 已逾期 | 選取&#x200B;**過期**&#x200B;會顯示指派給每個使用者的已超過計畫完成日期但尚未完成的任務數。 |

>[!TIP]
>
>若要顯示所選類別中指派給特定使用者的工作專案清單，請按一下圖表中使用者名稱旁的橫條。 在該清單中，您可以按一下特定工作專案以在新的索引標籤中檢視更多詳細資訊。\
>![已完成的工作方塊](assets/completed-tasks-dialog-350x75.png)\
>如需詳細資訊，請參閱[檢視量度詳細資料](#view-metrics-details)。

## 檢視量度詳細資料 {#view-metrics-details}

您可以與「量度」區域中的圖表互動，以檢檢視表的不同方面，或更密切地檢檢視表內的任務和問題。

1. 前往您要檢視其量度的專案。
1. 在左側面板中，按一下&#x200B;**度量**。\
   依照預設，「測量結果」區域中的圖表會顯示工作的資訊。\
   ![度量區段](assets/metrics-section-350x298.png)

1. （視條件而定）如果圖表上顯示下拉箭頭，請按一下圖表上的&#x200B;**下拉箭頭**&#x200B;圖示![下拉箭頭](assets/dropdown-arrow.png)，然後從選單中選取您想要的選項。\
   如需每個圖表功能表中選項的相關資訊，請參閱上方的相關區段。

1. （可選）若要更密切地檢視頁面上任何量度的任務或問題，請執行下列動作：

   1. 按一下您要檢視詳細資訊的元素，例如指派給特定使用者的任務、高優先順序的問題或所有逾期任務。

      任務或問題清單隨即顯示。

      ![已完成的工作方塊](assets/completed-tasks-dialog-350x75.png)

   1. 使用清單底部的箭頭來找出您要檢視的任務或問題。

      或

      Select指定數字，用於顯示特定頁面上的任務或問題。

      ![分頁](assets/pagination-300x152.png)

   1. Select任務或問題以檢視更多詳細資訊。

      任務或問題會在新標籤中開啟。

1. （選擇性）若要將專案度量儀表板匯出至.png檔案，請按一下&#x200B;**匯出**&#x200B;圖示![匯出圖示](assets/export.png)，然後從下拉式選單中選取&#x200B;**匯出為PNG**。

   >[!TIP]
   >
   >匯出圖示板時，匯出的檔案僅包含目前顯示在檢視區中的內容。 若要在匯出的檔案中加入某些專案，您可能需要在頁面上上下捲動，或調整瀏覽器的縮放設定。
