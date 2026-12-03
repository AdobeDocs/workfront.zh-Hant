---
title: 使用版面配置範本自訂釘選頁面
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: 在版面配置範本中，您可以在Adobe Workfront頂端釘選希望使用者始終可用的頁面。 這些頁面可以透過「主要功能表」或控制面板來存取。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 7%
---
# 使用版面配置範本自訂釘選頁面

{{preview-fast-release-general}}

在版面配置範本中，您可以在Adobe Workfront頂端釘選希望使用者始終可用的頁面。 這些可能是透過主功能表![主功能表圖示](assets/main-menu-icon-left-nav.png)存取的頁面，或是儀表板。

使用者自行新增的任何圖釘都會顯示在您在版面配置範本中新增的圖釘的右側。

如需有關釘選頁面的詳細資訊，請參閱[釘選頁面以自訂您的工作區](../../../workfront-basics/the-new-workfront-experience/pin-pages.md)。

如需配置範本的詳細資訊，請參閱[建立和管理配置範本](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)。

如需有關群組配置範本的資訊，請參閱[建立和修改群組的配置範本](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md)。

配置版面範本後，您必須將其指派給使用者，才能讓其他人看到您所做的變更。 如需將配置範本指派給使用者的詳細資訊，請參閱[將使用者指派給配置範本](../use-layout-templates/assign-users-to-layout-template.md)。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront 封裝</td> 
   <td><p>任何</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront授權</td> 
   <td><p>標準</p>
       <p>規劃</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td> <p>若要在系統層級執行這些步驟，您需要系統管理員存取層級。</p>
        <p>若要為群組執行這些動作，您必須是該群組的管理員。</p> </td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用版面配置範本釘選頁面

1. 開始使用版面配置範本，如[建立和管理版面配置範本](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)中所述。
1. 在&#x200B;**頂端導覽區域**&#x200B;下，按一下&#x200B;**新增圖釘**。

1. 在出現的下拉式功能表中，執行下列任一項作業：

   * Select的功能涵蓋下列領域：

     * 行事曆
     * 儀表板
     * 文件
     * 目標
     * 首頁
     * 我的更新
     * 專案組合
     * 計劃
     * 專案
     * 報告
     * 請求
     * 資源分配
     * 情境
     * 團隊
     * 範本
     * 時程表
     * 使用者
     * 藍圖
     * 計畫
     * <span class="preview">自訂應用程式</span>

     >[!NOTE]
     >
     > <span class="preview">自訂應用程式必須個別建立，才能作為主功能表選項使用。 如需詳細資訊，請參閱[使用Adobe App Builder建立Workfront的自訂應用程式](/help/quicksilver/app-builder/app-builder.md)。</span>

     >[!IMPORTANT]
     >
     >若要檢視「目標」、「案例」和「規劃」區域，需要額外的授權。
     >
     >* 如需Workfront目標的相關資訊，請參閱[Adobe Workfront目標總覽](../../../workfront-goals/goal-management/wf-goals-overview.md)。
     >
     >* 如需Workfront Scenario Planner的相關資訊，請參閱[Scenario Planner概觀](../../../scenario-planner/scenario-planner-overview.md)。
     >
     >* 如需Workfront Planning的相關資訊，請參閱[開始使用Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md)。

   * 按一下&#x200B;**新增儀表板**。
     * 在&#x200B;**快速連結名稱**&#x200B;欄位中輸入描述性名稱。
     * Select控制面板型別，然後選擇控制面板。
     * 按一下&#x200B;**新增**。

1. 重複上一步驟以釘選任何其他頁面。

1. （可選）若要重新命名、重新排序和移除釘選頁面：

   1. 按一下圖釘列中的[更多]功能表圖示![[更多]圖示](assets/more-icon.png)，並選取[管理]圖釘&#x200B;**。**
   1. 在&#x200B;**管理釘選**&#x200B;方塊中，執行下列一或多個動作：

      * 按一下&#x200B;**編輯**&#x200B;圖示以重新命名釘選頁面。 輸入新名稱，然後按一下核取記號圖示以進行確認。
      * 以您所需的顯示順序拖放釘選頁面。
      * 按一下&#x200B;**刪除**&#x200B;圖示，從清單中移除釘選頁面。

1. 繼續自訂版面範本。 您可以隨時按一下&#x200B;**套用**&#x200B;以儲存進度。

   或

   如果您已完成自訂，請按一下&#x200B;**儲存並關閉**。
