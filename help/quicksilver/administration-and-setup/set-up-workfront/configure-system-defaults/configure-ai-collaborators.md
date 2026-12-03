---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: 設定AI共同作業人員
description: 身為Adobe Workfront管理員，您可以設定AI共同作業人員，並將其指派給專案和任務。
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 2%
---
# 設定AI共同作業人員

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。</div>

AI共同作業人員是將AI代理程式帶入您的專案、任務和問題的方式。 您可以設定AI共同作業人員，然後將其指派為您想要的使用者。

例如，您可以使用品牌指南設定檢閱者型別的AI Collaborator，然後指派該共同作業人員檢閱檔案。

可用的AI Collaborator型別包括：

* AI檢閱者：使用品牌或Adobe Brand Intelligence建立共同作業人員，然後將共同作業人員指派為資產的檢閱者。

  如需詳細資訊，請參閱[開始使用Workfront AI檢閱者](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md)。

* 工作代理程式：建立由Adobe CX Coworker提供支援的共同作業人員、使用預先建立的共同作業人員，或從支援的外部平台連線代理程式，然後將共同作業人員指派給任務或問題以完成工作專案。

  如需詳細資訊，請參閱[使用工作代理](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。

  如需Adobe CX Enterprise Coworker的詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md)。

AI共同作業人員使用的授權不會收費。 如果您的組織有200個Workfront授權並建立AI Collaborator，接著會使用201個授權，但只需付費200個。

* 專案協調員：開箱即用的共同作業人員，可監控專案狀態並傳送專案更新，而無需設定外部代理程式。

  如需詳細資訊，請參閱[使用專案協調員共同作業人員](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md)。

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

在預覽環境中，**新增Collaborator**&#x200B;頁面會取代選取的Collaborator型別（檢閱者、工作代理程式或專案協調器），後面接著在生產環境中使用的&#x200B;**繼續**。 頁面會將選項整理為下列區域：

* **自訂共同作業人員**：從其他平台連線代理程式（**連線協力廠商代理程式**），或連線您內建在Adobe代理程式產生器中的代理程式（**連線自訂代理程式**）。
* **Adobe原生共同作業人員**： Select提供的共同作業人員之一： **檢閱代理程式**、**專案協調員**、**錄取協調員**&#x200B;或&#x200B;**CX Coworker**。 每個卡片都會顯示共同作業人員所做的工作型別，例如「稽核」、「專案」或「任務/問題」。
* **準備使用**：開啟預先建立的共同作業人員，例如Metadata Manager、Production Specialist、Version Comparer或Context Summarizer，並切換按鈕。

如需預先建立的共同作業人員的說明，請參閱[設定預先建立的AI共同作業人員](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md)。

</div>


## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 封裝</td> 
   <td><p>Select、Prime或Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 授權</td> 
   <td><p>[!UICONTROL 標準]</p>
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td>[!UICONTROL 系統管理員]或群組管理員</span></td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

* [適用於AI檢閱者](#for-ai-reviewers)
* [工作代理程式](#for-work-agents)

### 對於AI檢閱者：

* 貴組織必須已簽署一份Adobe Gen AI合約。

  如需詳細資訊，請參閱Workfront的AI助理一文中的[簽署Adobe Gen AI合約](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement)。
* 您必須先在Workfront中設定品牌，才能將其用於AI檢閱者。

  如需指示，請參閱[為AI檢閱者建立和管理品牌](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md)。
* 若要針對AI檢閱者使用Adobe Brand Intelligence，您的組織必須在Workfront中使用統一的檢閱和核准體驗。

  如需詳細資訊，請參閱[開始進行統一檢閱和核准](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)。

### 工作代理程式

先決條件取決於代理程式的來源：

* Adobe原生：若要使用CX Enterprise Coworker共同作業人員，您的組織必須啟用Adobe CX Enterprise Coworker。 您不需要在外部平台中設定代理程式或提供外部平台認證。
* 外部平台或自訂代理程式：在Workfront中建立工作代理程式之前，先設定您計畫連線的平台中的代理程式。

>[!NOTE]
>
>我們的目標是連線任何代理程式提供者，因此如果您使用的提供者目前與工作代理程式不相容，請洽詢您的帳戶團隊以尋求協助。

## 建立新的AI稽核者

AI檢閱者可設定為使用Workfront品牌或Adobe Brand Intelligence。

* **品牌**：品牌是在Workfront中建立。 您可以上傳包含品牌方針的PDF檔案或手動輸入品牌元素，在Workfront中建立品牌。
* **Adobe Brand Intelligence**： AI共同作業人員使用Adobe Brand Intelligence檢閱資產時，您可以在Frame.io中檢視AI檢閱者所做的註解。


{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在生產環境中，按一下&#x200B;**檢閱者**，然後按一下&#x200B;**繼續**。

   或

   <span class="preview">在預覽環境中，在&#x200B;**新增共同作業人員**&#x200B;頁面的&#x200B;**Adobe原生共同作業人員**&#x200B;下方，按一下&#x200B;**檢閱代理程式**。</span>

1. 在「共同作業人員名稱」欄位中，輸入共同作業人員的名稱。 這是出現在任務可用受指派人清單中的名稱。
1. Select共同作業人員是否將使用品牌或Adobe Brand Intelligence進行評論。
1. （視條件而定）如果AI共同作業人員將使用品牌，請選取它將使用的品牌和品牌指引。
1. 按一下「**儲存**」。

## 設定工作代理程式

工作代理程式是可指派給Workfront中任務或問題的代理程式。 您可使用名稱、存取層級和其他詳細資訊來設定「工作代理程式」，並將其指派給工作，就像指派使用者一樣。

因為工作代理程式是代理程式，其動作和功能會在您設定代理程式的位置進行設定。 工作代理可以是預先建立的工作代理、使用同事的代理，也可以來自受支援的外部平台，例如Copilot Studio、Claude、OpenAI和IBM。

>可以將工作代理指派給任務或問題。

工作代理程式使用的授權不會收費。 如果您的組織有200個Workfront授權並建立工作代理程式，則有201個授權在使用中，但只有200個需要付費。

如需建立代理程式以作為工作代理程式時的最佳作法清單，請參閱[建立工作代理程式之代理程式的最佳作法](#best-practices-for-creating-an-agent-for-a-work-agent)。

* [在生產環境中設定工作代理](#configure-a-work-agent-in-workfront)
* [在預覽環境中設定共同作業人員](#configure-a-collaborator-in-the-preview-environment)
* [為工作代理程式建立代理程式的最佳做法](#best-practices-for-creating-an-agent-for-a-work-agent)

### 在生產環境中設定工作代理 {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. Select **工作代理程式**，然後按一下&#x200B;**繼續**。
1. 在AI共同作業人員名稱欄位中，輸入共同作業人員的名稱。 這是出現在任務可用受指派人清單中的名稱。
1. 在AI共同作業人員說明欄位中，輸入共同作業人員用途或所執行動作的說明。
1. 在存取層級欄位中，選取此共同作業人員的存取層級。 此存取層級會控制共同作業人員可以執行的動作，就像存取層級會控制使用者可以執行的動作一樣。
1. （選擇性）在「群組」欄位中，選取工作代理程式將關聯的群組。

   >[!NOTE]
   >
   >如果您是群組管理員，此欄位只會顯示您是管理員的群組。 群組管理員必須選取至少一個群組。

1. 在&#x200B;**選擇代理程式來源**&#x200B;區域中，選取您要使用Adobe Native、連線在Copilot等通用平台中建立的代理程式，或使用自訂代理程式。
1. （視條件而定）如果您選取Adobe Native，請選取您要使用的共同作業人員：CX Enterprise Coworker共同作業人員或預先建立的AI共同作業人員，例如Intract Coordinator。 如需有關預先建立的共同作業人員的詳細資訊，包括說明，請參閱[設定預先建立的AI共同作業人員](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md)。

   >[!NOTE]
   >
   >開啟預先建立的AI Collaborator後，大約需要30秒來布建。 進度環會一直顯示到共同作業程式就緒為止。

1. （視條件而定）如果您使用來自通用平台的代理程式，請輸入代理程式平台的驗證詳細資訊：

   | 平台 | 必要的驗證 |
   |---|---|
   | Claude 管理的代理 | Anthropic API金鑰<br>代理程式識別碼<br>環境識別碼 |
   | Copilot Studio | 網頁管道密鑰 |
   | IBM Watsonx Orchestrate | 服務URL<br>API金鑰<br>代理程式識別碼 |
   | OpenAI Agents | API金鑰<br>代理程式識別碼 |
   | 作者教戰手冊 | API金鑰</br>教戰手冊ID |

1. 按一下&#x200B;**測試連線**。 這可讓您知道連線設定是否正確。
1. 在&#x200B;**當共同作業人員完成其工作後，它可以**&#x200B;區域，切換您要共同作業人員採取的動作。

   * 傳送通知：代理程式會在更新流中加上註解，標籤要求工作、已指派代理程式或擁有專案的使用者。
   * 上傳文字型檔案
   * 將任務標記為完成
   * 寫入工作列位：Select代理程式可以寫入的表單和欄位。
   * 寫入專案欄位：Select代理程式可寫入的表單和欄位。

1. 按一下「**儲存**」。

### 在預覽環境中設定共同作業人員 {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在&#x200B;**新增共同作業人員**&#x200B;頁面上，按一下您要設定的共同作業人員型別：

   * 若要從Copilot Studio、Claude、OpenAI、IBM或Writer等平台連線代理程式，請在&#x200B;**自訂共同作業人員**&#x200B;底下，按一下&#x200B;**連線協力廠商代理程式**。
   * 若要連線您在Adobe Agent Builder中建置的代理程式，請在&#x200B;**自訂共同作業人員**&#x200B;下按一下&#x200B;**連線自訂代理程式**。
   * 若要使用Adobe提供的共同作業人員，請在&#x200B;**Adobe原生共同作業人員**&#x200B;底下，按一下&#x200B;**CX Coworker**&#x200B;或&#x200B;**接收協調器**。

1. 在AI共同作業人員名稱欄位中，輸入共同作業人員的名稱。 這是出現在任務可用受指派人清單中的名稱。
1. 在AI共同作業人員說明欄位中，輸入共同作業人員用途或所執行動作的說明。
1. 在存取層級欄位中，選取此共同作業人員的存取層級。 此存取層級會控制共同作業人員可以執行的動作，就像存取層級會控制使用者可以執行的動作一樣。
1. （選用）在「群組」欄位中，選取與共同作業人員相關聯的群組。

   >[!NOTE]
   >
   >如果您是群組管理員，此欄位只會顯示您是管理員的群組。 群組管理員必須選取至少一個群組。

1. （視條件而定）如果您已選取Adobe原生共同作業人員，就不需要提供外部平台認證。 如需Adobe原生共同作業人員的詳細資訊，包括說明，請參閱[設定預先建立的AI共同作業人員](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md)。

   >[!NOTE]
   >
   >開啟預先建立的AI Collaborator後，大約需要30秒來布建。 進度環會一直顯示到共同作業程式就緒為止。

1. （視條件而定）如果您選取&#x200B;**連線協力廠商代理程式**，請輸入代理程式平台的驗證詳細資料：

   | 平台 | 必要的驗證 |
   |---|---|
   | Claude 管理的代理 | Anthropic API金鑰<br>代理程式識別碼<br>環境識別碼 |
   | Copilot Studio | 網頁管道密鑰 |
   | IBM Watsonx Orchestrate | 服務URL<br>API金鑰<br>代理程式識別碼 |
   | OpenAI Agents | API金鑰<br>代理程式識別碼 |
   | 作者教戰手冊 | API金鑰</br>教戰手冊ID |

1. （視條件而定）如果您選取&#x200B;**連線協力廠商代理程式**&#x200B;或&#x200B;**連線自訂代理程式**，請按一下&#x200B;**測試連線**。 這可讓您知道連線設定是否正確。
1. 在&#x200B;**觸發器**&#x200B;區域中，檢閱共同作業人員何時開始執行指派給它的任務或問題。 根據預設，共同作業人員會在指派時開始，且工作已準備好開始。 若要變更此專案，請按一下&#x200B;**編輯**&#x200B;圖示並選取觸發器。 如需詳細資訊，請按一下&#x200B;**這些觸發器的運作方式**。
1. （條件式）如果您選取協力廠商或自訂代理程式，則在&#x200B;**共同作業人員完成其工作後，它可以**&#x200B;區域，切換您要共同作業人員採取的動作。

   * 傳送通知：代理程式會在更新流中加上註解，標籤要求工作、已指派代理程式或擁有專案的使用者。
   * 上傳文字型檔案
   * 將任務標記為完成
   * 寫入工作列位：Select代理程式可以寫入的表單和欄位。
   * 寫入專案欄位：Select代理程式可寫入的表單和欄位。

1. 按一下「**儲存**」。

</div>

如需工作代理程式的詳細資訊，包括如何將其指派給工作，請參閱[使用工作代理程式](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。

### 為工作代理程式建立代理程式的最佳做法

您可能會發現下列最佳實務有助於在Workfront中建立要作為工作代理的代理程式。 若要檢視最佳實務，請按一下您建立代理程式之應用程式的區段。

+++ Claude

1. 瀏覽至[platform.claude.com](https://platform.claude.com/)的Claude主控台。
1. 建立API金鑰。
   1. 在API金鑰下，按一下右上角的&#x200B;**建立金鑰**。
   1. 提供名稱和到期日。
   1. 複製金鑰並儲存在安全的地方。 您需要此金鑰才能在Workfront中設定工作代理程式。

1. 建立環境。
   1. 在&#x200B;**受管理的代理程式** > **環境**&#x200B;下，按一下右上角的&#x200B;**建立環境**。
   1. 提供適用的名稱和託管型別。
   1. 視需要設定共用套件和中繼資料。 環境可在多個代理程式中重複使用，並允許共用套件和中繼資料。
      環境ID會顯示在左上角的環境名稱下方。

1. 建立代理。
   1. 在[受管理的代理程式] > [代理程式]下，按一下右上角的[建立代理程式] **&#x200B;**。
   1. 提供適用的名稱、型號、系統提示、技能及工具。 描述性，因為「工作代理程式」會將工作內容傳遞至此代理程式，然後執行工作。
      代理程式ID會顯示在左上角的代理程式名稱下方。

1. 在Workfront中設定工作代理程式。
   1. 輸入您的API金鑰、環境ID和代理ID
   1. 按一下&#x200B;**測試連線**&#x200B;以進行驗證。

1. 將工作代理指派給Workfront工作。
   1. 工作代理程式會在所有前置任務完成後觸發。

+++
<!--
+++ Copilot Studio


+++
-->

## 設定專案協調員

專案協調員是開箱即用的共同作業人員，可監控專案狀態並幫助工作按計畫進行。 與「工作代理程式」不同，「專案協調器」不需要您設定外部代理程式。


{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在生產環境中，選取&#x200B;**專案協調器**，然後按一下&#x200B;**繼續**。

   或

   <span class="preview">在預覽環境中，在&#x200B;**新增共同作業人員**&#x200B;頁面的&#x200B;**Adobe原生共同作業人員**&#x200B;下方，按一下&#x200B;**專案協調器**。</span>

1. 在&#x200B;**AI共同作業人員名稱**&#x200B;欄位中，輸入專案協調員的名稱。 此名稱會顯示為您專案中的共同作業人員。
1. （選擇性）在&#x200B;**AI Collaborator描述**&#x200B;欄位中，輸入專案協調器的功能或其用途的描述。
1. 在&#x200B;**存取層級**&#x200B;欄位中，選取專案協調器的存取層級。 此存取層級會控制共同作業人員在專案上可以執行的動作，就像存取層級會控制使用者可以執行的動作一樣。
1. （選擇性）在&#x200B;**群組**&#x200B;欄位中，選取專案協調員將關聯的群組。

   >[!NOTE]
   >
   >如果您是群組管理員，此欄位只會顯示您是管理員的群組。 群組管理員必須選取至少一個群組。

1. 在&#x200B;**協調員動作**&#x200B;區域中，指定專案協調員傳送專案更新的方式。 專案協調員必須擁有執行這些動作的許可權。 專案協調員也可以評論專案及其任務。

   專案更新可包括進度摘要、專案健康狀態、逾期或存在風險的任務或核准，以及缺少欄位或指派。

   * 在&#x200B;**步調**&#x200B;欄位中，選取專案協調器是每日還是每週傳送更新。
   * （視條件而定）如果您選取每週，請在&#x200B;**Day**&#x200B;欄位中，選取一週中傳送更新的日期。
   * 在&#x200B;**Time**&#x200B;欄位中，選取傳送更新的時間。
   * 在&#x200B;**時區**&#x200B;欄位中，選取更新時間的時區。
   * 在&#x200B;**誰取得更新**&#x200B;欄位中，選取更新是傳送給專案所有者還是專案關係人。 預設為專案所有者。

1. 按一下「**儲存**」。

儲存專案協調員之後，將&#x200B;**專案協調員**&#x200B;欄位新增到您的使用者使用的版面配置範本中的專案標題。 在標題中有該欄位之前，使用者無法將專案協調員指派給專案。

如需指示，請參閱[使用配置範本自訂物件標頭](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md)。

如需有關專案協調器的詳細資訊，包括如何將其指派給專案，請參閱[使用專案協調器共同作業人員](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md)。

## 管理AI共同作業人員

您可以編輯、複製和刪除現有的AI共同作業人員。

>[!NOTE]
>
>群組管理員只能檢視和互動與其身為管理員之群組相關聯的AI共同作業人員。 如果其他群組也與指定的AI Collaborator相關聯，則群組管理員可以檢視但不能編輯它。

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. （條件式）若要編輯共同作業人員，請按一下您要編輯的共同作業人員名稱，在[編輯共同作業人員]視窗中進行任何編輯，然後按一下[儲存]。**&#x200B;**
1. （視條件而定）若要刪除Collaborator，請在您要刪除的AI Collaborator列中按一下「刪除」圖示![「刪除」圖示](assets/delete-collaborator-icon.png)，然後按一下&#x200B;**「刪除」**。
