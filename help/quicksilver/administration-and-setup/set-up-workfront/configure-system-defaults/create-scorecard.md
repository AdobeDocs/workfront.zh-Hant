---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: 建立計分卡
description: 計分卡可測量專案與專案組合先前建立之條件的符合程度。 計分卡通常可反映組織的使命、價值和策略目標。Portfolio經理通常會定義計分卡問題和答案，以確保它們在專案優先順序設定和選擇期間具有意義和價值。 [!DNL Adobe Workfront]管理員會根據投資組合經理的建議來建置計分卡。
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 89c9b450-72a6-4b72-98d1-22956696543a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Moddac2gKcXbmssSrzrMMcxuj-7al8Md76Vkjw-CSoY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 2%
---
# 建立計分卡

<!--Audited: 11/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->


<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>



計分卡可測量專案與專案組合先前建立之條件的符合程度。 計分卡通常可反映組織的使命、價值和策略目標。

作為投資組合經理，您可以定義計分卡問題和答案，以確保它們在專案優先順序化和選擇期間具有意義和價值。

作為[!DNL Adobe Workfront]管理員，您可以根據投資組合經理的建議建立計分卡。

為計分卡選擇的問題和答案必須可量化，以便提供可比較不同專案的對齊值。

您可以透過下列方式建立計分卡：

* 從頭開始
* 透過複製現有的一個

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront套件</td> 
   <td><p>Workfront或工作流程Prime或更高版本</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td><p>標準</p> <p>規劃</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td>您必須是Workfront管理員。 </td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 從頭開始建立計分卡

{{step-1-to-setup}}

1. 按一下&#x200B;**[!UICONTROL 計分卡]**，然後按一下&#x200B;**[!UICONTROL 新增計分卡]**。

   **新計分卡**&#x200B;方塊開啟。

   ![新計分卡方塊](assets/new-scorecard-350x173.png)

1. 指定&#x200B;**[!UICONTROL 計分卡名稱]**&#x200B;和&#x200B;**[!UICONTROL 描述]**。

   將計分卡與專案建立關聯時，會顯示名稱。 說明會顯示在計分卡清單中的計分卡名稱旁。

1. 按一下&#x200B;**[!UICONTROL 新增問題]**&#x200B;下拉式功能表，開啟[!UICONTROL 計分卡問題]區段，然後指定您問題的下列資訊：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Question]</td> 
      <td>輸入您要納入計分卡中的問題。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 點]</td> 
      <td>輸入此問題的最大可能分數。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 負點]</td> 
      <td>Select此選項表示[!DNL Workfront]應該從總可能點數中減去。 負分無法新增到計分卡的最大可能點數。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 顯示型別]</td> 
      <td>如果您想要在計分卡中顯示數值欄位，而使用者可在其中指定任何介於0到100之間的值，則Select <strong>[!UICONTROL Value(0-100)]</strong>。<p>或者，選取<strong>[!UICONTROL 下拉式清單]</strong>或<strong>[!UICONTROL 選項按鈕]</strong>，以建立使用者可使用該控制項指定的答案。 按一下<strong>[!UICONTROL 新增答案]</strong>，然後輸入此答案的<strong>[!UICONTROL 值]</strong> （以百分點為單位），以備回應完成。 如果您選擇100%，則會完全達到分配給此問題的點數。 如果您要指出此答案只包含分配給此問題的總點數的一部分，請選取較低的百分比值。 例如，如果您的問題值是10點，而您想要此答案攜帶其中5點，請為您的值選擇50%。</p>
      <p>如果您要指出此答案為預設答案，則Select <strong>[!UICONTROL 預設值]</strong>。</strong></p>
     </tr> 
    </tbody> 
   </table>

1. 按一下&#x200B;**[!UICONTROL 新增問題]**，依照相同步驟將更多問題和答案新增至您的計分卡。

   >[!NOTE]
   >
   >您可以依照正確順序拖放問題，重新排序計分卡中的問題。

1. 按一下「**[!UICONTROL 儲存]**」。

   這會建立計分卡，專案經理現在可以將其附加至其專案業務案例。


1. <span class="preview"> （選擇性）若要編輯計分卡，請在計分卡清單中選取計分卡，然後按一下清單底部的&#x200B;**編輯** ![編輯計分卡](assets/edit-scorecard-icon.png)。</span>

1. <span class="preview"> （選擇性）若要刪除計分卡，請在計分卡清單中選取該計分卡，然後按一下清單底部的&#x200B;**刪除** ![刪除計分卡](assets/delete-scorecard-icon.png)。</span>

## 複製現有計分卡

您可以複製並編輯現有的計分卡，藉此建立計分卡。

{{step-1-to-setup}}

1. 按一下左側面板中的&#x200B;**[!UICONTROL 計分卡]**。
1. 在清單中Select計分卡，然後按一下計分卡清單<span class="preview">頂端的&#x200B;**複製**&#x200B;或清單底部的&#x200B;**複製** ![複製計分卡圖示](assets/copy-scorecard-icon.png)</span>。

   **複製**&#x200B;計分卡方塊開啟。

   ![複製計分卡方塊](assets/copy-scorecard-box.png)

   >[!TIP]
   >
   >計分卡的名稱會顯示在方塊的標題中。

1. 指定下列資訊：

   * **計分卡**：更新計分卡的名稱。  依預設，名稱會根據下列格式自動更新：

     `Original scorecard name (Copy)`
   * **描述**：輸入計分卡的其他資訊。
1. 按一下「**儲存**」。

   這會建立新的計分卡，其資訊與原始計分卡相同。 專案經理現在可以將它附加至其專案業務案例中。
1. （可選）按一下[匯出&#x200B;**&#x200B;**]，然後選擇[2&rbrace;CSV **]或[4&rbrace;XLSX**]，將計分卡清單匯出至逗號分隔或Excel檔案。**&#x200B;**

## 將計分卡套用至專案

具有[!UICONTROL 管理]專案許可權的使用者可以在[!DNL Workfront]管理員建立計分卡後，將計分卡套用至專案。

計分卡會新增至專案，作為建立專案業務案例的一部分。 如需將計分卡新增至專案的詳細資訊，請參閱[將計分卡套用至專案並產生一致性分數](../../../manage-work/projects/define-a-business-case/apply-scorecard-to-project-to-generate-alignment-score.md)。

如需有關專案許可權的詳細資訊，請參閱[在 [!DNL Adobe Workfront]](../../../workfront-basics/grant-and-request-access-to-objects/share-a-project.md)中共用專案。


