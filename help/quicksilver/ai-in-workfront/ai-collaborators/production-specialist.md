---
user-type: administrator
product-area: system-administration;setup
title: 生產專家
description: 瞭解生產專家（預先建立的AI Collaborator）如何根據任務說明中的規格調整上傳影像的大小。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 4%
---
# 生產專家

<div class="preview">本頁資訊所提及的功能尚未普遍提供。 它僅在預覽環境中可供所有客戶使用。</div>

生產專員是預先建立的AI Collaborator ，可產生各種所需大小的影像，因此設計人員不必手動調整大小。 它會根據任務說明中的規格調整上傳影像的大小。

如需有關預先建立的AI共同作業人員的詳細資訊，請參閱[設定預先建立的AI共同作業人員](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)。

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
   <td><p>您必須是[!UICONTROL 系統管理員]或群組管理員才能設定生產專員。</p><p>使用生產專員不需要特定的存取層級。</p></td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* 生產專員必須先由Workfront管理員啟用，才能使用。
* 您的組織必須使用新的檔案體驗。 如需詳細資訊，請參閱[Adobe雲端儲存空間概觀](/help/quicksilver/review-and-approve-work/esm-overview.md)。
* 您的組織必須擁有Adobe Firefly權益和Adobe Firefly積分。
* 貴組織必須啟用Adobe CX Coworker。 如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必須擁有足夠的CX Enterprise Coworker積分，才能執行生產專員所使用的作業。

## 設定生產專家

若要開啟生產專員：

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在&#x200B;**新增Collaborator**&#x200B;頁面的&#x200B;**準備使用**&#x200B;區域，開啟&#x200B;**生產專員**&#x200B;切換開關。

如需新增Collaborator頁面的詳細資訊，請參閱[在預覽環境中設定Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用生產專家

若要讓生產專員建立一或多個影像的調整大小版本：

1. 建立任務。
1. 在工作的&#x200B;**描述**&#x200B;欄位中，輸入每個影像的尺寸，以及生產專員所需的任何其他詳細資訊。
1. 在工作的&#x200B;**檔案**&#x200B;區域中，附加您要調整大小的影像。
1. 執行下列其中一項：

   * 將生產專員指派給任務。 如需將共同作業人員指派給工作的相關資訊，請參閱[使用工作代理程式](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。
   * 在工作的&#x200B;**更新**&#x200B;區域中，輸入&#x200B;**@**，選取生產專員，然後提交更新。

   Production Specialist需要3-5分鐘的時間才能執行，並在「更新」區域張貼其狀態。

1. （視條件而定）如果生產專員需要更多資訊，它會在更新區域張貼。 以要求的資訊回覆貼文。

   「生產專家」會在「更新」區域中列出影像的計畫變更。

   然後，生產專員會按照工作所列出的大小，建立附加影像的調整大小版本。
