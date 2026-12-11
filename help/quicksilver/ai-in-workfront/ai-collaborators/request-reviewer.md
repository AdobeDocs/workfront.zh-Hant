---
user-type: administrator
product-area: system-administration;setup
title: 請求檢閱者
description: 瞭解預先建立的AI Collaborator請求稽核者如何檢查請求中是否有遺失、不明確或不一致的資訊。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 3%
---
# 請求檢閱者

<div class="preview">本頁資訊所提及的功能尚未普遍提供。 它僅在預覽環境中可供所有客戶使用。</div>

「請求檢閱者」是預先建立的AI Collaborator，可檢查請求的詳細資料、自訂表單和附件，以找出遺失、不清楚或不一致的資訊。 它會發佈意見回饋，或在使用者核准後進行變更。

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
   <td><p>您必須是[!UICONTROL 系統管理員]或群組管理員才能設定「請求檢閱者」。</p><p>使用「請求檢閱者」不需要特定的存取層級。</p></td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

* 貴組織必須啟用Adobe CX Coworker。 如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必須擁有足夠的CX Enterprise Coworker信用額度，才能執行「請求稽核者」所使用的作業。

## 設定請求檢閱者

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在&#x200B;**「新增共同作業人員」**&#x200B;頁面的&#x200B;**「Adobe原生共同作業人員」**&#x200B;下，按一下&#x200B;**「請求檢閱者」**。
1. 在&#x200B;**AI共同作業人員名稱**&#x200B;欄位中，輸入共同作業人員的名稱。 這是出現在任務可用受指派人清單中的名稱。
1. 在&#x200B;**AI共同作業人員說明**&#x200B;欄位中，輸入共同作業人員用途或執行動作的說明。
1. 在&#x200B;**存取層級**&#x200B;欄位中，選取此共同作業人員的存取層級。 此存取層級會控制共同作業人員可以執行的動作，就像存取層級會控制使用者可以執行的動作一樣。
1. （選擇性）在&#x200B;**群組**&#x200B;欄位中，選取共同作業人員將關聯的群組。

   >[!NOTE]
   >
   >如果您是群組管理員，此欄位只會顯示您是管理員的群組。 群組管理員必須選取至少一個群組。

1. 在&#x200B;**觸發器**&#x200B;區域中，檢閱共同作業人員何時開始執行指派給它的任務或問題。 根據預設，共同作業人員會在指派時開始，且工作已準備好開始。 若要變更此專案，請按一下&#x200B;**編輯**&#x200B;圖示並選取觸發器。 如需詳細資訊，請按一下&#x200B;**這些觸發器的運作方式**。
1. 按一下「**儲存**」。

   >[!NOTE]
   >
   >您不需要為「請求檢閱者」提供外部平台認證。 在您開啟此功能後，布建大約需要30秒。 在共同作業人員準備就緒前，畫面會顯示旋轉圖示。

如需有關新增Collaborator頁面和其他型別的共同作業人員的詳細資訊，請參閱[在預覽環境中設定共同作業人員](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用請求檢閱者

讓「請求檢閱者」檢查請求：

1. 移至您要檢閱的請求。
1. 將「請求稽核者」指派給請求。 如需指派共同作業人員的資訊，請參閱[使用工作代理程式](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。

   請求檢閱者會在請求的&#x200B;**更新**&#x200B;區域張貼其結果。 結果清單資訊遺失或不相符。
1. （選擇性）回覆&#x200B;**更新**&#x200B;區域中的「要求檢閱者」訊息。

   「請求檢閱者」會根據您的回覆更新請求。
