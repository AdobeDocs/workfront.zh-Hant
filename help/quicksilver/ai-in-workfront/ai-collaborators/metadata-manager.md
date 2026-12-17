---
user-type: administrator
product-area: system-administration;setup
title: 中繼資料管理器
description: 瞭解中繼資料管理員（預先建立的AI Collaborator）如何建議可搜尋的影像中繼資料，並在使用者核准後套用。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 4%
---
# 中繼資料管理器

<div class="preview">本頁資訊所提及的功能尚未普遍提供。 它僅在預覽環境中可供所有客戶使用。</div>

中繼資料管理員是預先建立的AI Collaborator，可在工作進行中（而非稍後程式中）協助行銷團隊尋找、標籤和加上標籤檔案。 它會建議可搜尋的影像中繼資料，然後在使用者核准後套用。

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
   <td><p>您必須是[!UICONTROL 系統管理員]或群組管理員才能設定中繼資料管理員。</p><p>使用中繼資料管理員不需要特定的存取層級。</p></td> 
  </tr> 
  </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

* 中繼資料管理員必須先由Workfront管理員啟用，才能使用。
* 您的組織必須使用新的檔案體驗。 如需詳細資訊，請參閱[Adobe雲端儲存空間概觀](/help/quicksilver/review-and-approve-work/esm-overview.md)。
* 貴組織必須啟用Adobe CX Coworker。 如需詳細資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必須擁有足夠的CX Enterprise Coworker積分，才能執行中繼資料管理員使用的操作。

## 設定中繼資料管理員

若要開啟中繼資料管理員：

{{step-1-to-setup}}

1. 在左側導覽列中，按一下&#x200B;**AI共同作業人員**。
1. 按一下畫面右上角的&#x200B;**新增共同作業人員**。
1. 在&#x200B;**新增Collaborator**&#x200B;頁面的&#x200B;**準備使用**&#x200B;區域中，開啟&#x200B;**中繼資料管理員**&#x200B;切換開關。

如需新增Collaborator頁面的詳細資訊，請參閱[在預覽環境中設定Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用中繼資料管理員

上傳檔案時，可使用中繼資料管理員。 使用者必須從工具列觸發。

若要產生中繼資料：

1. 移至包含您要產生中繼資料之檔案的檔案清單。
1. 按一下以選取您要產生中繼資料的每個檔案。
1. 在熒幕底部的藍色列中，按一下&#x200B;**產生中繼資料**。

   會為檔案產生中繼資料。 中繼資料管理員會將自訂表單附加到檔案，並將更新加入描述新增中繼資料的檔案。

   此外，註解會張貼至檔案所屬之父物件的「更新」區域。 此更新會列出受影響檔案的連結，並標籤執行中繼資料產生的使用者。

1. 檢視更新中張貼在檔案上的中繼資料。

1. 若要調整或調整中繼資料，請回覆在檔案上發佈的更新。 中繼資料管理員將根據您的回覆執行動作。

