---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: 編輯與建立風險型別
description: 您可以在計畫階段為專案新增風險，以在核准任何工作之前識別潛在障礙。 風險是可能導致專案無法按時完成或無法在預算內完成的事件。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: f929806f-9087-4b64-be4b-70bbceaaeab0
TQID: 'https://experienceleague.adobe.com/KwUrEyHt6dqTcmP3JrTObsfvkcjP9q7O6-msiBuZVP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '558'
ht-degree: 5%
---
# 編輯和建立風險類型

<!--Audited: 03/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

<!--remove preview and production references-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Adobe Workfront有許多預設風險型別，您可以在計畫階段與專案建立關聯，以在核准任何工作之前識別潛在障礙。

風險是可能導致專案無法按時完成或無法在預算內完成的事件。

除了預設風險型別之外，您還可以新增風險型別以反映組織中的需求。

您可以將風險型別與專案風險建立關聯，以識別專案可能遇到的風險型別。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 封裝</td> 
   <td><p>任何</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 授權</td> 
   <td><p>[!UICONTROL 標準]</p>
       <p>[!UICONTROL 計畫]</p></td>
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td>[!UICONTROL 系統管理員]</td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 風險型別

風險型別是可用於風險的標籤，可將其分類以用於報表用途。

作為[!DNL Workfront]管理員，您可以在&#x200B;[!UICONTROL **設定**]&#x200B;區域中建立[!UICONTROL 風險型別]。

設定風險型別後，這些風險型別對您的系統通用。

所有專案擁有者都可針對其專案使用相同的風險型別。

## 編輯和建立風險類型

某些風險型別預設已在[!DNL Workfront]中。


您可以執行下列操作來增加Workfront執行個體中的風險型別數量：

* [編輯現有的風險型別](#edit-existing-risk-types)
* [建立風險型別](#create-risk-types)

### 編輯現有的風險型別 {#edit-existing-risk-types}

{{step-1-to-setup}}

1. 按一下&#x200B;**[!UICONTROL 風險型別]**。
1. Select您要編輯的風險型別。
1. 按一下清單底部藍色列上的&#x200B;**[!UICONTROL 編輯]**&#x200B;圖示。

   [!UICONTROL **編輯風險型別**]&#x200B;方塊開啟。

   ![編輯風險型別方塊](assets/edit-risk-type-box.png)

   >[!TIP]
   >
   >當您連按兩下風險型別清單中風險型別的「名稱」或「摘要」時，可以內嵌編輯風險型別資訊。

1. （選擇性）變更風險型別的名稱和說明。

   **[!UICONTROL Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**&#x200B;欄位有50個字元的字元限制。

1. 按一下&#x200B;**[!UICONTROL 儲存變更]。**

1. （選擇性）若要刪除風險型別，請在清單中選取它，然後按一下&#x200B;[!UICONTROL **刪除**]&#x200B;圖示，再按一下&#x200B;[!UICONTROL **是，刪除**]。 風險型別已刪除，且無法復原。

1. （選擇性）若要匯出風險型別清單，請按一下[匯出]。[!UICONTROL **&#x200B;**] 您可以匯出為下列檔案型別：

* Excel (xlsx)
* CSV

  <!--
      * PDF
      * Excel
      * Tab Delimited
    -->


  <!--
    PM confirmed that these lists should be the same: https://workfront.slack.com/archives/C05DPT67BD3/p1788465805975249?thread_ts=1788436678.273019&cid=C05DPT67BD3 
      <div class="preview">
      * In the Preview environment: 
        * CSV
        * XLSX 
      </div>
    -->

<!--
  >[!TIP]
  >
  >In the Production environment, you can first select a limited number of risk types, and then export them for a smaller list.
  ><span class="preview">This capability has been removed from the Preview environment.</span> 
-->

<!--
not sure if this should be logged as a bug because it's not working with the new Gtable list in Preview??
-->

### 建立風險型別 {#create-risk-types}

除了預設風險型別外，您還可以建立風險型別。

{{step-1-to-setup}}

1. 按一下&#x200B;**[!UICONTROL 風險型別]**。

1. 按一下&#x200B;**[!UICONTROL 新增風險型別]**&#x200B;以開啟&#x200B;[!UICONTROL **新增風險型別**]&#x200B;方塊

   或

   按一下風險型別清單底部的&#x200B;[!UICONTROL **新列**]，以內嵌新增風險型別。

   ![新風險型別方塊](assets/new-risk-type-box.png)

1. （視條件而定）如果您開啟&#x200B;**新風險型別**&#x200B;方塊，請為風險型別新增&#x200B;**[!UICONTROL 名稱]** （必要）和&#x200B;**[!UICONTROL 描述]** （選用）。

   **[!UICONTROL Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**&#x200B;欄位有50個字元的字元限制。

1. 按一下&#x200B;**[!UICONTROL 建立風險型別]**，

   或者，如果您使用內嵌編輯來新增風險型別，請在完成時按一下&#x200B;**[!UICONTROL Enter]**。

   >[!TIP]
   >
   >若要編輯自訂風險型別，請參閱本文章的[[!UICONTROL 編輯現有]風險型別](#edit-existing-risk-types)小節。

## 在專案上附加風險與風險型別

您可以使用風險型別來標示新增至專案的風險。

如需如何新增風險至專案的詳細資訊，請參閱[在專案上建立與編輯風險](../../../manage-work/projects/define-a-business-case/create-edit-risks-on-projects.md)。
