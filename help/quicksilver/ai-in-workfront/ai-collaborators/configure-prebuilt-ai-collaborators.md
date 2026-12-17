---
user-type: administrator
product-area: system-administration;setup
title: 設定預先建立的AI共同作業人員
description: 身為Adobe Workfront管理員，您可以從Adobe將預先建立的AI共同作業人員（例如請求檢閱者）設定為使用者可指派給任務和問題的工作代理程式。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 3%
---
# 設定預先建立的AI共同作業人員

<div class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。</div>

## 概觀

預先建立的AI共同作業人員是來自Adobe的現成工作代理程式，這些工作代理程式設定用於執行特定工作，例如檢查遺失資訊的請求。 它們能作為Adobe原生工作代理程式使用，因此您不需要在外部平台中設定代理程式或提供外部平台認證。

當您設定工作代理程式時，您會選取預先建立的共同作業人員作為代理程式的來源。 然後，您可以命名「工作代理程式」、設定其存取層級，並選擇它可以採取的動作。 使用者會以指派任何其他工作代理程式的相同方式，將已設定的工作代理程式指派給任務或問題。 使用者不需要知道代理程式是預先建立的共同作業人員。

如需工作代理程式和其他AI共同作業人員型別的詳細資訊，請參閱[設定AI共同作業人員](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md)。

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
   <td><p>[!UICONTROL 標準]</p></td> 
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td>[!UICONTROL 系統管理員]或群組管理員</td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## 先決條件

貴組織必須啟用Adobe CX Coworker。 如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。

## 設定預先建立的AI共同作業人員

### 在生產環境中

您可以在設定工作代理時設定預先建立的AI共同作業人員。 在&#x200B;**選擇代理程式來源**&#x200B;區域中，選取&#x200B;**Adobe Native**，然後從下列清單中選取您要使用的預先建立Collaborator。

如需完整步驟，請參閱[在生產環境中設定工作代理程式](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront)。

### 在預覽環境中

<div class="preview">

您從&#x200B;**新增共同作業人員**&#x200B;頁面開啟預先建立的AI共同作業人員。 在&#x200B;**Adobe原生共同作業人員**&#x200B;底下，按一下您要設定的共同作業人員，例如&#x200B;**要求檢閱者**&#x200B;或&#x200B;**CX Enterprise Coworker**。 有些預先建立的共同作業人員會列在&#x200B;**準備使用**&#x200B;下，您可以透過切換將其開啟。

如需[詳細資料]和[觸發器]區域的步驟，請參閱[在預覽環境中設定共同作業人員](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

</div>

設定Collaborator後，使用者可以將其指派給任務或問題。 如需詳細資訊，請參閱[使用工作代理](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。

## 可用的預先建立AI共同作業人員

### CX Enterprise Coworker {#cx-enterprise-coworker}

使用Adobe CX Enterprise Coworker完成工作請求。

如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。

### 請求檢閱者 {#request-reviewer}

「請求檢閱者」會檢查請求的詳細資料、自訂表單及附件，以找出遺失或不一致的資訊。 它會發佈意見回饋，或在使用者核准後進行變更。

如需詳細資訊，請參閱[要求檢閱者](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md)。

>[!NOTE]
>
>您可以在建立規則時，將「請求檢閱者」指派給路由規則，但稍後無法再指派。

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## 準備使用AI共同作業人員

<div class="preview">

以下AI共同作業人員已可供使用。 在&#x200B;**新增Collaborator**&#x200B;頁面的&#x200B;**準備使用**&#x200B;區域中，開啟您要使用Collaborator的切換按鈕。

### 內容摘要產生器 {#context-summarizer}

「內容摘要程式」會摘要對Workfront Planning記錄的變更，並將摘要張貼至該記錄的連線專案。 它可讓簡短的資訊順流而下，因此內容不會分散開來。 它有助於記錄管理員和專案管理員保持專案團隊的最新狀態，而無需編寫報告。

需求： Workfront專案和Workfront Planning專案必須連線至Planning記錄。 必須觸發內容摘要程式才能執行。

如需詳細資訊，請參閱[內容摘要器](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md)。

### 生產專家 {#production-specialist}

生產專員會以您所需的各種大小產生影像，因此設計人員不必手動調整大小。 它會根據任務說明中的規格調整上傳影像的大小。

需求：使用者必須將「生產專家」指派給任務或問題。

如需詳細資訊，請參閱[生產專員](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md)。

### 版本比較器 {#version-comparer}

「版本比較器」會比較兩個版本的檔案，讓專案團隊可以更快速地移動內容，而不是親手發現差異。 它會比較最新檔案版本與先前版本，以及附有變更摘要的註解。

需求：檔案必須有一個以上的版本。

如需詳細資訊，請參閱[版本比較工具](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md)。

### 中繼資料管理器 {#metadata-manager}

中繼資料管理員可在工作進行中時協助行銷團隊尋找、標籤和標籤檔案，而非稍後在程式中尋找、標籤和標籤檔案。 它會建議可搜尋的影像中繼資料，然後在使用者核准後套用。

需求：上傳檔案時，可使用「中繼資料管理員」。 使用者必須從工具列觸發。

如需詳細資訊，請參閱[中繼資料管理員](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md)。

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
