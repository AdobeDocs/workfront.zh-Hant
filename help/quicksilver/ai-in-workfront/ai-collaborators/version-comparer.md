---
user-type: administrator
product-area: system-administration;setup
title: 版本比較器
description: 瞭解預先建立的AI Collaborator Version Comparer如何將最新版本的檔案與先前版本進行比較，並使用變更摘要提供註解。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 4%
---
# 版本比較器

<div class="preview">本頁資訊所提及的功能尚未普遍提供。 它僅在預覽環境中可供所有客戶使用。</div>

版本比較器是預先建立的AI Collaborator，可比較檔案的兩個版本，讓專案團隊可以更快速地移動內容，而不是親手發現差異。 它會比較最新檔案版本與先前版本，以及附有變更摘要的註解。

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
   <td><p>您必須是[!UICONTROL 系統管理員]或群組管理員才能設定版本比較器。</p><p>使用「版本比較器」不需要特定的存取層級。</p></td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

* 版本比較程式必須先由Workfront管理員啟用，才能使用。
* 您的組織必須使用新的檔案體驗。 如需詳細資訊，請參閱[Adobe雲端儲存空間概觀](/help/quicksilver/review-and-approve-work/esm-overview.md)。
* 貴組織必須啟用Adobe CX Coworker。 如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必須擁有足夠的CX Enterprise Coworker學分，才能執行版本比較器所使用的作業。

## 設定版本比較器

**需求：**&#x200B;檔案必須有一個以上的版本。

開啟版本比較器：

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在&#x200B;**新增Collaborator**&#x200B;頁面的&#x200B;**準備使用**&#x200B;區域中，開啟&#x200B;**版本比較器**&#x200B;切換開關。

如需新增Collaborator頁面的詳細資訊，請參閱[在預覽環境中設定Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用版本比較器

若要比較檔案的版本：

1. 從檔案清單中，選取要比較其版本的檔案。
1. 在熒幕底部的藍色列中，按一下&#x200B;**比較版本**。

   >[!NOTE]
   >
   >您可能需要按一下列中的&#x200B;**更多**&#x200B;圖示（三個點）才能檢視&#x200B;**比較版本**&#x200B;選項。

**更新**&#x200B;區域中的版本比較器註解，其中包含變更內容的簡短摘要。
