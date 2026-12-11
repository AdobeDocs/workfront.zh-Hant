---
title: 建立欄位
description: 在Adobe Workfront Planning中，您可以為每種記錄型別建立自訂欄位。 然後，您可以將此欄位與Workfront Planning記錄建立關聯。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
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
source-wordcount: '6351'
ht-degree: 1%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=zh-Hant ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# 建立欄位


<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>


{{planning-important-intro}}

在Adobe Workfront Planning中，您可以建立記錄型別的自訂欄位。 然後，您可以將這些欄位與Workfront Planning記錄建立關聯，以增強記錄資訊。

您必須先建立記錄型別，然後才能建立欄位以與之關聯。 如需詳細資訊，請參閱[建立記錄型別](/help/quicksilver/planning/architecture/create-record-types.md)。

您可以在Workfront Planning中以下列方式建立欄位：

* [從頭開始](#create-fields-from-scratch)
* [透過連線記錄型別](#create-fields-by-connecting-record-types)
* [藉由建立記錄型別](#create-fields-by-creating-a-record-type)
* [從範本建立工作區](#create-fields-by-creating-a-workspace-from-a-template)
* [使用Excel或CSV檔案匯入記錄型別](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [透過匯入現有Workfront欄位的副本](#create-fields-by-importing-them-from-workfront)

如需Workfront Planning欄位的詳細資訊，請參閱[Workfront Planning欄位概觀](/help/quicksilver/planning/fields/fields-overview.md)。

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
   <td role="rowheader"><p>Adobe Workfront 封裝</p></td> 
   <td> 
<ul> 
<li><p>具有Planning套件的任何Workfront或工作流程</p></li>
或
<li><p>以獨立產品形式購買時的任何Planning套件</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p>規劃標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>   
</td> 
  </tr>
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>   <p>管理工作區的許可權</p>  
   <p>系統管理員擁有所有工作區的許可權，包括他們未建立的工作區</p>  </td> 
  </tr>  
</tbody> 
</table>

如需Workfront存取需求的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++   

<!--

Old:
 <table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard </p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## 有關記錄欄位的考量事項

* 您只能從表格檢視建立欄位。
* 在生產環境中，新新增的欄位會新增並在所有表格檢視中可見。

  <span class="preview">在「預覽」環境中，新新增的欄位會在包含這些欄位的所有表格檢視中新增為隱藏欄位。 新欄位會顯示在您用來新增欄位的檢視中。</span>
* 如需記錄欄位相關考量事項的完整清單，請參閱[Workfront規劃欄位概觀](/help/quicksilver/planning/fields/fields-overview.md)。

## 透過連線記錄型別建立欄位

當您在兩個記錄型別之間新增連線，或記錄型別和其他應用程式的物件型別之間新增連線時，可以建立連結的記錄欄位。

如需有關連線Workfront Planning記錄型別的資訊，請參閱[連線記錄型別](/help/quicksilver/planning/architecture/connect-record-types.md)。

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## 建立記錄型別以建立欄位

建立記錄型別時，依預設也會建立與新記錄型別相關聯的多個欄位。 如需詳細資訊，請參閱[建立記錄型別](/help/quicksilver/planning/architecture/create-record-types.md)。

## 從範本建立工作區以建立欄位

當您從範本建立工作區時，Adobe Workfront Planning會為記錄型別建立欄位。

如需詳細資訊，請參閱[建立工作區](/help/quicksilver/planning/architecture/create-workspaces.md)。



## 從CSV或Excel檔案匯入記錄型別時建立欄位

當您使用CSV或Excel檔案匯入記錄型別時，可以匯入欄位。

如需詳細資訊，請參閱[建立記錄型別](/help/quicksilver/planning/architecture/create-record-types.md)。

## 從Workfront匯入欄位，以建立欄位

>[!IMPORTANT]
>
>購買Planning作為獨立產品的客戶，無法透過從Workfront匯入欄位來建立欄位。

您可以匯入現有Workfront欄位的復本。

從Workfront匯入欄位會為Workfront Planning記錄型別建立每個欄位的副本。

複製欄位後，這些欄位彼此獨立，不會交換資訊。

如需詳細資訊，請參閱[從Workfront匯入欄位](/help/quicksilver/planning/fields/import-fields-from-workfront.md)。


## 從頭開始建立欄位 {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. 按一下您要為其建立欄位記錄的工作區。

   工作區隨即開啟，且記錄型別隨即顯示。

   >[!TIP]
   >
   >您無法在生產環境的次要工作區中，建立全域記錄型別的欄位。
   >
   ><span class="preview">您可以在預覽環境的次要工作區中，建立全域記錄型別的欄位。 次要工作區的本機欄位只會從該工作區中顯示。</span>


1. 按一下記錄型別的卡片。

   與記錄型別關聯的所有現有記錄都會顯示在表格檢視的列中。

   >[!TIP]
   >
   >    如果沒有顯示記錄，表示您可能還沒有任何記錄，或者您可能套用了篩選器，以限制您在畫面上看到的內容。

   與記錄型別關聯的所有現有欄位都會顯示在表格檢視的欄中。

   >[!TIP]
   >
   >    某些欄位可能已隱藏。 按一下「欄位」並啟用切換您要以表格檢視中的欄位檢視。

1. 按一下表格檢視右上角的&#x200B;**+**&#x200B;圖示

   或

   將游標暫留在任何欄的標頭上，按一下欄位名稱后面的向下箭頭，然後按一下&#x200B;**插入左側**&#x200B;或&#x200B;**插入右側**&#x200B;以新增欄位。
1. 在&#x200B;**新欄位**&#x200B;索引標籤中，搜尋&#x200B;**欄位型別**&#x200B;方塊中的欄位型別，或從下列欄位型別中選取：

   在&#x200B;**新欄位**&#x200B;索引標籤中，使用任何相關關鍵字搜尋&#x200B;**欄位型別**&#x200B;方塊中的欄位型別，或從下列欄位型別中選取。

   >[!TIP]
   >
   >    您可以輸入「預算」，而「編號」與「幣別」的欄位型態會顯示在簡短清單中。



   * [單行文字](#single-line-text)
   * [段落](#paragraph)
   * [多選](#multi-select)
   * [單選](#single-select)
   * [日期](#date)
   * [數字](#number)
   * [百分比](#percentage)
   * [貨幣](#currency)
   * [核取方塊](#checkbox)
   * [公式](#formula)
   * [人員](#people)
   * [建立者](#created-by)
   * [建立日期](#created-date)
   * [上次修改者](#last-modified-by)
   * [上次修改日期](#last-modified-date)
   * [記錄 ID](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* 每個記錄型別的欄位名稱必須是唯一的。
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* 儲存欄位後，您無法變更欄位的欄位型別。
   >
   >* 您可以使用可能與任何欄位型別名稱相關的任何關鍵字。 例如，搜尋「預算」會顯示「編號」或「幣別」欄位型別。

1. 繼續新增每個欄位，如下節所述。
1. （選擇性和條件式）新增欄位後，將滑鼠移至表格檢視欄標題中的欄位名稱上，然後按一下&#x200B;**更多**&#x200B;下拉式功能表，然後&#x200B;**編輯欄位**&#x200B;以編輯欄位。

   如需詳細資訊，請參閱[編輯欄位](/help/quicksilver/planning/fields/edit-fields.md)。
1. （選擇性和條件式）新增欄位後，將滑鼠移至表格檢視欄標題中的欄位名稱上，然後按一下&#x200B;**更多**&#x200B;下拉式功能表，然後&#x200B;**刪除**&#x200B;以刪除欄位。

   如需詳細資訊，請參閱[刪除欄位](/help/quicksilver/planning/fields/delete-fields.md)。

1. （選擇性和條件式）新增欄位後，將滑鼠移至表格檢視欄標題中的欄位名稱上，然後按一下&#x200B;**更多**&#x200B;下拉式功能表，然後按&#x200B;**共用欄位**&#x200B;以共用欄位。

   如需詳細資訊，請參閱[共用欄位](/help/quicksilver/planning/access/share-fields.md)。

### 單行文字 {#single-line-text}

單行文字欄位會擷取有限的英數字元資訊。 例如，您可以在單行文字欄位中擷取「擁有者」、「利害關係人」、「團隊」或「組織」單位資訊。 單行文字欄位的內容最多可包含1,000個字元。<!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**單行文字**&#x200B;欄位型別。

   ![單行文字欄位型別](assets/single-line-text-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄的詳細資訊頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠懸停在表格中的欄位欄標題上，或當您按一下記錄詳細資訊頁面中欄位名稱旁的資訊圖示時，會顯示欄位說明。

   * <span class="preview">**讓此欄位的值對於所有記錄都是唯一的**：如果您希望此型別的所有記錄的欄位值都是唯一的，請啟用此設定。 例如，如果此欄位儲存唯一的文字識別碼，如序列代碼，則每個記錄的代碼必須是唯一的。 如果在全域記錄型別的次要記錄空間中匯入欄位，則欄位限制也會套用至次要工作區。 不過，只有屬於相同工作區的記錄才會限制值。 當您建立或編輯記錄時，任何重複的值都會反白顯示警告。 警告會套用至所有記錄，無論您如何建立或編輯記錄（透過手動匯入、使用請求表單或使用Workfront MCP伺服器）。</span>

   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。
1. 按一下「**建立**」。

   新的單行欄位會新增為記錄型別的欄，其值可以與記錄相關聯。


### 段落 {#paragraph}

段落欄位會擷取有關記錄的其他英數字元資訊，類似於「說明」欄位。

>[!TIP]
>
>* 一個記錄型別最多可以有20個段落欄位。
>
>* 段落欄位的內容最多可包含10,000個字元。
>* 當段落欄位顯示在表格檢視或記錄的詳細資訊頁面時，您可以使用RTF格式來增強段落欄位的內容。 如需詳細資訊，請參閱[編輯記錄](/help/quicksilver/planning/records/edit-records.md)。
>


1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**段落**&#x200B;欄位型別。

   ![段落欄位型別](assets/paragraph-field-type.png)


1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄的詳細資訊頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。
1. 按一下「**建立**」。

   新的段落欄位會新增為記錄型別的欄，其值可以與記錄相關聯。


### 多選 {#multi-select}

您可以從下拉式選單中選取多個選項，使用多選欄位來擷取任何格式的其他資訊。

>[!NOTE]
>
>除了本節中說明的功能外，您還可以在表格檢視中編輯記錄的多重選取欄位值時新增選項。 如需詳細資訊，請參閱文章[編輯記錄](/help/quicksilver/planning/records/edit-records.md)中的「編輯單一或多重選取欄位的資訊」一節。
>

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**多重選取**&#x200B;欄位型別。

   ![多重選取欄位型別](assets/multi-select-field-type.png)


1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄的詳細資訊頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **選擇**：使用者在更新此欄位時可以選取的選項。 每個選擇的名稱可以同時使用數字和字母。
1. 按一下&#x200B;**新增選擇**&#x200B;以新增更多選擇。 您可以在多重選取欄位中新增多少選擇，沒有限制。
1. （選用）以所需順序手動拖放每個選項，或選取
   如果您希望選擇自動依字母順序列出，請&#x200B;**將選擇A-Z**&#x200B;選項排序。<!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. （選擇性）若要移除選擇，請按一下選擇右側的&#x200B;**x**&#x200B;圖示。
1. 按一下選項左側的色票，即可展開顏色選取器並自訂每個選項的顏色。

1. 按一下&#x200B;**色票**&#x200B;以選取預先定義的顏色

   或

   按一下&#x200B;**自訂**，使用檢色器或十六進位代碼選取自訂顏色。
1. 按一下顏色方塊外部以將其關閉。

1. 在&#x200B;**預設選項**&#x200B;欄位中，選取您預設要在此欄位中顯示的選項。 您可以選擇多個選項。 使用者在更新此欄位時，可以移除預設選項。

1. 按一下「**建立**」。

   新的多重選取欄位會新增為記錄型別的欄，其值可與記錄相關聯。

1. （選擇性）將滑鼠停留在表格檢視中的欄位名稱上，按一下欄位名稱右側的下拉式功能表，然後按一下&#x200B;**編輯欄位**。
1. 開啟&#x200B;**顯示值**&#x200B;設定以顯示每個選擇的值。 值是每個選擇的名稱，如它們在Workfront資料庫中所示。

   >[!NOTE]
   >
   >* Workfront會為每個選擇指派不重複的值。
   >
   >* 值符合小寫格式的選擇名稱。 多個字詞會以底線分隔。
   >
   >* 值可以在多個欄位之間重複，但在一個欄位中必須是唯一的。
   >
   > ![顯示值切換](assets/show-values-toggle-and-choices-with-values.png)

1. （選用）在API呼叫和其他整合中使用選擇值。
1. 更新&#x200B;**欄位存取**&#x200B;欄位，以指示您希望其他使用者擁有此欄位的許可權。

### 單選 {#single-select}

從下拉式功能表中選取一個選項，單選欄位即可擷取任何格式的其他資訊。

>[!NOTE]
>
>除了本節中說明的功能外，您還可以在表格檢視中編輯記錄的單一選取欄位值時新增選項。 如需詳細資訊，請參閱文章[編輯記錄](/help/quicksilver/planning/records/edit-records.md)中的「編輯單一或多重選取欄位的資訊」一節。
>

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**單選**&#x200B;欄位型別。

   ![單一選取欄位型別](assets/single-select-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄的詳細資訊頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **選擇**：儲存欄位後，可從下拉式功能表中選取的選項。 每個選擇的名稱可以同時使用數字和字母。

1. 按一下&#x200B;**新增選擇**&#x200B;以新增更多選擇。 您可以新增多少選項至單一選取欄位，沒有限制。
1. （選擇性）以所要的順序手動拖放每個選擇，或選取&#x200B;**將選擇排序A-Z**&#x200B;選項（如果您希望選擇自動依字母順序列出）。<!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. （選擇性）若要移除選擇，請按一下選擇右側的&#x200B;**x**&#x200B;圖示。
1. 按一下選項左側的色票，即可展開顏色選取器並自訂每個選項的顏色。
1. 按一下&#x200B;**色票**&#x200B;以選取預先定義的顏色

   或

   按一下&#x200B;**自訂**，使用檢色器或十六進位代碼選取自訂顏色。

1. 在&#x200B;**預設選擇**&#x200B;欄位中，選取您預設要在此欄位中顯示的選擇。 您只能選擇一個選項。 使用者在更新此欄位時可移除預設選擇。

1. 按一下顏色方塊外部以將其關閉。
1. 按一下「**建立**」。

   新的單選欄位會新增為記錄型別的欄，其值可與記錄相關聯。

1. （選擇性）將滑鼠停留在表格檢視中的欄位名稱上，按一下欄位名稱右側的下拉式功能表，然後按一下&#x200B;**編輯欄位**。
1. 開啟&#x200B;**顯示值**&#x200B;設定以顯示每個選擇的值。 值是每個選擇的名稱，如它們在Workfront資料庫中所示。

   >[!NOTE]
   >
   >* Workfront會為每個選擇指派不重複的值。
   >
   >* 值符合小寫格式的選擇名稱。 多個字詞會以底線分隔。
   >
   >* 值可以在多個欄位之間重複，但在一個欄位中必須是唯一的。
   >
   > ![顯示值切換](assets/show-values-toggle-and-choices-with-values.png)

1. （選用）在API呼叫和其他整合中使用選擇值。
1. 更新&#x200B;**欄位存取權**&#x200B;以指示您希望其他使用者對此欄位擁有的許可權。

### 日期 {#date}

您可以使用日期欄位來擷取日期和時間格式的其他資訊。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**日期**&#x200B;欄位型別。

   ![日期欄位型別](assets/date-field-type.png)


1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **日期格式**：您要在此欄位中顯示的日期格式型別。<!--update this casing - submitted bug for it-->
   * Select的下列格式：
     * **短整數**： 6/9/26
     * **Medium**：2026年6月9日
     * **長** 2026年6月9日
     * **包含時間**：如果您想要包含時間戳記，請Select此選項。 預設會取消選取此選項。 您無法包含儲存欄位後的時間。

   * 從下列選項選取Select：

     * **24hr**：例如： 18:00
     * **12hr**：例如：下午6:00
     * **向所有使用者顯示相同的時區**，然後選取&#x200B;**時區**：如果您想要為所有檢視欄位的人顯示相同的時戳，而不論其使用者的時區為何，請選取Select。 選取的時區會新增至此欄位的欄標題。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。

1. 按一下「**建立**」。

   新的日期欄位會新增為記錄型別的欄，其值可以與記錄相關聯。

### 數字 {#number}

數字欄位型別會以數字格式擷取資訊。

>[!TIP]
>
>數字欄位會在請求表單產生器中顯示為「單行」文字欄位型別。
>
>但是，欄位格式會保留，並且這些欄位的值將在提交請求後、在記錄型別和請求詳細資訊頁面中顯示為數字。
>如需詳細資訊，請參閱[在Adobe Workfront Planning中建立和管理要求表單](/help/quicksilver/planning/requests/create-request-form.md)。


1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**數字**&#x200B;欄位型別。

   ![數字欄位型別](assets/number-field-type.png)
1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。

   * <span class="preview">**讓此欄位的值對於所有記錄都是唯一的**：如果您希望此型別的所有記錄的欄位值都是唯一的，請啟用此設定。 例如，如果此欄位儲存唯一的編號識別碼，如序號，則每個記錄的編號必須是唯一的。 如果在全域記錄型別的次要記錄空間中匯入欄位，則欄位限制也會套用至次要工作區。 不過，只有屬於相同工作區的記錄才會限制值。 當您建立或編輯記錄時，任何重複的值都會反白顯示警告。 警告會套用至所有記錄，無論您如何建立或編輯記錄（透過手動匯入、使用請求表單或使用Workfront MCP伺服器）。</span>

   * **精確度**：您要為欄位記錄的小數位數。 您最多可以顯示6個小數位數。
   * **允許負數**：如果您要在此欄位中允許負數，請Select此選項。 預設會取消選取此選項。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。

   >[!NOTE]
   >
   >    如果您選取「允許負數」，且負值儲存在附加欄位的記錄上，則以後無法再取消選取設定。

1. 按一下「**建立**」。

   新數字欄位會新增為記錄型別的欄，其值可與記錄相關聯。

### 百分比 {#percentage}

百分比欄位型別會以數字格式擷取資訊，後面接著百分比符號。

>[!TIP]
>
>百分比欄位在請求表單產生器中顯示為單行文字欄位型別。
>
>但是，欄位格式會保留，並且這些欄位的值將在提交請求後，在記錄型別和請求詳細資訊頁面中顯示為百分比。
>如需詳細資訊，請參閱[在Adobe Workfront Planning中建立和管理要求表單](/help/quicksilver/planning/requests/create-request-form.md)。


1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**百分比**&#x200B;欄位型別。

   ![百分比欄位型別](assets/percentage-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **精確度**：您要為欄位記錄的小數位數。 您最多可以顯示6個小數位數。
   * **允許負數**：如果您想要允許此欄位中的負百分比值，請Select此選項。 預設會取消選取此選項。

     >[!NOTE]
     >
     >如果您選取「允許負數」，且負值儲存在附加欄位的記錄上，則以後無法再取消選取設定。

   * **顯示為**：從下拉式功能表，選擇百分比值在表格檢視中的顯示方式。 從下列選項選取Select：
     * **數字**：百分比值顯示為後面跟著百分比符號的數字。
     * **列**：百分比值會在百分比數字旁顯示成列。 長條的填色顏色表示百分比值。 這是預設選取範圍。
     * **圓形**：百分比值在百分比數字旁邊顯示為圓形的外框。 圓形外框的填色顏色表示百分比值。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。

   >[!NOTE]
   >
   >* 您在「顯示為」欄位中所做的選擇僅適用於表格檢視中顯示的百分比值。 在Workfront Planning中，欄位百分比值會顯示為一個數字，後面跟著其他位置的百分比符號。 當百分比型別欄位在其他記錄的表格檢視中顯示為查閱欄位時，此也會套用至該欄位。
   >* 您稍後編輯欄位時，可以變更「顯示為選取專案」。

1. 按一下「**建立**」。

   新的百分比欄位會新增為記錄型別的欄，其值可與記錄相關聯。

### 貨幣 {#currency}

貨幣欄位型別會以數字格式擷取資訊，前面加貨幣符號。

>[!TIP]
>
>貨幣欄位在請求表單產生器中顯示為單行文字欄位型別。
>
>但是，欄位格式會保留，並且這些欄位的值將在提交請求後，在記錄型別和請求詳細資訊頁面中顯示為貨幣。
>如需詳細資訊，請參閱[在Adobe Workfront Planning中建立和管理要求表單](/help/quicksilver/planning/requests/create-request-form.md)。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**貨幣**&#x200B;欄位型別。

   ![貨幣欄位型別](assets/currency-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **貨幣**：您要在此欄位中顯示的貨幣型別。 這是一份國際標準化組織(ISO)的貨幣清單。
   * **精確度**：您要為欄位記錄的小數位數。 您最多可以顯示6個小數。

   <div class="preview">

   * **財務資料存取型別**： Select是使用者在檢視或編輯此欄位之前，必須擁有存取層級之Financial Data型別的選項。 從下列選項選取Select；

     * **不需要許可權**：他們不需要財務資料存取權即可存取此欄位。
     * **一般**：如果他們有&#x200B;**檢視一般財務**，則可以檢視欄位；如果他們有&#x200B;**編輯一般財務**，則可以編輯欄位值。
     * **帳單**：如果他們有&#x200B;**檢視帳單費率**，則可以檢視欄位；如果他們有&#x200B;**編輯帳單費率**，則可以編輯欄位值。
     * **成本**：如果他們有&#x200B;**檢視成本費率**，則可以檢視欄位；如果他們有&#x200B;**編輯成本費率**，則可以編輯欄位值。

   </div>

   >[!NOTE]
   >
   ><span class="preview">只有貨幣型別欄位需要財務資料的許可權。 如需詳細資訊，請參閱[授予財務資料的存取權](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md)。</span>


   * **允許負數**：如果您想要允許此欄位中的負貨幣值，請Select此選項。 預設會取消選取此選項。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。

   >[!NOTE]
   >
   >    如果您選取「允許負數」，且負值儲存在附加欄位的記錄上，則以後無法再取消選取設定。

1. 按一下「**建立**」。

   新的貨幣欄位會新增為記錄型別的欄，其值可以與記錄相關聯。

### 核取方塊

您可以使用核取方塊欄位型別，將單一核取方塊選項新增至記錄。 您可以使用此欄位來指示該特定記錄的特定屬性或狀態。 例如，您可以將其用作追蹤完成、核准或每個記錄的任何其他二進位屬性的標幟。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**核取方塊**&#x200B;欄位型別。

   ![核取方塊欄位型別](assets/checkbox-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。
1. 按一下「**建立**」。

   新的核取方塊欄位會新增為記錄型別的欄，其值可以與記錄相關聯。

### 公式

公式欄位會使用記錄型別中其他欄位的現有值，以及指示應如何計算現有值的函式，來產生新值。

如需詳細資訊，請參閱[公式欄位概述](/help/quicksilver/planning/fields/formula-fields.md)。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**公式**&#x200B;欄位型別。

   ![新的公式欄位，包含運算式清單](assets/new-formula-field-with-list-of-expressions.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：輸入新欄位的名稱。
   * **描述**：新增有關新欄位的資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **公式**：開始輸入至少一個字元以存取運算式，然後在運算式顯示在清單中時選取它。
   * **欄位存取**：表示您希望其他使用者擁有此欄位的許可權。

1. 按一下選取的運算式以顯示定義並檢視其格式。

   ![公式運算式的描述](assets/description-of-formula-expression.png)

   如需支援哪些運算式的詳細資訊，請參閱[公式欄位概觀](/help/quicksilver/planning/fields/formula-fields.md)。


   >[!TIP]
   >
   >編輯或建立公式欄位時，您會收到警告訊息，此訊息可能會造成對本身或共用欄位的循環參照。 您無法儲存參照本身或參照計算中所參照專案的公式欄位。


1. 新增在Workfront Planning中顯示的欄位名稱，以在公式中參照它們。

   >[!NOTE]
   >
   >* 您無法在公式中新增多重選取型別欄位。
   >
   >
   >* 您必須在Workfront Planning中拼出公式中所包含欄位的名稱。 Workfront Planning公式不支援Workfront文字模式語法和萬用字元。
   >
   >* 您可以參照與目前記錄型別相距最多4個欄位（和物件）的欄位。 例如，如果您正在建立「活動」記錄型別(1)的公式欄位，且「活動」已連線至「促銷活動」記錄型別(2)，而該記錄型別已連線至「Workfront專案」(3)，則您可以在針對「活動」記錄型別建立的公式中，參考專案的「預算」欄位(4)。
   >
   >![公式範例專案預算四個欄位已移除](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. （選擇性）按一下&#x200B;**最大化**，在較大的區域中開啟[公式]方塊。

   「公式」方塊會在較大的視窗中開啟。
1. （選擇性和條件式）如果您在較大的區域中開啟公式方塊，請按一下&#x200B;**最小化**&#x200B;以返回原始公式欄位方塊。

1. 在&#x200B;**格式**&#x200B;欄位中，從下列選項中選取，以識別公式型別欄位中顯示結果的格式：

   * **文字**：公式欄位的結果顯示為純文字。
   * **數字**：公式欄位的結果顯示為數字。
   * **百分比**：公式欄位的結果顯示為後面跟著百分比符號的數字。
   * **貨幣**：公式欄位的結果顯示為前面或後面跟著貨幣符號的數字。
   * **標籤**：公式欄位的結果會以標籤與物件名稱一起顯示。

     >[!TIP]
     >
     >我們建議將標籤用於顯示陣列的欄位。 在這種情況下，每個陣列成員都會顯示為個別標籤。

     ![公式欄位格式清單，標籤已選取反白顯示](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **日期**：公式欄位的結果顯示為日期。

     結果預覽會顯示在&#x200B;**格式**&#x200B;欄位下。

     >[!WARNING]
     >
     >如果公式的結果不符合所選的格式，則欄位將顯示錯誤訊息。

1. &#x200B;
   * 更新&#x200B;**欄位存取**&#x200B;欄位，以指示您希望其他使用者擁有此欄位的許可權。

1. 按一下「**建立**」。

   新的公式欄位會新增為記錄型別的欄，其值可以與記錄相關聯。

### 人員

您可以使用「人員」欄位型別，將使用者新增至記錄。 這是預先輸入欄位，您只能新增已在Workfront執行個體中的使用者<!--, roles, or teams-->。

>[!TIP]
>
>* 當您在「人員」欄位中新增使用者名稱時，其主要工作角色及其電子郵件也會顯示在該欄位中。 您必須在存取層級中為使用者物件啟用「檢視連絡人資訊」設定，才能檢視使用者的電子郵件。
>
>* 只有已新增至Adobe Admin Console的使用者才會顯示在「人員」欄位中。 Workfront使用者嘗試在人員欄位中新增時不顯示。
>
>* 在請求表單產生器中，人物欄位會顯示為參考（或連線）欄位型別。
>
>如需詳細資訊，請參閱[在Adobe Workfront Planning中建立和管理要求表單](/help/quicksilver/planning/requests/create-request-form.md)。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**人員**&#x200B;欄位型別。

   ![人員欄位型別](assets/people-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：
   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **允許多個值**：如果您想要允許使用者在此欄位中新增一個以上的使用者，請Select此選項。 預設會取消選取此選項。

   >[!NOTE]
   >
   >    如果您選取「允許多個值」，且有多個使用者儲存在附加欄位的記錄中，則以後編輯此欄位時，無法再取消選取設定。

1. 在&#x200B;**預設使用者**&#x200B;或&#x200B;**預設使用者**&#x200B;欄位中，選取您預設要在此欄位中顯示的使用者。

   如果您也選取了&#x200B;**允許多個值**&#x200B;設定，則可以選擇多個使用者。

   使用者在更新此欄位時可移除預設使用者。

   >[!TIP]
   >
   >停用在此設定中選取為預設使用者的使用者時，會保留使用者的名稱作為預設值。 它不會從欄位值中移除已停用的使用者，並且沒有指示其他人該使用者已停用。

1. 更新&#x200B;**欄位存取**&#x200B;欄位，以指示您希望其他使用者擁有此欄位的許可權。

1. 按一下「**建立**」。

   新的「人員型別」欄位會新增為記錄型別的欄，其值可與記錄相關聯。

### 建立者

您可以使用「建立者」欄位型別，將建立記錄的使用者新增至記錄。 這是唯讀欄位，會自動填入建立記錄時登入的使用者名稱。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**建立者**&#x200B;欄位型別。

   ![由欄位型別](assets/created-by-field-type.png)建立

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--this might change and they might prepopulate it with "Created by"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。

1. 按一下「**建立**」。

   新的「建立者型別」欄位會新增為記錄型別的欄，其值會預先填入建立每個記錄的使用者名稱。


### 建立日期

您可以使用「建立日期」欄位型別，將記錄的建立日期新增至記錄。 這是唯讀欄位，會自動填入建立記錄的日期（以及可選的時間）。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**建立日期**&#x200B;欄位型別。

   ![已建立日期欄位型別](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--this might change and they might prepopulate it with "Created date"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **日期格式**：來自下列格式的Select：

     * **地區**：符合瀏覽器的地區。
     * **標準**： 05/16/2023
     * **長**：2023年5月16日
     * **歐洲**： 16/05/2023
     * **ISO**： 2023-05-16
   * **包含時間**：如果您想要包含時間戳記，請Select此選項。 預設會取消選取此選項。 您無法包含儲存欄位後的時間。

     從下列選項選取Select：

     * **24hr**：例如： 18:00
     * **12hr**：例如：下午6:00

1. 按一下「**建立**」。

   新的「建立日期 — 型別」欄位會新增為記錄型別的欄，其值會預先填入建立記錄的日期（或日期和時間）。

### 上次修改者

您可以使用「上次修改者」欄位型別，將上次修改紀錄的使用者新增至記錄。 這是唯讀欄位，會自動填入上次更新記錄時登入的使用者名稱。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**上次修改者**&#x200B;欄位型別。

   ![上次修改者欄位型別](assets/last-modified-by-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--this might change and they might prepopulate it with "Created by"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。

1. 按一下「**建立**」。

   新的「上次修改者」型別欄位會新增為記錄型別的欄，其值會預先填入上次修改每筆記錄的使用者名稱。

### 上次修改日期

您可以使用「上次修改日期」欄位型別來新增上次將記錄修改至記錄的日期。 這是唯讀欄位，會自動填入上次修改記錄的日期（以及可選的時間）。

1. 依照本文中[從頭開始建立欄位](#create-fields-from-scratch)一節的說明開始建立欄位，然後選取&#x200B;**建立日期**&#x200B;欄位型別。

   ![上次修改日期欄位型別](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。<!--this might change and they might prepopulate it with "Created date"-->
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。
   * **日期格式**：來自下列格式的Select：

     * **地區**：符合瀏覽器的地區。
     * **標準**： 05/16/2023
     * **長**：2023年5月16日
     * **歐洲**： 16/05/2023
     * **ISO**： 2023-05-16
   * **包含時間**：如果您想要包含時間戳記，請Select此選項。 預設會取消選取此選項。 您無法包含儲存欄位後的時間。

     從下列選項選取Select：

     * **24hr**：例如： 18:00
     * **12hr**：例如：下午6:00

1. 按一下「**建立**」。

   新的上次修改日期型別欄位會新增為記錄型別的欄，其值會預先填入上次修改記錄的日期（或日期和時間）。
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## 記錄 ID

您可以使用記錄ID欄位型別，顯示每個記錄的系統產生唯讀識別碼。

建立後，「記錄ID」欄位會自動填入英數字元。 您可以在公式欄位和API整合中加以使用，以唯一識別每筆記錄。

您無法手動修改記錄ID欄位的值。

1. 依照本文章節[從頭開始建立欄位](#create-fields-from-scratch)中的說明，開始建立欄位，然後選取&#x200B;**記錄ID**&#x200B;欄位型別。

   ![記錄ID欄位型別](assets/record-id-field-type.png)

1. 在&#x200B;**新欄位**&#x200B;索引標籤中新增下列資訊：

   * **名稱**：欄位名稱，它將顯示在資料表或記錄頁面中。
   * **描述**：有關欄位的額外資訊。 當您將滑鼠游標停留在表格中的欄位欄位上，或當您在記錄的詳細資訊頁面中按一下欄位名稱旁的資訊圖示時，會顯示欄位說明。

1. 按一下「**建立**」。

   新的「記錄ID — 型別」欄位會新增為記錄型別的欄，其值會預先填入英數字元。

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




