---
title: Adobe Workfront Planning物件限制總覽
description: Adobe Workfront Planning限制您可在執行個體中建立的物件數目。 物件限制已生效，可改善產品效能並增強您對Workfront規劃的體驗。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 3%
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Adobe Workfront Planning物件限制總覽

<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，對於啟用快速發行的客戶，生產環境中每月也會提供相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

{{planning-important-intro}}


Adobe Workfront Planning限制您可在執行個體中建立的物件數目。 物件限制已生效，可改善產品效能並增強您對Workfront規劃的體驗。

下表顯示您可以在Workfront Planning中建立多少物件的限制。 限制可能會有所變更。

| Adobe Workfront計畫物件 | 限制 |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
| 一個Workfront例項的工作區數 | 無限制* |
| 一個工作區的區段數 | 50 |
| 一個工作區的記錄型別數 | 100 （這包括來自所有區段的記錄型別，以及在使用工作區範本時建立的記錄型別） |
| 生產環境中一種記錄型別的記錄數 | 25,000 |
| 預覽中<span class="preview">單一記錄型別的記錄數</span> | <span class="preview">計畫Select： 25,000 <br>計畫Prime： 50,000 <br>計畫Ultimate： 100,000</span> |
| 一個工作區的記錄數 | 計畫Select： 25,000 <br>計畫Prime： 500,000 <br>計畫Ultimate： 1,000,000 |
| Workfront Planning單一例項的總記錄數 | 計畫Select：500,000 <br>計畫Prime：2,000,000 <br>計畫Ultimate：無限制 |
| 一種記錄型別或分類法的欄位數 | 500 |
| 單行文字欄位的字元數 | 1,000 個字元 |
| 段落欄位的字元數 | 10,000 個字元 |
| 一種記錄型別的段落欄位數 | 20個段落欄位 |
| 可用來匯入記錄型別表格中資訊的檔案大小 | 1MB |
| 可用於透過API匯入記錄型別表格中資訊的檔案大小 | 1.5毫巴 |
| 提出API要求的速率 | 每分鐘200個請求 |
| 單一使用者可為一個記錄型別建立的檢視次數 | 100 |
| CSV的Excel檔案大小，您可以匯入以建立記錄型別 | 5MB |
| 您可以匯入CSV或Excel檔案以建立記錄型別的列數 | 25,000 |
| 您可以匯入CSV或Excel檔案以建立記錄型別的欄數 | 500 |
| 使用CX Enterprise Coworker建立記錄時，CSV或Excel檔案中可匯入的列數 | 超過10,000 |
| 一種記錄型別的公式欄位數 | 20 |
| 一種記錄型別的連線欄位數 | 30 |
| 公式欄位運算式中的字元數 | 50,000 |
| 可與Planning物件共用的實體（使用者、角色、團隊、公司、群組）數目 | 100 |
| 您可以一次大量共用的記錄數 | 100 |
| 階層中的記錄型別數 | 4 |
| 工作區中的階層數 | 5 |
| 階層內從父記錄型別連線到子記錄型別的一個記錄的父記錄數 | 10 |
| 多重選取連線型別中連線至一個記錄的記錄數，這些記錄之間未設定階層 | 500 |
| <span class="preview">每個記錄型別的查閱欄位數目</span> | 40 |
| <span class="preview">每個記錄型別的長文字查閱欄位數目</span> | 5 |
| <span class="preview">單一長文字查閱欄位儲存格值中的字元數（在表格檢視中）</span> | 50,000字元 |
| <span class="preview">全域記錄型別可匯入</span>的工作區數 | 100 |
| <span class="preview">全域記錄型別可以有</span>個欄位 | 主要原始工作區中的<span class="preview">500 <br>所有其他次要工作區中的100個本機欄位</span> |



*我們建議您不要有太多工作區，因為這些工作區可能會變得難以管理，而且您的工作流程可能太分散。

如需Workfront Planning定價和封裝的相關資訊，請聯絡您的客戶經理。

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
