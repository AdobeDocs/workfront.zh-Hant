---
title: 共用檢視
description: 您可以與其他人共用檢視，以確保在使用Adobe Workfront Planning時共同作業。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 673dd888-3135-48b0-8198-c8d6d6706ddf
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/PTCSU18oqb-nFiNWaJB57FgtBkNOpeN5yuLP3Rrp-08'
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
source-git-commit: 1add3649a83f64ef1063cba437d9a7cfc3c4657d
workflow-type: tm+mt
source-wordcount: '2016'
ht-degree: 1%
---
# 共用檢視

<!--
there are several mentions on how to share public links for global record types in secondary workspaces in this articel; you have to update all of these mentions when something changes
-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

您可以在Adobe Workfront Planning中處理記錄時，與其他人共用檢視以確保共同作業。

>[!IMPORTANT]
>
>* 授予工作區許可權不會授予其他使用者記錄型別頁面上檢視的許可權。 您必須授予記錄型別頁面中個別檢視的許可權，才能與其他使用者共用檢視。
>
>* 授予檢視的許可權不會變更檢視記錄的許可權。 記錄許可權是透過共用工作區所授與。
>
>* 當您共用檢視時，您會授予其他人存取檢視所有元素的許可權。 例如，當您將檢視的管理許可權授予他們時，他們可以修改分組、篩選、排序或長條圖外觀。


<!--
This article describes how you can share a view with others. For information about requesting, granting, or denying permissions to a view, see [Request permissions to a view or a workspace](/help/quicksilver/planning/access/request-permissions.md).
-->

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<!--at GA, check that the Workfront plans article linked below has Planning info-->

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
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>  <p>管理檢視的許可權</p> 
   <p><b>重要</b></p> 
   <p>只有具有工作區管理許可權的使用者才能公開共用檢視。</p></td> 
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
<p>Your organization must be onboarded to the Adobe Unified Experience for users to be able to request and grant permissions to a view from a permission request. </p>
<p>Users must be added to the Adobe Admin Console in order to gain permissions to Workfront Planning views.</p>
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
   <td>  <p>Manage permissions to a view</p>  
   <p>Only users with Manage permissions to a workspace can share a view publicly.</p></td> 
  </tr> 

</tbody> 
</table>
-->

## 共用檢視時的注意事項

* 您可以透過下列方式共用檢視：

  * 內部，具有Workfront使用者、群組、團隊、公司和職位角色
  * 公開，與Workfront以外的使用者一起
  * 複製並共用檢視的連結
  * 將其匯出為Excel或CSV檔案。 您只能將表格檢視匯出至檔案。 如需詳細資訊，請參閱[管理資料表檢視](/help/quicksilver/planning/views/manage-the-table-view.md)。

* 如需在Workfront Planning中共用物件的一般資訊，另請參閱[在Adobe Workfront Planning中共用許可權概觀](/help/quicksilver/planning/access/sharing-permissions-overview.md)。
* 您可以將檢視或管理許可權授予內部Workfront使用者。

* 具有管理許可權的使用者可以修改檢視設定、共用、複製或刪除它。

* 您可以透過公開連結與組織外部的人員共用檢視。

* 當您公開共用檢視時，公司以外的任何人只要在到期日所指示的限定時間內都可以存取連結。 不需要登入即可檢視共用檢視。

  >[!NOTE]
  >
  >您無法在次要工作區中，透過全域記錄型別公開共用檢視。 如需詳細資訊，請參閱[從另一個工作區新增現有記錄型別](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md)。


* 您組織外有權存取檢視的人員無法在檢視中建立其他檢視、編輯共用檢視，或新增、刪除或編輯記錄資訊。

## 與內部檢視共用許可權

您可以在Workfront Planning中將您建立的檢視或您擁有管理許可權的檢視與使用者、群組、團隊、公司和職位角色共用。

>[!NOTE]
>
>系統管理員無法檢視或共用他們未自行建立的檢視。 他們只能存取或共用與他們共用的檢視。
>
>系統管理員只能擁有檢視的管理許可權。

{{step1-to-planning}}

1. 開啟您要共用其檢視的工作區，然後按一下記錄型別卡片。

   這會開啟記錄型別頁面。

1. 從檢視的標籤中，執行下列任一項作業：

   * 按一下檢視的索引標籤，將滑鼠停留在下拉式功能表中的檢視上，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**共用**。

     檢視的其他![功能表](assets/more-menu-for-views-expanded-with-share-option.png)

   * 按一下熒幕右上角的&#x200B;**共用**，然後&#x200B;**共用目前的檢視**。

     ![含有記錄型別和檢視共用選項的[共用]按鈕](assets/share-button-with-record-type-and-view-sharing-options.png)

   **共用檢視**&#x200B;方塊開啟，預設應該選取&#x200B;**內部共用**&#x200B;標籤。

1. （選擇性）在&#x200B;**擁有存取權**&#x200B;區域中，從下列選項中選取：

   * **只有受邀人員才能存取**：您必須指定要與其共用檢視的使用者、群組、團隊、公司或工作角色。 這是預設選項。

   >[!NOTE]
   >
   >* 除了團隊、群組、公司和職務角色之外，您只能與已新增至Adobe Admin Console的使用者共用。 您無法新增僅限Workfront的使用者。 如需詳細資訊，請參閱[在Adobe Admin Console中管理使用者](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md)。
   >
   >* 當您和使用者共用檢視時，他們的主要工作角色和電子郵件也會顯示在欄位中。 您必須在存取層級中為使用者物件啟用「檢視連絡人資訊」設定，才能檢視使用者的電子郵件。

   * **工作區中的所有人都可以檢視**：所有對工作區具有「檢視」或更高許可權的使用者都可以存取檢視。

1. 在&#x200B;**授與此檢視的存取權**&#x200B;欄位中，開始輸入使用者、群組、團隊、公司或工作角色的名稱，然後當它顯示在清單中時按一下它。

   ![與群組共用檢視](assets/sharing-a-view-ui-with-groups.png)

1. （選擇性）當您與群組、團隊、角色或公司共用時，將滑鼠指標暫留在實體的名稱上，然後按一下向右的箭頭，以展開正在接收許可權的使用者清單。

   ![與團隊共用檢視](assets/share-view-with-team-expanding-arrow-highlighted.png)

1. 從下拉式選單中選取Select的下列其中一個許可權層級：
   * 檢視
   * 管理

     如需許可權層級，以及使用者可針對每個層級執行的動作的相關資訊，請參閱[在Adobe Workfront Planning中共用許可權的總覽](/help/quicksilver/planning/access/sharing-permissions-overview.md)。

     系統管理員一律會獲得與其共用檢視的管理許可權。

1. 按一下「**儲存**」。

   您共用檢視的使用者會同時收到應用程式內和電子郵件通知，告知其擁有檢視的許可權。<!--<span class="preview">Shared views display in users' **Shared views** section. </span>-->

1. 與他人共用複製的連結。 收到連結的使用者必須是作用中使用者，並登入Workfront，才能存取記錄型別頁面並在選取的檢視中顯示該頁面。

1. （可選）將滑鼠懸停在檢視名稱上，即可瞭解檢視擁有者的名稱，以及檢視是私人共用還是公開共用。

   存在下列標籤：

   * **公用**：檢視已公開共用。 如需詳細資訊，請參閱本文章的[共用公開檢視的許可權](#share-permissions-to-a-view-publicly)一節。
   * **由您擁有**：檢視是由您建立的。
   * **與您共用**：檢視是由其他人建立並與您共用。 也會顯示擁有者的名稱。
   * **私人**：您已建立檢視，或其他人已建立檢視，但並未公開共用。

   ![私人共用檢視暫留在標籤](assets/privately-shared-view-hover-over-label.png)上

## 共用許可權以公開檢視

您可以將建立的檢視或您擁有管理許可權的檢視共用給沒有Workfront授權以及可能屬於您組織外部的人員。

您無法在其次要工作區中，從全域記錄型別公開共用檢視。

>[!IMPORTANT]
>
>只有具有工作區管理許可權的使用者才能公開共用工作區的檢視。


若要在Workfront Planning中公開共用檢視：

{{step1-to-planning}}

1. 開啟您要共用其檢視的工作區，然後按一下記錄型別卡片。

   這會開啟記錄型別頁面。

1. 在檢視標籤中，執行下列任一項作業：

   * 暫留在您要共用的檢視表名稱上，然後按一下檢視表名稱右邊的&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**共用**。

   ![更多以共用選項展開的檢視功能表](assets/more-menu-for-views-expanded-with-share-option.png)
   * 按一下「**共用**」>「**共用目前的檢視**」

   **共用檢視**&#x200B;方塊開啟。

1. 按一下&#x200B;**公用共用**。

   ![檢視的公開共用標籤](assets/public-sharing-tab-for-views.png)

1. 啟用&#x200B;**建立公用連結**&#x200B;設定。

   連結隨即變為可用。 此為公開連結。 共用時，擁有連結的任何人，包括組織外部的人員，都可以存取記錄型別頁面，並檢視頁面上的記錄和欄位。

   >[!TIP]
   >
   >已在其次要工作區中移除全域記錄型別的&#x200B;**公用共用**&#x200B;索引標籤。


1. 按一下&#x200B;**複製連結**&#x200B;圖示![複製連結檢視](assets/copy-link-view.png)，將連結複製到剪貼簿。

1. 手動輸入日期，或使用&#x200B;**連結到期日**&#x200B;欄位中的行事曆來選取公開連結的到期日。 在選取的日期之後將無法存取記錄頁面檢視。

1. 按一下「**儲存**」。

1. （可選）將滑鼠懸停在檢視清單中的檢視名稱上，並注意該檢視表示它現在已公開共用。

   ![公開共用檢視暫留在標籤](assets/publicly-shared-view-hover-over-label.png)上

1. （可選）將您複製的連結貼到電子郵件、聊天訊息、檔案，或貼到Workfront註解中，以便與其他人共用。

   當其他人開啟公開檢視時，他們會在標題中看到有關檢視的下列資訊：

   * 檢視名稱和圖示。 圖示會指出檢視的型別：表格、時間表或行事曆。
   * 檢視顯示的記錄型別名稱

## 複製檢視的連結

您可以將檢視的連結複製到剪貼簿，並將連結加入其他應用程式中或與其他人共用。

若要複製公開共用檢視的連結，請參閱本文中的[共用公開檢視的許可權](#share-permissions-to-a-view-publicly)一節。

本節說明如何在內部共用檢視。

>[!IMPORTANT]
>
>首先，您必須先與使用者共用檢視，然後再共用檢視的連結，使用者才能檢視檢視。


{{step1-to-planning}}

1. 開啟您要複製並共用連結之檢視的工作區，然後按一下記錄型別卡片。

   這會開啟記錄型別頁面。

1. 在檢視的標籤中，執行下列任一項作業：

   * 暫留在您要共用的檢視標籤上，然後按一下檢視名稱右邊的&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)，然後按一下&#x200B;**共用檢視**&#x200B;方塊中的&#x200B;**共用** > **複製連結**。
   * 按一下「共用&#x200B;**>**&#x200B;從記錄型別頁面複製檢視連結&#x200B;**」。**

   檢視的連結會複製到剪貼簿，而您會在畫面底部收到確認。

   您現在可以將連結貼上至其他應用程式，或傳送給其他應用程式。

## 從許可權要求授予檢視的許可權

使用者若沒有許可權存取檢視的連結，可要求該檢視的許可權。 具有檢視之「管理」許可權的所有使用者都會收到許可權要求，並可授予或拒絕許可權。

1. （視條件而定）如果您是檢視的管理員，您可能會收到其他使用者存取下列區域檢視的請求：

   * 應用程式內通知
     ![檢視](assets/in-app-notification-for-access-request-for-view.png)存取要求的應用程式內通知
   * 電子郵件通知
     ![檢視](assets/in-app-notification-for-access-request-for-view.png)存取要求的應用程式內通知
1. （視條件而定）從Workfront的通知區域，按一下應用程式內通知
或
在電子郵件通知中，按一下&#x200B;**檢視所有通知**，然後按一下清單中的通知。

   顯示&#x200B;**擱置中的存取要求**&#x200B;方塊。

   ![通知清單核准方塊](assets/notifications-list-approval-box.png)
1. （選擇性）對於您要核准其許可權的使用者，從使用者名稱右側的下拉式功能表中選取下列選項之一：
   * **檢視**
   * **管理**
1. Select您要核准或拒絕許可權的使用者，然後按一下[核准全部] **或[拒絕全部]**。**&#x200B;**
1. 按一下&#x200B;**擱置存取要求**&#x200B;左側的向左箭頭，然後按一下&#x200B;**儲存**。

   如果您核准請求，使用者會新增至檢視的共用方塊。 請求許可權的使用者會收到一封電子郵件，確認其請求已核准。<!--will they also get an in-app notification??-->

## 移除檢視的許可權

{{step1-to-planning}}

1. 開啟您要停止共用其檢視的工作區，然後按一下記錄型別卡片。 這會開啟記錄型別頁面。
1. 在檢視標籤中，執行下列任一項作業：

   * 暫留在您要共用的檢視表名稱上，然後按一下檢視表名稱右邊的&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**共用**。

   * 按一下「**共用**」>「**共用目前的檢視**」

   **共用檢視**&#x200B;方塊開啟。
1. 若要移除檢視的內部共用，請執行下列動作：

   1. 請確定已選取&#x200B;**內部共用**&#x200B;標籤。
   1. 尋找您要移除的使用者、群組、團隊、公司或工作角色，展開您共用檢視的實體名稱右邊的許可權下拉式功能表，然後按一下&#x200B;**移除**。

1. 若要移除檢視的公開共用，請執行下列動作：

   1. 按一下「**公用共用**」標籤。
   1. 取消選取&#x200B;**建立公開連結**&#x200B;選項。

1. 按一下「**儲存**」。

   人員無法再存取檢視。 對於已從存取檢視中移除的使用者，不會通知他們不再擁有此存取權。
