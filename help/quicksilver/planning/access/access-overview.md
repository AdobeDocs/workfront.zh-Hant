---
title: Adobe Workfront計畫存取許可權總覽
description: 並非組織中的所有使用者都有相同的存取權和許可權來使用Adobe Workfront Planning。 本文說明使用者必須使用Adobe Workfront Planning功能的存取權和許可權。
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
exl-id: 99fac041-a235-4991-b826-d19944164bc9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/QuLxjUMlRgN0FvlDwR0JVQ-m-wV-z3C6sh30lJYRKfU'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1294'
ht-degree: 1%
---
# Adobe Workfront Planning存取權概觀

<!--do not use the snippet for IMPORTANT , as it links to this article-->



<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>


>[!IMPORTANT]
>
>本文資訊為Adobe Workfront Planning。 Workfront Planning是獨立產品，或是另外購買的Adobe Workfront功能。
>
>
>本文包含客戶同時購買Workfront或Workflow套件時，有關Workfront Planning的一般資訊。
>
>如需包含Workfront Planning檔案的完整文章清單，請參閱[Adobe Workfront Planning的一般資訊和文章索引](/help/quicksilver/planning/planning-information.md)。
>
>如需Workfront Planning作為獨立產品的詳細資訊，請參閱[開始使用Adobe Workfront Planning作為獨立產品](/help/quicksilver/planning/planning-sta/planning-sta-overview.md)。

本文說明使用Workfront Planning功能所需的存取權與設定。

## 存取權要求

<!--do not collapse the access requirements below - this is the main article about Access overview-->

<!--*********ensure that the link ^^^^^^^^below^^^^^^^^ to Workfront Pricing and Packaging now also includes information about Workfront Planning. If not, talk with Lauren S.***************-->

您必須具有下列存取權才能使用Workfront Planning：

<table style="table-layout:auto">
 <col>
 </col>
 <col>
 </col>
 <tbody>
   <tr>
   <tr>
   <td role="rowheader"><p>Adobe Workfront 封裝</p></td>
   <td>
   <p>任何Workfront或Workflow套件
   與任何Workfront Planning套件</p>
   <p><b>附註</b></p>
   <p>若要存取可連線的記錄型別：</p>
   <ul><li><p>任何Workfront套件和Planning套件</p></li>
   <li><p>任何工作流程及Planning Prime和Ultimate套件</p></li></ul>

<p>若要存取全域記錄型別：</p>
   <ul><li><p>任何Workfront套件和Planning Plus套件</p></li>
   <li><p>任何Workflow套件和Planning Prime與Ultimate套件</p></li></ul> </td></tr>
   <!--
   <tr>
   <td role="rowheader"><p>Adobe Workfront platform</p></td>
   <td>
   <p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p>
   <p><b>IMPORTANT</b></p>
   <p>Only users added to the Adobe Identity Management System (IMS) can be granted permissions and added to Planning fields.</p>
   <p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p>
   </td>
   </tr>
   -->
   <tr>
   <td role="rowheader"><p>Adobe Workfront授權</p></td>
   <td>
   <ul><li><p>任何工作流程與任何Planning授權，以檢視Workfront Planning資訊</p></li>
   <li><p>工作流程標準與Planning標準，以建立工作區與檢視</p></li></ul>
    </td>
   </tr>
   <tr>
   <td role="rowheader"><p>存取層級設定</p></td>
   <td> <p>存取層級中的任何工作流程與任何Planning授權型別</p>  
   </td>
   </tr>
   <tr>
   <td role="rowheader"><p>物件許可權</p></td>
   <td>
   <ul>
   <li><p>檢視或更高的工作區許可權、記錄未建立用來存取它們及其物件的型別和檢視。</p></li>
   <li><p>對於您未建立以編輯工作區與記錄型別，以及建立、編輯或刪除記錄型別，提供Contribute或更高許可權。</p></li>
   <li><p>管理編輯、共用或刪除記錄的許可權。</p>
   <li><p>為您未建立的檢視貢獻或更高的許可權，以編輯、刪除和共用檢視</p>
   </li>
    <li><p>Planning管理員可以管理他們未建立的工作區。 </p></li>
    <li><p>Planning管理員無法存取他們未建立的檢視。 </p></li></ul>
   <p>如需有關共用Workfront Planning物件許可權的資訊，請參閱  
   <a href="/help/quicksilver/planning/access/sharing-permissions-overview.md">在Adobe Workfront Planning中共用許可權的概觀</a> 
   </td>
   </tr>
   <tr>
   <td role="rowheader"><p>版面配置範本</p></td>
   <td> 
   <p>在生產環境中：</p>
   <ul><li>Workflow Standard使用者和管理員預設會啟用Planning區域</li>
   <li><p> 必須為具有工作流程輕度或貢獻者授權的使用者指派版面配置範本，該範本包含「主要」功能表及專案、投資組合和計畫左側面板中的「規劃」選項</li></ul>

<div class="preview">

<p>在預覽環境中：</p>
   <ul><li>Planning Standard使用者和管理員預設會啟用Planning區域</li>
   <li><p> 擁有Planning Light或Contributor授權的使用者必須獲指派一個版面配置範本，該範本包含「主要」功能表及專案、投資組合和計畫左側面板中的Planning選項</li></ul>

</div>
   </td>
  </tr>
 </tbody>
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。


## Workfront Planning存取層級和授權

當您將使用者以管理員身分新增至Adobe Admin Console時，可以將他們指派給Planning管理員授權。

如需詳細資訊，請參閱[在Adobe Admin Console中管理使用者](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md)。

您無法在Workfront Planning中修改「Planning管理員」存取層級。

當您在Workfront中設定存取層級時，可以指派下列授權型別：

* 工作流程授權型別
* Planning授權型別

使用者必須擁有指派給其存取層級的兩種授權型別，才能存取Workfront Planning。

您可以將下列Planning授權指派給存取層級：

* **Planning Standard**：如果使用者需要建立及管理所有Planning物件，而不需要成為管理員，則授予使用者此存取權。
* **Planning參與者**：如果使用者需要貢獻記錄但不需要建立Planning物件，則授予使用者此存取權。

  >[!TIP]
  >
  >如果您的組織購買的工作流程和Planning授權數量不相等，則無法使用Planning貢獻者授權型別。


* **無**：當您指派此Planning授權型別時，會明確移除指派給此存取層級之使用者的所有Planning存取權。

  >[!IMPORTANT]
  >
  >* Planning授權和工作流程授權可搭配使用，提供使用者存取Workfront的許可權。
  >
  >* 您可以在「工作流程」與「計畫」之間授予使用者不同的存取層級，但若貴公司購買的「工作流程」與「計畫」授權數量相符，則「工作流程」授權不得低於「計畫」授權。
  >
  >* 例如，如果組織購買了相符數量的Planning和Workflow授權，您可以將Workflow Standard授權和Planning Contributor授權提供給使用者，但不能將Workflow Contributor授權和Planning Standard授權提供給使用者。
  >
  >* 如果使用者必須存取Workflow或Planning，則Workflow授權型別不得為空白。

如需詳細資訊，請參閱[使用Adobe Workfront Planning時的授權型別概觀](/help/quicksilver/planning/access/license-type-overview.md)。

## 設定存取層級

如需有關在Workfront中設定存取許可權的資訊，請參閱[建立和修改自訂存取層級](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md)。

## 指派授權給使用者

您可以在編輯或建立使用者時將存取層級指派給使用者時，將授權指派給他們。

如需詳細資訊，請參閱[編輯使用者的設定檔](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)。

## 授予許可權

您可以在Workfront Planning中授與許可權給下列實體：

* 工作區
* 記錄類型
* 檢視
* 記錄

如需詳細資訊，請參閱[在Adobe Workfront Planning中共用許可權的總覽](/help/quicksilver/planning/access/sharing-permissions-overview.md)。

您的Adobe Workfront授權型別與Workfront Planning授權型別和Planning許可權搭配使用，可讓您檢視、貢獻或管理Workfront Planning物件。

如需授權型別如何影響Workfront Planning物件許可權等級的資訊，請參閱[使用Adobe Workfront Planning時的授權型別概觀](/help/quicksilver/planning/access/license-type-overview.md)。

## 使用版面配置範本共用Planning區域

<!--First, contact your account manager to obtain access to the current Workfront Planning program.-->

存在下列情況：

* 在生產環境中：

  * 擁有「工作流程標準」或「系統管理員」授權的使用者，預設會在下列區域中啟用「計畫」區域：

    * 主要功能表
    * 專案、專案組合或方案的左側面板

  * 對於所有其他Workflow授權使用者，您的Workfront管理員可以透過修改版面配置範本並將您指派給範本，將Planning選項新增到下列區域：

    * 主功能表
    * 登陸頁面
    * 專案、投資組合和計畫的左側面板
    * 圖釘

<div class="preview">

* 在預覽環境中，您的工作流程授權不會決定您對Planning的存取權。 下列使用者可能會有下列Planning存取權，視其Planning授權和指派的版面配置範本而定：

  * 所有使用者對Planning的存取權皆由其指派的版面配置範本決定。 如果他們的Planning區域包含在指派的版面配置範本中，則無論其Planning授權為何，都將可存取Planning。
  * 如果使用者未指派版面配置範本，則Workfront會根據其Planning授權決定誰可以存取Planning區域：

    * 擁有Planning標準或系統管理員授權的使用者預設會在下列區域中啟用Planning區域：

      * 主要功能表
      * 專案、專案組合或方案的左側面板

    * 依預設，所有其他獲得Planning授權的使用者沒有Planning存取權。 這些區域必須指派給包含下列區域存取權的版面配置範本：

      * 主功能表
      * 登陸頁面
      * 專案、投資組合和計畫的左側面板
      * 圖釘


</div>

若要從Workfront例項的使用者中新增或移除Workfront Planning區域：

1. 以Workfront管理員身分登入&#x200B;**Workfront**。

1. 移至&#x200B;**主功能表** > **設定** > **介面** > **配置範本**，然後開啟或建立配置範本。

   如需有關自訂版面配置範本的資訊，請參閱[建立和管理版面配置範本](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)。

1. 將版面配置範本指派給您要存取Workfront Planning的使用者。

   如需詳細資訊，請參閱[將使用者指派給配置範本](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md)。

   所有指派給範本的使用者現在都可以在其主要功能表中存取Workfront Planning 。

   使用者可以開始建立工作區、記錄型別、記錄和欄位。


