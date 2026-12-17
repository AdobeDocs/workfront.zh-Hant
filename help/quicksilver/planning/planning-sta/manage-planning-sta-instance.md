---
title: 以獨立產品形式管理您的Adobe Workfront Planning執行個體
description: 本文說明當貴組織已購買作為獨立產品時，如何針對Adobe Workfront Planning管理偏好設定和客戶資訊。
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 1%
---

# 以獨立產品形式管理您的Adobe Workfront Planning執行個體

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>本文資訊是指Adobe Workfront Planning （購買獨立產品時）。 當您的公司購買僅Adobe Workfront Planning套件，但未購買Workfront Workflow套件時，請參閱本文。
>
>如需搭配Adobe Workfront套件一起購買時的Workfront Planning相關資訊，請參閱[開始使用Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md)。

<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

身為Workfront Planning管理員，您可以管理您的Adobe Workfront Planning執行個體。

除了以其他使用者身份登入之外，您還可以為Workfront Planning設定下列設定：

* [自訂季度或<span class="preview">日期和事件</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [客戶資訊](#configure-customer-info)
* [偏好設定](#configure-your-systems-preferences)
* 團隊

  如需詳細資訊，請參閱[在Adobe Workfront Planning中將團隊管理為獨立產品](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md)。
* 使用者

  如需詳細資訊，請參閱[在Adobe Workfront Planning中將使用者管理為獨立產品](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)。

將Workfront Planning設定為獨立產品類似於在Adobe Workfront中設定一些設定。 不過，Workfront Planning中的可用資訊有一些限制。

## 存取權要求

+++ 展開以檢視本文中功能的存取需求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront規劃套件</p></td> 
   <td> 
<p>任何Workfront Planning作為獨立套件</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>規劃管理員</p>
   </td> 
  </tr>

</tbody> 
</table>

如需有關以獨立套件形式使用Workfront所需存取權的詳細資訊，請參閱[以獨立產品形式使用Adobe Workfront Planning所需的存取權](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md)。
+++    

## 以另一位使用者身分登入

作為Planning管理員，您可以以其他使用者身分登入，以疑難排解他們的問題。 在Workfront Planning中以其他使用者身份登入與在Workfront中以其他使用者身份登入類似。

若要以其他使用者身分登入：

1. 以系統管理員身分登入Workfront Planning。
1. 按一下&#x200B;**主功能表**&#x200B;圖示![主功能表](assets/main-menu-shell.png)。
1. 按一下&#x200B;**以**&#x200B;登入。

如需詳細資訊，請參閱[以其他使用者身分登入](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md)。


## 設定日期和事件

您可以為您的系統設定自訂季度、自訂周數、<span class="preview">個假日以及自訂事件。 然後，它們便可在記錄的時間表檢視中使用。</span>

若要設定自訂季度、周、假日和事件：

1. 以系統管理員身分登入Workfront Planning。
1. 按一下&#x200B;**主功能表**&#x200B;圖示![主功能表](assets/main-menu-shell.png)。
1. 按一下&#x200B;**日期與事件**，然後選擇下列其中一項：

   * **自訂季度**：如果貴組織的季度是根據行事曆日期以外的特定條件（例如營業日或購物日），您可能會想要建立自訂季度。

     您最多可以為您的Workfront Planning執行個體設定100個季度。 您可以在時間軸檢視中使用這些自訂季度。

     在Workfront Planning中設定自訂季度類似於在Workfront中設定自訂季度。

   <div class="preview">

   * **地區假日**：您可以將假日新增至貴組織的行事曆。
   * **自訂事件**：您可以新增組織專屬的事件，這些事件可能會影響團隊可用性。

     如需詳細資訊，請參閱[設定Adobe Workfront計畫的自訂季度](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md)。

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## 設定客戶資訊

在設定Adobe Workfront Planning產品時，您可以在「設定」的「客戶資訊」區段中管理有關組織的詳細資訊。

在Workfront Planning中設定客戶資訊區段與在Workfront中設定類似。

1. 以系統管理員身分登入Workfront Planning。
1. 按一下&#x200B;**主功能表**&#x200B;圖示![主功能表](assets/main-menu-shell.png)。
1. 按一下&#x200B;**系統**，然後按一下&#x200B;**客戶資訊**。

   如需詳細資訊，請參閱[設定您系統的基本資訊](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md)。


## 設定您的系統偏好設定

作為Planning管理員，您可以設定Workfront Planning系統的偏好設定。

您在「設定」的「系統偏好設定」區域中進行的變更會影響系統中所有使用者，以及他們在Workfront Planning中的體驗。

建議您在Workfront規劃期間將系統偏好設定設定為獨立產品實施，之後只需偶爾重新造訪一次。

設定Workfront Planning系統偏好設定與在Workfront中設定類似。

1. 以系統管理員身分登入Workfront Planning。
1. 按一下&#x200B;**主功能表**&#x200B;圖示![主功能表](assets/main-menu-shell.png)。
1. 按一下&#x200B;**系統**，然後按一下&#x200B;**偏好設定**。

   如需詳細資訊，請參閱[設定系統偏好設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)。

