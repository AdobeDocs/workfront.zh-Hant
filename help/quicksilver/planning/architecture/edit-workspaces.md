---
title: 編輯工作區
description: 您可以編輯現有工作區的資訊，例如重新命名。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 0%
---
# 編輯工作區


<span class="preview">此頁面上的資訊是指尚未普遍提供的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>



{{planning-important-intro}}

在Adobe Workfront Planning中，工作區是團隊規劃工作的集中位置。

工作區是團隊使用的記錄型別集合，代表團隊的工作生命週期。 您可以在Adobe Workfront Planning中完全自訂工作區。

如需有關建立工作區的資訊，請參閱[建立工作區](/help/quicksilver/planning/architecture/create-workspaces.md)。

您對工作區所做的所有變更，對至少擁有工作區檢視許可權的所有使用者都是可見的。

您可以透過下列方式編輯工作區：

* 手動。

  本文介紹如何手動編輯工作區。

* 使用AI支援的Planning Designer。 此功能目前僅在有限的Beta程式中提供。

  如需詳細資訊，請參閱[開始使用Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md)。

## 存取權要求

+++ 展開以檢視本文中功能的存取需求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront 封裝</p></td> 
   <td> 
<ul> 
<li><p>具有Planning套件的任何Workfront或工作流程</p></li>
或
<li><p>以獨立產品形式購買時的任何Planning套件</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p>規劃標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>   <p>管理工作區的許可權</p>  
   <p>系統管理員擁有所有工作區的許可權，包括他們未建立的工作區</p>  </td> 
  </tr>  
</tbody> 
</table>

如需Workfront存取需求的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++   

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## 編輯工作區

{{step1-to-planning}}

1. （視條件而定）如果您是Workfront管理員，請按一下下列其中一項：

   * **我所在的工作區**&#x200B;存取您建立的工作區
   * **所有工作區**，以存取與您共用的工作區或您建立的工作區

   >[!NOTE]
   >
   >您無法在&#x200B;**範例工作區**&#x200B;索引標籤上編輯工作區。 我們建議使用多工作區範本套件來建立類似於「範例工作區」索引標籤上的工作區，並編輯您自己的工作區。 如需詳細資訊，請參閱[建立工作區](/help/quicksilver/planning/architecture/create-workspaces.md)。
1. （選擇性）按一下「**全部顯示**」以顯示其他工作區。 **顯示全部**&#x200B;連結只有在您有兩列以上的工作區卡片時才會顯示。
1. （選用） ClicK **顯示較少**&#x200B;以限制熒幕上顯示的工作區數目。
1. <span class="preview"> （選擇性和條件性）在&#x200B;**工作區**&#x200B;索引標籤上，將滑鼠游標停留在工作區卡片上，按一下&#x200B;**更多**&#x200B;功能表，然後按一下&#x200B;**釘選**。</span>

   <span class="preview">工作區已釘選在索引標籤頂端。 所有其他工作區會依字母順序顯示於固定工作區之後。</span>

1. <span class="preview"> （選擇性和條件性）按一下釘選工作區上的&#x200B;**釘選**&#x200B;圖示![](assets/pin-icon.png)或&#x200B;**更多**&#x200B;功能表，然後&#x200B;**取消釘選**&#x200B;以從索引標籤頂端的釘選工作區區域移除工作區。</span>

1. 若要編輯工作區，請執行下列任一項作業：

   * 將滑鼠停留在工作區卡片上，然後按一下卡片右上角的&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)
     或
   * 按一下[工作區]頁面右上角的&#x200B;**搜尋**&#x200B;圖示![搜尋圖示](assets/search-icon.png)，依名稱搜尋工作區，然後按一下工作區卡片以開啟工作區，再按一下工作區名稱右側的&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)。

   >[!TIP]
   >
   >您可以使用下列鍵盤組合，從任何Workfront Planning頁面開啟全域搜尋方塊並搜尋工作區：
   >
   >* Windows版CTRL+K
   >* 適用於Mac的⌘+K
   >
   >![全域搜尋方塊](assets/global-search-box.png)

1. 按一下&#x200B;**編輯**。

   會顯示&#x200B;**編輯工作區**&#x200B;方塊。

   ![編輯工作區方塊](assets/edit-workspace-box.png)

1. 在&#x200B;**編輯工作區**&#x200B;方塊中更新下列資訊：

   * 新增工作區的名稱。<!--did they add a label for this field?-->
   * **描述**：新增工作區的相關資訊。
   * Select為與工作區建立關聯的圖示。

1. 按一下&#x200B;**儲存**&#x200B;以關閉[編輯工作區]方塊並套用您的變更。

1. （可選）若要新增工作區區段，請執行下列任一項作業：

   * 按一下工作區底部的&#x200B;**新增區段**。
   * 將游標暫留在區段名稱上，然後按一下&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)，然後按一下&#x200B;**新增區段以上**&#x200B;或&#x200B;**新增區段以下**。

1. （可選）若要變更區段位置，請執行下列任一項作業：

   * 將滑鼠停留在區段名稱上，然後按一下&#x200B;**抓取**&#x200B;圖示![抓取圖示](assets/grab-icon.png)，然後將它拖放到正確的位置。
   * 將游標暫留在區段名稱上，然後按一下&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)，然後按一下&#x200B;**上移**&#x200B;或&#x200B;**下移**。 區段在工作區中向上或向下移動。

1. （可選）若要刪除工作區區段，請執行下列動作：

   1. 將游標暫留在區段名稱上，然後按一下&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)，然後按一下&#x200B;**刪除**。<!--add screen shot when UI is final?-->
   1. Select新區段以將所有記錄型別移動至該區段，然後按一下&#x200B;**刪除**。<!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      所有記錄型別都會移至選取區段，而區段會被刪除。

1. （選擇性）按一下&#x200B;**新增記錄型別**&#x200B;以將記錄型別新增至工作區。

   如需詳細資訊，請參閱[建立記錄型別](/help/quicksilver/planning/architecture/create-record-types.md)。

1. （選擇性）將滑鼠停留在記錄型別卡片上，按一下右上角的&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**編輯**&#x200B;以修改記錄型別的外觀。

   如需詳細資訊，請參閱[編輯記錄型別](/help/quicksilver/planning/architecture/edit-record-types.md)。

1. （選擇性）將滑鼠停留在記錄型別卡片上，按一下右上角的&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**刪除**&#x200B;以刪除記錄型別。

   如需詳細資訊，請參閱[刪除記錄型別](/help/quicksilver/planning/architecture/delete-record-types.md)。

1. （可選）按一下記錄型別卡片以將其拖放到新位置。 您可以將記錄型別從一個工作區區段拖放至另一個工作區區段。

   ![在工作區中拖放記錄型別](assets/drag-and-drop-record-types-in-a-workspace.png)

1. （選擇性）按一下工作區右上角的&#x200B;**共用**，與他人共用工作區。

   如需詳細資訊，請參閱[共用工作區](/help/quicksilver/planning/access/share-workspaces.md)。
