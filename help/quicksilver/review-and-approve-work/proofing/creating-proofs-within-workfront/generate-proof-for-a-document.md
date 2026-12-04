---
product-area: documents
navigation-topic: create-proofs-within-workfront
title: 為檔案建立校訂
description: 您可以在檔案上傳至Workfront時為其產生校訂。 您也可以為已上傳至Adobe Workfront的檔案或Workfront中的新版校訂產生校訂。
author: Courtney
feature: Digital Content and Documents
exl-id: 609e95fa-1fb3-4cc4-9ee8-403fd2f30e10
TQID: 'https://experienceleague.adobe.com/Pn0eWLEK9gi1eqztoZCg-aR9s7zm60M-SLkRudYGdnU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9405aecd5043a8e626e5999461c28f08f81ae249
workflow-type: tm+mt
source-wordcount: '651'
ht-degree: 3%
---
# 為檔案建立校訂

<!-- Audited: 1/2024 -->

您可以在檔案上傳至Workfront時為其產生校訂。

您也可以為已上傳至Adobe Workfront的檔案或Workfront中的新版校訂產生校訂。

<!--
If a proof fails to generate after following the steps described in the following sections, see [Troubleshoot proof creation failures](../../../review-and-approve-work/proofing/tips-tricks-and-troubleshooting/troubleshooting-proof-creation-failures.md).
-->

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 封裝</td> 
   <td> 
   <p>任何 </p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td> 
   <p>標準</p>
   <p>工作或計畫</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">校樣權限設定檔 </td> 
   <td>經理或以上</td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>編輯檔案的存取權</p> </td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 上傳檔案並建立校訂

1. 前往您要建立新校訂的專案、任務或問題。
1. 按一下「**檔案**」標籤。
1. 按一下左側面板中的檔案![檔案圖示](assets/document-icon.png)。
1. 按一下「新增&#x200B;**」**，然後在出現的功能表中按一下「校訂&#x200B;**」**。

   >[!TIP]
   >
   >您可以在使用者設定檔中啟用上傳檔案時自動產生校樣&#x200B;**設定**，以自動化此程式。 如需詳細資訊，請參閱[設定我的設定](../../../workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/configure-my-settings.md)。 <br>
   >如果檔案已上傳至與Adobe Experience Manager Assets連結的資料夾，此設定就沒有作用。 如需詳細資訊，請參閱[校訂Experience Manager Assets或Assets Essentials的連結資產](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/proof-linked-asset-aem.md)。

1. 在出現的&#x200B;**新校訂**&#x200B;頁面中，您可以

   * [使用基本工作流程建立進階校訂](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [使用自動化工作流程建立進階校訂](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## 上傳檔案並建立新版本的校訂

1. 前往您要建立現有校訂新版本的專案、任務或問題。
1. 按一下「**檔案**」標籤。
1. Select您要新增新版本的檔案。
1. 按一下&#x200B;**新增** > **版本** > **校訂**。
1. 在出現的&#x200B;**新校訂版本**&#x200B;頁面中，您可以

   * [使用基本工作流程建立進階校訂](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [使用自動化工作流程建立進階校訂](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## 使用拖放功能為新版本產生簡單的校訂

您可以從檔案系統（例如案頭）拖放檔案，以建立新校訂或現有校訂的新版本。 校訂包含以下設定，視您建立新校訂還是新版本而定：

* **新校訂：**&#x200B;建立僅與您共用的簡單校訂。 您可以在建立校訂後修改共用設定，如[編輯校訂設定](../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md)中所述。

* **現有校訂的新版本：**&#x200B;使用與先前版本相同的校訂設定建立新版本。

若要使用拖放方式來產生新校訂或新校訂版本：

1. 確保校訂已設定為自動產生，如中所述。
1. 繼續從您的檔案系統[新增檔案至Adobe Workfront](../../../documents/adding-documents-to-workfront/add-documents-from-file-system.md)，說明新增檔案的拖放方式。 

## 為現有檔案建立校訂

1. 前往您要校訂的專案、任務或問題，然後按一下「**檔案**」區段。
1. 暫留在檔案上，然後按一下出現在檔名稱下方的&#x200B;**建立校訂**&#x200B;連結。

   >[!NOTE]
   >
   >如果您在使用者設定檔中啟用&#x200B;**上傳檔案時自動產生校訂**，則系統會自動建立簡易校訂。

1. 選擇下列其中一項：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">簡單校訂</td> 
      <td>此選項會建立未附加工作流程的校訂，並套用預設校訂設定。 您可以更新預設校訂設定，或在建立校訂後新增工作流程。 如需校訂設定的詳細資訊，請參閱<a href="../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md" class="MCXref xref">編輯校訂設定</a>。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">進階校訂</td> 
      <td> <p>此選項可讓您設定基本或進階工作流程，並修改您建立之校訂的校訂設定。 如需詳細資訊，請參閱 </p> 
       <ul> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md" class="MCXref xref">使用基本工作流程建立進階校訂</a> </p> </li> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md" class="MCXref xref">使用自動化工作流程建立進階校訂</a> </p> </li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>
