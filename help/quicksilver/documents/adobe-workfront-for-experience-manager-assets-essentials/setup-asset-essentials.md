---
product-area: documents;workfront-integrations
navigation-topic: adobe-workfront-for-experince-manager-asset-essentials
title: 設定Experience Manager Assets Essentials整合
description: 在Experience Manager Assets Essentials中將您的工作與您的內容連線起來。
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
exl-id: abaa76e2-bbf1-47d0-8bdc-4e950df4f7ea
TQID: 'https://experienceleague.adobe.com/4ZNz4MKc5hvipk8bFpnPZIuWMrDLHjH-UdNiaJuY5WA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 3%
---
# 設定 Experience Manager Assets Essentials 整合

在Experience Manager Assets Essentials&#x200B;中將您的工作與內容連線起來：

* 將資產和中繼資料從Adobe Workfront推送到Experience Manager Assets Essentials&#x200B;。
* 從Experience Manager Assets Essentials將資產連結到Workfront中的專案和任務&#x200B;。
* 促進推送到Experience Manager Assets Essentials的資產版本設定工作流程

>[!NOTE]
>
>您也可以將多個Experience Manager Assets存放庫連線至一個Workfront環境，或連線至跨組織ID的一個Workfront存放庫的多個Experience Manager Assets環境。 針對您要設定的每項整合，請依照本文的設定指示操作。<br>
>新檔案區域未提供此功能。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table>
  <tr>
   <td><strong>Adobe Workfront封裝</strong>
   </td>
   <td>任何
   </td>
  </tr>
  <tr>
   <td><strong>Adobe Workfront授權</strong>
   </td>
   <td>
   <p>標準</p>
   <p>規劃</p>
   </td>
  </tr>
  <tr>
   <td><strong>其他產品</strong>
   </td>
   <td>您必須擁有Experience Manager Assets as a Cloud Service或Assets Essentials，並且您必須以使用者身分新增到產品中。
   </td>
  </tr>
  <tr>
   <td><strong>Experience Manager許可權</strong>
   </td>
   <td>您必須擁有Experience Manger整合中目的地資料夾的寫入許可權。
   </td>
  </tr>
  <tr>
   <td><strong>存取層級設定</strong>
   </td>
   <td>您必須是Workfront管理員才能設定Experience Manager整合。 完成設定後，擁有Standard或Plan授權的使用者可以在個別專案上設定連結資料夾。
   </td>
  </tr>
</table>

如需有關此表格的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。



+++

## 設定整合

{{step-1-to-setup}}

1. Select **檔案** ![檔案圖示](assets/document-icon.png)位於左側面板，然後選取&#x200B;**Experience Manager Assets**。
1. 按一下&#x200B;**新增Experience Manager整合**。

**Experience Manager Assets**&#x200B;方塊開啟。

1. 指定下列專案：

   <table>
   <tr>
      <td><strong>名稱</strong>
      </td>
      <td>在「檔案」區域的「新增」按鈕中，輸入您要讓使用者看到的名稱。
      </td>
   </tr>
   <tr>
      <td><strong>導覽URL</strong>
      </td>
      <td>系統會自動填入導覽URL。 此URL用於從主選單連結到您組織的Assets Essentials例項以快速訪問。
      </td>
   </tr>
   <tr>
      <td>
      <strong>Experience Manager Assets存放庫</strong>
      </td>
      <td>
      系統會自動填入與您的組織ID相關聯的Experience Manager存放庫。
      </td>
   </tr>
   </table>

1. 按一下&#x200B;**儲存**&#x200B;或移至本文中的[設定中繼資料（選用）](#set-up-metadata-optional)區段。


## 設定中繼資料（選擇性）

將Workfront物件資料對應至Experience Manager Assets中的資產媒體欄位。 中繼資料會在第一次從Workfront推送資產時進行對應。


### 先決條件

開始之前，您必須

* 在Experience Manager Assets Essentials中設定中繼資料結構，如[設定Adobe Workfront和Experience Manager Assets之間的資產中繼資料對應](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/assets/integrations/configure-asset-metadata-mapping)中所述。
* （選用）在Workfront中設定自訂表單欄位。 Workfront有許多內建的自訂欄位可供您使用。 不過，您也可以建立自己的自訂欄位。 如需詳細資訊，請參閱[建立自訂表格](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

## 支援的Workfront和Experience Manager Assets欄位

### AEM關鍵字

您可以將任何Workfront支援的欄位對應到Experience Manager Assets Essentials中的關鍵字。

若要將欄位連結至關鍵字，請在中繼資料對應區域的Experience Manager Assets欄位下拉式清單中選取`xcm:keywords`。

若要將多個單行文字欄位對應到關鍵字，請在中繼資料對應的Workfront端輸入關鍵字值的逗號分隔清單，並在Experience Manager Assets端輸入`xcm:keywords`。 每個欄位值都會對應至個別的關鍵字。 您可以使用計算欄位，將多個Workfront欄位合併為單一逗號分隔文字欄位。

<!--
Look for essentials article
For more information on keywords in Experience Manager Assets, including how to create and manage keywords, see [Administering Tags]( https://experienceleague.adobe.com/docs/experience-manager-64/administering/contentmanagement/tags.html?lang=zh-Hant).
-->


### 資產

中繼資料會在第一次從Workfront推送資產時進行對應。 具有內建或自訂欄位的檔案，在首次將資產傳送到Experience Manager Assets Essentials時會自動對應到指定的欄位。

1. 在&#x200B;**Workfront欄位**&#x200B;欄位中，選擇內建或自訂Workfront欄位。

   >[!NOTE]
   >
   >您可以將單一Workfront欄位對應至多個Experience Manager Assets欄位。 您無法將多個Workfront欄位對應至單一Experience Manager Assets欄位。

1. 在&#x200B;**Experience Manager**&#x200B;欄位中，選擇Experience Manager Assets欄位。

   若要將Workfront欄位對應至Experience Manager Assets標籤，請選取「`xcm:keywords`」。

1. 視需要重複步驟1和2。
   ![啟用中繼資料](assets/metadata-assets-essentials.png)
1. 按一下&#x200B;**儲存**&#x200B;或移至本文中的[設定連結資料夾（選用）](#set-up-linked-folders-optional)區段。


## 設定連結的資料夾（選擇性）

{{setup-linked-folder}}
