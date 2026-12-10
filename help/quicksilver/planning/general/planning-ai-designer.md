---
title: 開始使用Adobe Workfront Planning Designer
description: 您可以使用由AI支援的Adobe Planning Designer，輕鬆設定工作區和資料結構。 Planning Designer支援建立及設定工作區、定義欄位和公式、管理記錄、檢閱變更記錄和建立自訂檢視。 不論是直接使用或透過AI Assistant或CX Enterprise Coworker使用，Planning Designer都能提供靈活、強大的環境，用於建置和維護結構化、連線的資訊。
recommendations: noDisplay, noCatalog
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
exl-id: ba7a4b04-5faa-41b6-86d0-4d0ce946ad1e
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YZRzcl8ymUo85jplCgKOx-qI83Gqa4CUI6saxfijtec'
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1690'
ht-degree: 1%
---
# 開始使用Adobe Workfront Planning Designer

<!--remove the Beta tags in the screen shots on this page when this is released to GA - maybe March 2, 2026-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

>[!IMPORTANT]
>
>Planning Designer目前可供Beta中的所有客戶使用。
>
>本文資訊說明Adobe Workfront的額外功能Adobe Workfront Planning。
>
>如需存取Workfront Planning的需求清單，請參閱[Adobe Workfront Planning存取總覽](/help/quicksilver/planning/access/access-overview.md)。
> 
>如需Workfront Planning的一般資訊，請參閱[開始使用Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md)。

您可以使用由AI支援的Adobe Planning Designer，輕鬆設定工作區和資料結構。

透過Planning Designer，您可以建立及設定工作區、定義欄位和公式、管理記錄、檢閱變更記錄和建立自訂檢視。

不論是直接使用或想透過AI Assistant或CX Enterprise Coworker存取其功能，Workfront Planning中的Planning Designer都能提供彈性、強大的環境，用於建置和維護結構化、連線的資訊。

如需Workfront Planning的相關資訊，請參閱下列文章：

* [Adobe Workfront Planning的一般資訊和文章索引](/help/quicksilver/planning/planning-information.md)
* [開始使用Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md)
* [Adobe Workfront Planning存取權概觀](/help/quicksilver/planning/access/access-overview.md)

如需Planning中AI助理與同事的相關資訊，請參閱下列文章：

* [Adobe Workfront Planning AI Assistant概觀](/help/quicksilver/planning/general/planning-ai-assistant-overview.md)
* [Adobe Workfront規劃CX Enterprise Coworker概觀](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

>[!IMPORTANT]
>
>從2026年9月開始，AI Assistant即將轉換成CX Enterprise Coworker，這是一個讓使用者輕鬆完成工作的對話式介面。
>
>AI助理在2027年4月15日後將不再可用。
>如需同事的資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。


## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront套件</p></td> 
   <td> 
<p>任何具有Planning套件的Workfront或Workflow套件</p>
<p>購買獨立產品時的任何Planning</p>
   </td> </tr>
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>Workflow Standard</p> 
   <p>Workfront管理員必須為貴組織啟用Planning Designer</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Planning授權</p></td> 
   <td><p>規劃標準</p> 
   <p>Workfront管理員必須為貴組織啟用Planning Designer</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>   <p>管理工作區</a>的許可權 </p>  
   <p>系統管理員擁有所有工作區的許可權，包括他們未建立的工作區</p>  
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>其他需求</p></td> 
   <td>   <p>已為Planning Designer簽署Beta合約 </p>

<!--
take this line out when this is removed from beta
-->
</td> 
  </tr> 
</tbody> 
</table>

如需Workfront存取需求的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 為您的組織啟用Planning Designer

作為系統管理員，您可以為組織開啟Planning Designer Beta 。 開啟此設定後，Workfront執行個體中的所有人都可在其Planning區域中檢視Planning Designer的功能。

1. 以Workfront管理員身分登入。
1. 按一下&#x200B;**主功能表** ![主功能表圖示](assets/main-menu-shell.png)，然後按一下&#x200B;**設定**。
1. （選擇性）移至&#x200B;**系統** > **偏好設定** > **AI偏好設定**。
1. （選用）開啟&#x200B;**啟用AI**。
1. （必要）開啟&#x200B;**選擇加入AI Betas**&#x200B;設定（如果未啟用）。
1. （必要）開啟&#x200B;**規劃Designer**&#x200B;設定（如果未啟用）。

   >[!NOTE]
   >
   >在Beta版中使用Planning Designer時，不需要接受AI合約。
   >
   >預設會開啟&#x200B;**選擇加入AI Betas**&#x200B;和&#x200B;**Planning Designer**&#x200B;選項，但您必須接受Beta合約，才能使用Planning Designer。

   ![系統偏好設定中的規劃Designer設定](assets/ai-preferences-with-planning-designer-accepted-agreement.png)。

1. （條件式與強制式）如果您尚未接受Beta合約，請按一下&#x200B;**檢閱Beta合約**&#x200B;並閱讀合約，然後按一下&#x200B;**接受**。

1. 按一下「**儲存**」。

   您組織內所有可存取Planning的使用者現在都能使用Planning Designer功能來建立或編輯工作區。

<!--

## Turn off the Planing Designer for your organization

After your Workfront administrator accepts the AI Assistant agreement, the Planning Designer is turned on for everyone in your organization, by default. 

To turn it off: 

1. Log in to Workfront as a System Administrator. 
1. Click **Main Menu** ![Main menu icon](assets/main-menu-shell.png) in the upper-left corner of the screen, then click **Setup**.
1. Click **System** >  in the left panel, then go to the **AI preferences** area.
1. Turn off the **Planning Onboarding** setting.
1. Click **Save**.

    This removes the Planning Designer for all users in the system.

-->

<!--

## Enroll in the Closed Beta program for the Planning Designer

Currently, you can request to participate in the Closed Beta program for the Planning Designer by sending us an email to sargism@adobe.com.

After we receive the email, our Engineering team will turn on the Planning Designer in your Workfront instance. 

>[!IMPORTANT]
>
>Your company must first accept the AI Assistant agreement before the Planning Designer is available in your system. 

-->

## 提交有關Planning Designer的意見回饋

您可以在測試版計畫期間提交有關Planning Designer的意見回饋。

1. 登入Workfront，然後按一下左上角的&#x200B;**主功能表**&#x200B;圖示![行主功能表](assets/lines-main-menu.png)，然後按一下&#x200B;**規劃**。

   **規劃**&#x200B;區域隨即開啟。

1. 按一下&#x200B;**使用AI建立**。<!--update this tag name when they change it-->

   **計畫Designer**&#x200B;視窗隨即開啟。

1. 按一下頁面底部的&#x200B;**在此提交意見反應**。
1. 在提供的分享空間加入您的意見反應，然後按一下&#x200B;**提交**。
您的意見回饋會提交至工程和產品團隊。

## Planning Designer的相關考量事項

* 在存取Planning Designer之前，您不需要啟用AI合約。

* 您必須簽署Beta合約才能存取Planning Designer。

<!--
Sargis and Ashot  said these are not required: 

* To use the Planning Designer, you first need to enable AI for your organization. The following must be in place for the AI features to be available to everyone in your organization:

    * Workfront must make the AI features available for your organization.

        For details, see [Prerequisites to AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
    * After Workfront makes the AI features available for your organization, the main Workfront administrator can access it. 

        For information, see [Configure basic information for your system](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md). 
    * The Workfront administrator must accept the Gen AI agreement, and then turn on AI and the Planning Designer for your organization. 

        For more information, see [Enable or disable AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md). 

-->

* 您的Workfront管理員必須為貴組織開啟Planning Designer 。 此後，依預設，所有使用者都可使用Planning Designer。
* 如果貴組織已簽署AI協定，則當您在「計畫」區域使用「AI助理」時，也可由「計畫Designer」執行的動作。
* 您也可以使用CX Enterprise Coworker來存取類似功能。
* AI助理或同事在「計畫」區域中執行的動作，或是Planning Designer執行的動作，都與您的Workfront Planning許可權和Workfront存取層級的內容相關。

  如需詳細資訊，請參閱下列文章：

  * [在Adobe Workfront Planning中共用許可權的概觀](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [使用Adobe Workfront Planning時的授權型別概觀](/help/quicksilver/planning/access/license-type-overview.md)

* AI助理、同事或Planning Designer代表使用者所做的變更會在記錄的歷史記錄面板中進行追蹤。

* Planning Designer所做的動作是永久性的，且可能不可逆轉。 例如，刪除欄位後便無法還原。 在接受之前，請先檢閱Designer提出的所有動作。

  >[!IMPORTANT]
  >
  >透過Planning Designer建立、更新或刪除物件時，提示只會要求確認不可逆的動作。 例如，刪除記錄型別或工作區是不可逆的。 刪除記錄則否。 只有在嘗試刪除記錄型別或工作區時，Planning Designer才會要求確認。

* 當您使用Planning Designer建立工作區和記錄型別時，也會自動建立檢視和欄位。

## 目前適用於Planning Designer的功能

您可以使用Planning Designer、「AI助理員」或「同事」，執行下列任一動作：

* 建立及設定工作區

* 編輯工作區

* 建立記錄型別，包括定義及新增全域記錄型別至工作區

* 設計欄位或公式欄位

* 建立、刪除、複製和還原記錄

* 編輯、更新、附加記錄中的欄位

* 將記錄連結至其他記錄

* 存取記錄變更記錄

* 建置自訂檢視

* 匯入檔案以建立記錄

  例如，您可以上傳公司中的組織圖圖片，而Planning Designer可以據此建立工作區。

  從匯入的檔案中建立物件只能在Planning Designer中使用，不能在AI助理中使用。

  >[!IMPORTANT]
  >
  >雖然我們支援.XLSX檔案型別，但無法透過Planning Designer用於大規模記錄匯入。
  >如果您目前需要匯入大量記錄，建議您使用Planning中提供的手動功能進行匯入。
  >
  >如需詳細資訊，請參閱[從CSV或Excel檔案匯入資訊，以建立記錄](/help/quicksilver/planning/records/import-file-to-create-records.md)。
  >如需檔案型別限制，請參閱[使用由AI支援的表單填寫功能來使用提示或檔案填寫請求](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md)中的「根據上傳的檔案取得建議」一節。


  <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

## 使用Planning Designer建立或更新物件

除非另有指定，否則您可以使用Planning Designer、AI助理或同事在Workfront Planning中建立或更新物件。

>[!TIP]
>
>建議您先搜尋現有的工作區，再開始建立相同的工作區。 如果工作區已存在，Planning Designer可能會顯示錯誤訊息。


1. 登入Workfront，然後按一下左上角的&#x200B;**主功能表**&#x200B;圖示![行主功能表](assets/lines-main-menu.png)，然後按一下&#x200B;**規劃**。

   **規劃**&#x200B;區域隨即開啟。<!--update screen shot when they change the name of the button-->

   ![使用AI建立工作區頁面上的按鈕](assets/design-with-ai-button-on-workspaces-page.png)

1. 按一下&#x200B;**使用AI建立**&#x200B;或按一下&#x200B;**建立工作區**，然後使用頂端的提示視窗來指示您要建立哪種工作區。<!--update this when they change it to Generate with AI-->

   **計畫Designer**&#x200B;視窗隨即開啟。<!--remove the Beta tag here when this removes from Beta-->

   ![規劃Designer視窗](assets/planning-designer-window.png)

1. 在提供的空白處，開始輸入Planning Designer AI助理的提示，然後在完成時按一下Enter 。

   <!--add screen shot-->

   例如，您可以鍵入類似以下提示的提示：

   * 建立並設定包含五種記錄型別的工作區以管理行銷活動

   * 建立當年每個月的行銷活動

   * 為行銷設計工作區的狀態新增行銷活動欄位

   * 刪除狀態為陳舊的所有記錄

   * 將所有Planning行銷活動更新為作用中狀態

   * 將Campaign連結至行銷設計工作區中的角色

   * 顯示「情人節」行銷活動的變更記錄

   * 在行銷設計工作區中建立行銷活動的時間軸檢視

   * 匯入檔案以建立記錄。 從匯入的檔案建立記錄只能在Planning Designer中使用，不能在AI助理中使用。

   <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

1. 在收到成功的回應後，請依照提示區中提供的連結建立、更新或檢閱請求的物件。

   當您同意建立物件時，您的變更會顯示在提示區域的右側。

   您可以在提示右側的預覽區域中檢視工作區、記錄型別、欄位、檢視和記錄。

   >[!TIP]
   >
   >某些物件會立即建立，不需要確認。

1. （選擇性）輸入其他提示以進一步編輯物件。
1. （選擇性）按一下&#x200B;**顯示或隱藏預覽畫面**&#x200B;圖示![隱藏或顯示預覽畫面圖示](assets/hide-show-preview-screen-in-planning-designer.png)以開啟或關閉右側的預覽畫面。
1. 按一下&#x200B;**在新標籤中開啟工作區** ![在新標籤中開啟工作區](assets/open-workspace-on-new-tab-icon.png)，以在新標籤中開啟您正在更新的工作區。
1. 按一下&#x200B;**關閉**&#x200B;圖示&#x200B;**X**&#x200B;以關閉Planning Designer並開啟「工作區」區域。
1. （可選）若要編輯工作區，請執行下列任一項作業：

   * 開啟工作區並手動進行變更。 如需詳細資訊，請參閱[編輯工作區](/help/quicksilver/planning/architecture/edit-workspaces.md)。
   * 開啟工作區並按一下&#x200B;**使用AI編輯**。 如此將可開啟Planning Designer。 重複上述步驟以使用AI，並對工作區進行進一步的變更。


