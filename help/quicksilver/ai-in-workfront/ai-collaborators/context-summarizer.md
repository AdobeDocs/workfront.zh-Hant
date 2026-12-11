---
user-type: administrator
product-area: system-administration;setup
title: 內容摘要產生器
description: 瞭解內容摘要器（預先建立的AI Collaborator）如何摘要Workfront Planning記錄，並將摘要作為更新發佈到其連線的Workfront物件上。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 4%
---
# 內容摘要產生器

<div class="preview">本頁資訊所提及的功能尚未普遍提供。 它僅在預覽環境中可供所有客戶使用。</div>

「內容摘要器」是預先建立的AI Collaborator，它會摘要Workfront Planning記錄並將摘要以更新形式發佈到其連線的Workfront物件上。 每次摘要Planning記錄時，連線的物件都會收到有關變更的更新。 這可讓簡短的資訊順流而下，以免在Workfront Planning和Workfront之間遺失內容。

如需有關預先建立的AI共同作業人員的詳細資訊，請參閱[設定預先建立的AI共同作業人員](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 封裝</td> 
   <td><p>任何Workflow套件和任何Planning套件</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 授權</td> 
   <td><p>[!UICONTROL 標準]</p></td> 
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td><p>您必須是[!UICONTROL 系統管理員]或群組管理員才能啟用內容摘要程式。</p></td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

* 必須先啟用內容摘要程式，才能使用。

  如需指示，請參閱[連線記錄](/help/quicksilver/planning/records/connect-records.md)
* Workfront物件必須先連線至Workfront Planning記錄，內容摘要程式才能以記錄的變更來更新該物件。
* 貴組織必須啟用Adobe CX Coworker。 如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必須有足夠的CX Enterprise Coworker業績來執行內容摘要程式所使用的作業。

## 啟用內容摘要器

若要開啟內容摘要程式：

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在&#x200B;**新增Collaborator**&#x200B;頁面的&#x200B;**準備使用**&#x200B;區域中，開啟&#x200B;**內容摘要器**&#x200B;切換開關。

如需新增Collaborator頁面的詳細資訊，請參閱[在預覽環境中設定Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用內容摘要器

{{step1-to-planning}}

1. 按一下您要連線其記錄的工作區。

   工作區隨即開啟，且記錄型別會顯示為卡片。
1. 按一下記錄型別的卡片以開啟記錄型別頁面。
1. 按一下您要摘要之記錄旁的核取方塊。
1. 在熒幕底部的藍色列中按一下&#x200B;**摘要更新**。

摘要（包括自上次摘要以來的任何變更）會顯示在Workfront物件的「更新」區域中。
