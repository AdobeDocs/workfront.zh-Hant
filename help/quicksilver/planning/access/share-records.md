---
title: 共用記錄
description: 您可以使用「共用」按鈕共用記錄，以提升Adobe Workfront Planning中的協同合作。
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 9ffad1aa-3c96-40fa-9c62-7a3e00699f18
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NTytTWD-zq3PVhXn4n-GHinvQxna1wfnAXjaeYBgTEY'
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
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '2144'
ht-degree: 1%
---
<!--update metadata with real information at release-->

# 共用記錄


<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>\
<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>


{{planning-important-intro}}

您可以在Adobe Workfront Planning中調整人員對記錄型別中個別記錄的許可權。

您可以透過下列方式共用Adobe Workfront Planning記錄：

* 共用記錄的連結。

  如需詳細資訊，請參閱[使用連結](/help/quicksilver/planning/records/share-records.md)共用記錄。

* 透過共用工作區和記錄型別，與其他使用者共用工作區中的所有記錄。

  如需詳細資訊，請參閱下列文章：

  * [共用工作區](/help/quicksilver/planning/access/share-workspaces.md)

  * [共用記錄型別](/help/quicksilver/planning/access/share-record-types.md)

* 使用&#x200B;**共用**&#x200B;選項，共用個別記錄或大量共用多個記錄。

  本文說明如何使用&#x200B;**共用**&#x200B;選項與其他人共用記錄。

>[!IMPORTANT]
>
>* 有權存取工作區的使用者至少會自動取得對工作區中所有記錄的檢視許可權。
>* 共用檢視不會提供使用者記錄許可權。 只有共用工作區才能授予使用者記錄型別和記錄的許可權。
>
>如需在Workfront Planning中共用物件的一般資訊，另請參閱[在Adobe Workfront Planning中共用許可權概觀](/help/quicksilver/planning/access/sharing-permissions-overview.md)。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<!--
at GA, check that the Workfront plans article linked below has Planning info
-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront 封裝</p></td> 
   <td> 
<p>具有Planning套件的任何Workfront或工作流程</p> 
或
<p>任何Workfront Planning作為獨立產品套件</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>任何</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p>任何</p> 
<p><b>附註</b></p>
   <p>只有具有Planning Standard授權的人才能被授與記錄的管理許可權。 所有其他授權只能具有「檢視」許可權，而且這些授權的「管理」選項會變暗。</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>  
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>  <p>管理工作區、記錄型別和記錄的許可權</p>  
   <p><b>重要</b></p>
   <p>只有對工作區具有管理許可權的使用者才能共用記錄</p></td> 
  </tr>
</tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 共用記錄時的注意事項

<!--
maybe use the Share record types as example here and touch on the same points: help/quicksilver/planning/access/share-record-types.md; in addition to using Lilit's information
-->

<!--checking on the below with Lilit-->

* 您可以與下列實體共用記錄：人員、群組、團隊、公司或職務角色。
* 下列限制存在：

  * 您無法一次共用超過100筆記錄。
  * 您無法與超過100個實體共用記錄。
* 如果您限制記錄的許可權，則使用者不會再在顯示該記錄的系統中的任何位置檢視該記錄及其查閱欄位的值。
* Workfront會檢查最多5筆記錄深層連線的記錄許可權，確保使用者只會看到與他們共用的記錄。
* 您可以授予記錄的下列許可權層級：

  * 檢視
  * 管理
* 當您與使用者共用工作區和記錄型別時，預設情況下，他們也會收到工作區中記錄的相同許可權。
當使用者擁有工作區或記錄型別的貢獻許可權時，他們將獲得該記錄型別的記錄的管理許可權。
* 當您從工作區中移除實體時，所有共用許可權都會從記錄型別及其中的所有記錄中移除。
* 您無法與沒有工作區或記錄型別許可權的使用者共用記錄。

  如果您與不在工作區中的人員共用記錄，系統會自動將他們新增至工作區。
* 當有人和使用者共用記錄的連結，而使用者未授予檢視記錄的許可權時，他們可以請求檢視記錄的許可權。 如果使用者是記錄所在工作區的成員，則請求會轉至記錄所有者。 如果使用者不是記錄所在工作區的成員，則其許可權請求會傳送給工作區管理員。
* 使用者在記錄的許可權變更時（不僅是在首次與他們共用記錄時），會收到電子郵件和應用程式內通知。
* 使用者對記錄的存取權取決於以下3個設定的組合：

  * 其許可權繼承自記錄型別和工作區
  * 在記錄共用方塊中個別新增許可權
  * 工作區中的&#x200B;**每個人都可以檢視** （預設為選取）設定，讓工作區的每個人都可以檢視記錄

    或

    <span class="preview">只有受邀者才能存取&#x200B;**，這允許限制特定人員對記錄的存取。**&#x200B;使用者必須在工作區中才能受邀共用記錄。 </span>

* 當您與使用者共用記錄時，預設會以與記錄型別相同的許可權新增使用者。

  例如：

  * 如果他們擁有記錄型別的檢視許可權，他們將獲得記錄的檢視許可權
  * 如果他們擁有記錄型別的「貢獻」或「管理」許可權，他們將獲得記錄的「管理」許可權

* 當使用者具有工作區的「管理」或「貢獻」許可權以及記錄型別，並且您將其新增到記錄許可權時，檢視許可權將暗顯。 他們保留對記錄的相同許可權，就像對記錄型別一樣，並且您不能授予他們較低的記錄許可權。

* 您可以停用單一記錄的繼承許可權，在此情況下，您可以為選取的使用者授予個別記錄的許可權，或者如果他們屬於工作區，則可獲得許可權，因為&#x200B;**工作區中的所有人都可以檢視**&#x200B;選項。

* 如果同一個使用者套用多個共用許可權，這些使用者會收到這些許可權的最高層級。

  例如，如果記錄與具有檢視許可權的使用者共用，並且其群組具有管理存取權，則他們會獲得該記錄的管理許可權。

* 如果所連線記錄的公式欄位或查閱欄位是以您沒有許可權的記錄欄位為基礎的，您將看到正確的計算，其中哪些是您無法以其他方式存取的記錄因素。

* 當使用者沒有記錄許可權時，也會發生以下情況：

  * <span class="preview">如果記錄的許可權繼承已關閉，且設定&#x200B;**只有受邀者可以存取**&#x200B;已選取，而且使用者並未個別新增，則他們無存取權。</span>
  * 在連線欄位中，受限制的記錄不會出現在選擇器中，並且只列出使用者可以檢視的記錄。
  * 如果其他人已連線受限制的記錄，則使用者看不到該記錄。 按一下欄位會顯示一個圖示，內含已連線受限制專案的訊息。
  * 使用受限制記錄的篩選器顯示「受限制記錄」而非其名稱。
  * 依連線欄位分組會在群組標頭中顯示「受限記錄」。

  <!--
   Not possible: 
   * As a workspace manager, you can share a record with a user that does not have permissions to the record type or the workspace. In this case, there is a warning next to the added entity notifying you that they don't have access to the workspace or the record type.  You can continue adding the user to the record which will also add them to the record type and workspace, or cancel the sharing.
   -->

  <!--
   ensure this is this way, because in devtest the warning only shows record type, but logged a bug to add "workspace" to the warning too
   -->

<!--
Lilit is checking on this, it is not working correctly
-->

<!--
   check on this: I cannot disable inherited permissions when this setting is ON and this documented in a TIP below: When they have View permissions to the workspace or the record type, they retain View permissions to the records. You can grant them Manage permissions to the record by disabling Inherited permissions and selecting the Only invited people can access setting.
   -->

<!-- 
   not sure what this means, confusing, hiding for now: * If you don't have permissions to add people to the workspace, you will only see and add users, teams, groups, roles, and companies that are already added to the workspace. You cannot add any other entity that is not already part of the workspace.
   -->

<!--
   Too granular??
   If the inheritance has not been disabled, the user gets the maximum of inherited+individual+wildcard access 
   If the inherited permissions are disabled, the user gets the maximum of wildcard+individual permissions 
   -->

<!--
   not sure if any of the Share record types points might match here - ask Lilit??
   -->

## 共用記錄

身為工作區管理員，您可以調整個別記錄的許可權。

{{step1-to-planning}}

1. 開啟工作區，然後開啟要共用其記錄的記錄型別。

1. 執行下列其中一項：

   * 在資料表檢視中，暫留在記錄名稱上，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**共用**。
   * 從表格檢視中，選取一或多個記錄，然後按一下清單底部藍色工具列上的&#x200B;**共用**。
   * 從任何檢視中，按一下記錄名稱，然後按一下記錄詳細資訊頁面右上角的&#x200B;**共用**。

   **共用**&#x200B;方塊開啟。

   ![具有繼承許可權的記錄在](assets/permissions-for-records-with-inherited-permissions-on.png)上的許可權

   >[!WARNING]
   >
   >您無法與新增至不同工作區的記錄共用許可權。 當您大量共用記錄時，必須在相同的工作區中建立所有記錄。

1. （選擇性和條件性）在生產環境中，預設會選取&#x200B;**工作區中的每個人都可以檢視**&#x200B;選項。  對工作區和記錄型別具有&#x200B;**檢視**&#x200B;或更高許可權的所有使用者都擁有對記錄的相同許可權。 您無法限制所有具有工作區存取許可權的使用者之許可權。
1. <span class="preview"> （選擇性和條件性）在預覽環境中，展開&#x200B;**工作區中的每個人都可以檢視**&#x200B;下拉式功能表（預設為選取），並選取&#x200B;**只有受邀人員可以存取**，然後在&#x200B;**授予此記錄的存取權**&#x200B;方塊中新增人員、團隊、角色、群組或公司的名稱，並指定存取層級。 </span>
   <span class="preview">根據預設，工作區中沒有人可以存取記錄，只有您在此指定的人員才能存取記錄。 </span>
   <span class="preview">與共用記錄的使用者必須擁有工作區和記錄型別的許可權。</span>

1. （可選）按一下「**繼承自**&#x200B;的許可權」選項下的使用者頭像，以檢視從工作區繼承許可權的使用者、團隊、群組、公司或工作角色。<!--logged bug to move "Permissions" to lowercase-->

   當您展開繼承的許可權時，會顯示使用者對記錄型別的許可權。

   >[!TIP]
   >
   >您無法從繼承的許可權清單中移除個別實體。 列出來自團隊、群組、公司或工作角色的使用者，而不是與他們共用工作區和記錄型別時他們關聯的實體。

1. （選擇性和條件性）如果您想要與特定實體共用記錄，並授予他們不同於工作區現有記錄型別的不同存取權，請執行以下操作：

   1. 從&#x200B;**繼承許可權**&#x200B;中取消選取&#x200B;**開啟**&#x200B;選項。 預設會選取此選項。

      選項變更為&#x200B;**已關閉**。

      >[!TIP]
      >
      >Workspace管理員和記錄建立者仍擁有記錄型別和記錄的管理許可權。

      <!-- 
      This is no longer possible for a record: 
      (Optional) Select **Only invited people can access** from the **Who has access** area. You must indicate individual users, groups, teams, or companies to share the records with. 
      >[!TIP]
      >
      >You cannot disable or enable Inherited permissions when this setting is selected.
      -->

   1. 在&#x200B;**授予此記錄的存取權**&#x200B;欄位中，新增您要授予不同於工作區或記錄型別之許可權等級的使用者、團隊、群組、公司或工作角色。

      當您和使用者共用記錄時，他們的主要工作角色和電子郵件也會顯示在欄位中。 您必須為存取層級中的Users物件啟用[檢視連絡人資訊]設定，才能檢視使用者的電子郵件。

   1. 選擇下列其中一個許可權層級：

      * 檢視
      * 管理

      >[!IMPORTANT]
      >
      >* 如果使用者擁有工作區和記錄型別的「貢獻」或「管理」許可權，您可以授予他們記錄的「管理」許可權。 檢視許可權會變暗。
      >* 如果使用者擁有記錄型別的Contribute或更高許可權，則您無法授予他們較低許可權存取記錄。
      >如需詳細資訊，請參閱[在Adobe Workfront Planning中共用許可權的總覽](/help/quicksilver/planning/access/sharing-permissions-overview.md)。
      >* 您無法向不在工作區中的使用者授予許可權。 無權存取工作區和記錄型別的使用者無法存取任何記錄。
      >* 您必須擁有記錄的管理許可權才能與他人共用記錄。

   <!--   
   Not possible:
   1. To give users who do not have permissions to the workspace access to view a record, in the **Grant access to this view** field, start typing the name of a user, a group, team, company, or job role, then click it when it displays in the list. 
      The entity you selected is added to the record and also to the record type and the workspace with **View** permissions. 
      System administrators always receive Manage permissions to records shared with them, and there is an indication that a user is a System administrator.
   -->

1. （選擇性）按一下&#x200B;**複製連結**&#x200B;以將記錄的連結複製到剪貼簿，並與他人共用。 該連結將開啟記錄的詳細資訊頁面。
1. 按一下「**儲存**」。

   記錄現在已與其他使用者共用。

   您共用記錄的使用者會收到有關已獲得記錄許可權的應用程式內通知和電子郵件通知。

   <!--
   not possible anymore: 
   * The record
   * The record type, if they never had permissions before
   * The workspace, if they had not had permissions to the workspace before the record was shared with them.
   -->

   如需詳細資訊，請參閱[Adobe Workfront規劃通知：文章索引](/help/quicksilver/planning/notifications/notifications-information.md)。


1. （選用）將複製的連結與其他人共用。

   收到連結的使用者必須是作用中使用者，並登入Workfront，才能存取記錄型別頁面並在選取的檢視中顯示該頁面。

   使用者必須具有記錄型別的許可權才能檢視該記錄型別。

   如需詳細資訊，另請參閱[使用連結](/help/quicksilver/planning/records/share-records.md)共用記錄。


## 移除記錄的許可權

您可以從記錄中移除使用者的許可權。 但他們將保留工作區的至少檢視許可權，這也會授予他們記錄型別的至少檢視許可權。

如果您希望他們沒有工作區中記錄型別或記錄的許可權，則必須從工作區中移除其存取權。

您無法從繼承的許可權中移除使用者。

### 從一筆記錄中移除使用者的許可權

{{step1-to-planning}}

1. 開啟您要停止共用其記錄的工作區，然後按一下記錄型別卡。 這會開啟記錄型別頁面。
1. 執行下列其中一項：

   * 在資料表檢視中，暫留在記錄名稱上，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**共用**。
   * 從表格檢視中選取一個記錄，然後按一下清單底部藍色工具列上的&#x200B;**共用**。

     您必須選取在相同工作區中建立的記錄。
   * 從任何檢視中，按一下記錄名稱，然後按一下記錄詳細資訊頁面右上角的&#x200B;**共用**。

   **共用**&#x200B;方塊開啟。
1. 尋找您要移除其許可權的使用者、群組、團隊、公司或工作角色，展開其名稱右側的許可權下拉式功能表，然後按一下&#x200B;**移除**。

   ![移除記錄許可權](assets/remove-option-on-record-sharing-drop-down.png)

1. 按一下「**儲存**」。

   人員不再具有指定的記錄許可權。 但是，他們仍擁有記錄型別和工作區的許可權，除非您也將他們從這些許可權中移除。

   對於已從存取記錄中移除的使用者，不會通知他們不再擁有這些許可權。

<!--   

<div class="preview">

### Remove users' record permissions in bulk

{{step1-to-planning}}

1. Open the workspace whose records you want to stop sharing, then click a record type card. This opens the record type page.
1. From the table view, click to select the records you want to remove permissions for, then click **Share** in the blue bar at the bottom of the view. 

   The **Share** box opens.
1. Add the name of a user, group, team, company, or job role whose permissions you want to remove, then expand the permissions drop-down menu to the right of their name, and click **Cancel past sharing**. 

   ![Remove record permissions in bulk](assets/remove-record-permissions-in-bulk.png)

   (********************check the ui text above - sent changes to team******************)

1. Click **Save**.

   People no longer have the indicated permissions to the records. However, they they still have permissions to the record type and the workspace, unless you also remove them from those permissions. 
   
   There is no notification for the users that have been removed from accessing the records that they no longer have these permissions.

</div>

-->