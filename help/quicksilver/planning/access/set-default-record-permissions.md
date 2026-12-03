---
title: 設定記錄的預設許可權
description: 修改記錄型別或工作區設定時，您可以設定記錄的預設許可權。 您可以將開啟或限制的許可權授與將針對記錄型別新增的所有記錄。
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 2%
---

# 設定記錄的預設許可權

<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>\
<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

{{planning-important-intro}}


修改記錄型別或工作區設定時，您可以設定記錄的預設許可權。

您可以將開啟或限制的許可權授與將針對記錄型別新增的所有記錄。


## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<!--
at GA, check that the Workfront plans article linked below has Planning info
-->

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
<p>具有Planning套件的任何Workfront或工作流程</p> 
或
<p>任何Workfront Planning作為獨立產品套件</p> 
 </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>任何</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p>任何</p> 
   <p><b>附註</b></p>
   <p>只有具有Planning Standard授權的人才能被授與記錄的管理許可權。 所有其他授權只能具有「檢視」許可權，而且這些授權的「管理」選項會變暗。</p>
  </td> 
  </tr> 
<td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>   
</td>   
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>  <p>管理工作區和記錄型別的許可權</p>  
   <p><b>重要</b></p>
   <p>只有對工作區具有管理許可權的使用者才能共用記錄</p></td> 
  </tr>
</tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 設定預設記錄許可權的考量事項

設定預設記錄許可權時，請考慮下列事項：

* 每個記錄型別一次只能有一個預設許可權規則為作用中。
* 變更規則只會影響變更後建立的記錄。 現有記錄會保留其目前的許可權。
* 無論規則為何，系統管理員與工作區管理員一律保留管理每個記錄的存取權。
* 建立記錄後，即可在共用對話方塊中獨立變更其許可權，而不會影響預設規則。
* 對於全域記錄型別，每個工作區（主要和次要）都可以設定自己的預設規則，而新記錄會採用建立它們的工作區規則。

## 設定工作區的預設記錄許可權

>[!IMPORTANT]
>
><span class="preview">無法再為預覽環境中的工作區設定預設記錄許可權。</span>


1. 前往工作區> **更多**&#x200B;功能表![更多功能表](assets/more-menu.png) > **設定** > **記錄型別**。

   ![Workspace記錄型別設定區域](assets/workspace-record-types-settings-area.png)

1. （選擇性）在&#x200B;**記錄型別**&#x200B;的儲存格內按一下，以編輯記錄型別名稱。

1. 在&#x200B;**新記錄許可權預設值**&#x200B;欄中，按一下您要更新其許可權的記錄型別儲存格。

1. 從下列選項中選擇:

   * **開啟**：所有工作區參與者都可以管理新建立的記錄。 這是所有現有及新記錄型別的目前預設行為。
   * **已限制**：只有記錄建立者和您明確新增的任何人都可以編輯新建立的記錄。 其他所有人都取得僅限檢視的存取權。

1. （視條件而定）如果您要將預設許可權從&#x200B;**受限制的**&#x200B;變更為&#x200B;**開啟**，請按一下&#x200B;**切換至開啟**&#x200B;方塊中的&#x200B;**切換**&#x200B;以確認您的選擇。
1. （視條件而定）如果您選取&#x200B;**受限制的**，請在&#x200B;**誰可以編輯記錄**&#x200B;欄中新增其他編輯器。 您可以新增使用者、群組、團隊、角色或公司。

   >[!NOTE]
   >
   >* 記錄建立者永遠包括在內，且無法移除。
   >* 您只能選取已有該記錄型別的「貢獻」或「管理」許可權的實體。

   變更會自動儲存。 儲存後，規則會立即生效，並自動套用至針對該記錄型別建立的所有記錄。

## 設定記錄型別的預設記錄許可權

根據您使用哪個環境來存取記錄，為記錄型別設定預設記錄許可權會有所不同。

### 為生產環境中的記錄型別設定預設記錄許可權

1. 移至記錄型別> **更多**&#x200B;功能表![更多功能表](assets/more-menu.png) > **設定** > **記錄設定**。

   ![記錄型別設定區域中的[記錄設定]索引標籤](assets/record-settings-tab-in-record-type-settings-area.png)

1. 在&#x200B;**記錄許可權型別**&#x200B;欄位中，按一下下列其中一個選項：

   * **開啟**：所有工作區參與者都可以管理新建立的記錄。 這是所有現有及新記錄型別的目前預設行為。
   * **已限制**：只有記錄建立者和您明確新增的任何人都可以編輯新建立的記錄。 其他所有人都取得僅限檢視的存取權。
1. （視條件而定）如果您要將預設許可權從&#x200B;**受限制的**&#x200B;變更為&#x200B;**開啟**，請按一下&#x200B;**切換至開啟**&#x200B;方塊中的&#x200B;**切換**&#x200B;以確認您的選擇。
1. （視條件而定）如果您選取&#x200B;**受限制的**，請在&#x200B;**誰可以編輯記錄**&#x200B;欄位中新增其他編輯器。 您可以新增使用者、群組、團隊、角色或公司。

   >[!NOTE]
   >
   >* 記錄建立者永遠包括在內，且無法移除。
   >* 您只能選取已有該記錄型別的「貢獻」或「管理」許可權的實體。

   變更會自動儲存。 儲存後，規則會立即生效，並自動套用至針對該記錄型別建立的所有記錄。


<div class="preview">

### 在預覽中設定記錄型別的預設記錄許可權

1. 移至記錄型別> **更多**&#x200B;功能表![更多功能表](assets/more-menu.png) > **設定** > **記錄設定**。

   ![記錄型別設定區域中的[記錄設定]索引標籤](assets/record-settings-tab-in-record-type-settings-area-with-only-invited-drop-down.png)
1. Select **有權存取記錄型別的所有人都可以在[許可權]下拉式功能表中檢視**，讓每個人都可以檢視此記錄型別的所有記錄。
1. （選擇性）從記錄型別中取消選取&#x200B;**繼承許可權**&#x200B;的&#x200B;**已關閉**&#x200B;設定。 取消選取時，沒有使用者會繼承記錄型別的許可權。

   記錄建立者一律擁有管理其記錄的許可權。

1. 從許可權下拉式功能表中，選取&#x200B;**只有受邀人員才能存取**，然後在&#x200B;**Select人員**&#x200B;欄位中新增使用者、群組、團隊、角色或公司。
1. 調整您新增之每個實體的許可權。

   >[!NOTE]
   >
   >記錄建立者永遠包括在內，且無法移除。

   變更會自動儲存。 儲存後，規則會立即生效，並自動套用至針對該記錄型別建立的所有記錄。

</div>
