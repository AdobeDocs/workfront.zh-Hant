---
title: Adobe Workfront Planning AI助理概觀
description: 您可以使用AI輔助程式，根據目前頁面內容和記錄結構來產生、更新或移除記錄。 使用者的命令和AI對這些命令的執行會共同運作，以確保AI所做的變更正確地反映在您的環境中。
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 53f57953-fb9f-47ef-be18-a7164c844682
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/3I5y7eTZml-nkAiAYnBFuaw72DyXgNG12D-EVYVourA'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1006'
ht-degree: 1%
---
# Adobe Workfront Planning AI Assistant概觀

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

您可以使用「AI輔助程式」，根據目前頁面內容，變更或更新Adobe Workfront Planning中的記錄和其他物件。

使用者的命令和AI對這些命令的執行會共同運作，以確保AI所做的變更正確地反映在您的環境中。

>[!IMPORTANT]
>
>從2026年9月開始，AI Assistant即將轉換成CX Enterprise Coworker，這是一個讓使用者輕鬆完成工作的對話式介面。
>
>AI助理在2027年4月15日後將不再可用。
>
>保健、金融或其他具有敏感資料產業的組織目前無法提供同事。
>
>如果上述組織在CX Enterprise Coworker推出前已接受AI合約，便可使用AI助理。
>
>另請參閱下列文章：
>
>* 有關Workfront同事的資訊： [Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)
>
>* 如需Workfront規劃之同事的資訊： [Adobe Workfront規劃CX Enterprise Coworker概觀](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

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
<p>具有Planning套件的任何Workfront或工作流程</p>
或
<p>以獨立產品形式購買時的任何Planning套件</p>
   </td> </tr>
 <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p>標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td>  
     <p>您的管理員必須執行下列操作以允許對AI助理的存取：</p>
   <ul>
   <li><p>當您同時具有Workflow和Planning套件時，將Workflow和Planning授權型別新增到您的存取層級</p></li>
   <li><p>取消選取存取層級中的「停用Workfront AI助理員」設定</p></li></ul>

</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>   <p>管理工作區</a>的許可權 </p>  
   <p>系統管理員擁有所有工作區的許可權，包括他們未建立的工作區</p>  </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>系統設定</p></td> 
   <td>   <p>您的Workfront管理員必須在「設定」的「系統偏好設定」區域中選取「啟用AI」設定，並簽署AI以存取AI助理</p>  
    </td> 
  </tr> 
</tbody> 
</table>

如需Workfront存取需求的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++


## AI助理的考量事項

* AI助理必須先為貴組織啟用，才能供貴公司的使用者使用。

  如需詳細資訊，請參閱[AI助理概述](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)。

* Workfront為您的組織啟用代理程式後，Workfront的主要管理員即可使用該代理程式。 如需詳細資訊，請參閱[設定系統偏好設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)。

* Workfront管理員必須為所有其他使用者啟用AI助理。 如需詳細資訊，請參閱[啟用或停用AI助理](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md)。

* AI助理會在每個頁面的內容中運作。 您為AI助理提交的請求必須參考您開啟的頁面中可用的功能。

* AI助理在「計畫」區域中執行的動作會根據您的Workfront Planning許可權和Workfront存取層級來設定。 如需詳細資訊，請參閱下列文章：

  * [在Adobe Workfront Planning中共用許可權的概觀](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [使用Adobe Workfront Planning時的授權型別概觀](/help/quicksilver/planning/access/license-type-overview.md)

* AI助理員代表使用者所做的變更會在紀錄的紀錄面板中進行追蹤。

* AI助理完成的動作是永久性的，且無法復原。 例如，刪除欄位後便無法還原。 在接受之前，請先檢閱AI助理建議的所有動作。

* 透過AI助理建立、更新或刪除物件時，AI助理會顯示預期的動作並要求確認。 之後，您可以確認或取消動作。

## 目前可用於AI助理的功能

目前，AI助理可在Workfront的「規劃」區域中用於下列頁面：

* Workspace頁面
* 記錄型別頁面
* 記錄頁面

此時您可以使用AI助理執行下列動作：

* 搜尋記錄。 您可以依據任何記錄欄位中包含的資訊進行搜尋。
* 建立記錄。 含有新記錄連結的ID會在建立記錄後顯示。 您可以指定要在建立過程中更新的欄位，例如日期或說明。
* 根據您上傳的檔案建立記錄。 Workfront支援下列AI助理檔案格式：

  PPTX、PDF、DOCX、XLSX、PPT、DOC、TXT和大部分影像格式
* 更新您在畫面上看到的記錄欄位
* 刪除記錄
* 還原您剛剛刪除的記錄


## 在Workfront Planning中找到AI助理

>[!NOTE]
>
>如果貴組織已獲得CX Enterprise Coworker的存取權，找到同事就像找到AI助理一樣。 如需詳細資訊，請參閱[Adobe Workfront規劃CX Enterprise Coworker概觀](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)。


您可以在Workfront Planning的下列區域中找到AI助理：

* 熒幕右上角的主要導覽列。
* 在記錄的詳細資訊區域中，在預覽中開啟記錄之後或開啟記錄的頁面之後。

### 存取「規劃」區域的AI助理

1. 登入Workfront，然後按一下左上角的&#x200B;**主功能表**&#x200B;圖示![行主功能表](assets/lines-main-menu.png)，然後按一下&#x200B;**規劃**。

   「規劃」區域隨即開啟。

1. 按一下&#x200B;**工作區卡片**。

1. （選擇性）按一下&#x200B;**記錄型別卡片**。

1. （選擇性）按一下&#x200B;**記錄**&#x200B;以開啟記錄的&#x200B;**詳細資料**&#x200B;頁面。

1. 按一下全域導覽列中熒幕右上角或記錄預覽或頁面右上角的&#x200B;**AI助理圖示**。

   ![AI助理圖示](assets/ai-assistant-icon-highlighted.png)

1. 在提供的空間中，開始輸入AI助理的命令，然後在完成時按一下Enter。

   ![具有空白命令方塊的AI助理面板](assets/ai-assistant-panel-with-empty-command-box.png)

   例如，您可以鍵入下列其中一項：

   * 建立開始日期為7月4日、結束日期為7月30日的行銷活動
   * 更新夏季行銷活動記錄的「說明」欄位，日期待定
   * 刪除最後一個記錄
   * 還原記錄

   AI助理處理命令時會顯示視覺指示器，設定回應時間的預期。

   收到成功回應後，請遵循提供的連結或注意左側的變更。



