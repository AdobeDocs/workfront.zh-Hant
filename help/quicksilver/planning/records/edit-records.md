---
title: 編輯記錄
description: 您可以在Adobe Workfront Planning中編輯記錄資訊。 您必須先建立記錄型別，才能開始建立和編輯記錄。
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 981b8e44-b548-4f94-bf89-5f5dec3a6166
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yrm4kF5GdUGyOaR1AraNwLk3HHpEm1lEkT6r9HQsd4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '3191'
ht-degree: 0%
---
# 編輯記錄

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

您可以在Adobe Workfront Planning中編輯記錄資訊，方法是編輯與記錄關聯的欄位值。

您必須先建立記錄型別，才能開始建立和編輯記錄。

如需詳細資訊，請參閱[建立記錄型別](/help/quicksilver/planning/architecture/create-record-types.md)。

如需有關建立記錄的資訊，請參閱[建立記錄](/help/quicksilver/planning/records/create-records.md)。

&lt;！ — 在此提及詳細資料檢視中的欄位與表格檢視中的欄位相同 — 本文從「管理記錄」檢視連結，其中一個參考此資訊 — >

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
   <td role="rowheader"><p>Adobe Workfront授權設定</p></td> 
   <td><p><span class="preview">您必須擁有財務資料的編輯存取權才能編輯貨幣型別欄位</span></p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>   <p>貢獻或更高的工作區許可權、記錄型別和管理記錄的許可權</p>  
   <p>系統管理員擁有所有工作區的許可權，包括他們未建立的工作區</p> </td> 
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
   <td> <p>Standard</p> 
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
   <td>  <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>
  -->

## 編輯記錄的相關考量事項

* 如果您擁有工作區的許可權，您可以編輯您建立的記錄或其他人建立的記錄。
* 您可以從下列區域編輯記錄欄位：

  * 記錄檢視中的記錄預覽
  * 記錄的詳細資訊頁面
  * 內嵌，在表格檢視中。
  * 調整記錄大小或拖放記錄時，行事曆和時間軸檢視。 這會更新記錄的日期。

* 當使用者在檢視中編輯記錄時，變更會立即在所有檢視中可見，並且記錄頁面會向所有其他使用者顯示。

* 下列型別的欄位會自動更新，您無法手動編輯其值：
  * 從其他記錄連結的欄位
  * 公式型別欄位
  * 系統欄位（「建立者」、「建立日期」、「上次修改者」、「上次修改日期」、「核准日期」、「核准者」、「記錄ID」）
* 如果顯示的記錄連結到其他記錄，則您正在編輯的記錄的新資訊會反映在連結該記錄的所有工作區中的連結記錄上。
* 您無法大量編輯記錄。<!--this will probably change-->
* URL只有以下列專案開頭時，才會被識別為單行文字欄位型別的連結： http://、https://、ftp://或 <www>. .
* 您可以將封面影像新增到每張記錄中。 每個記錄的影像都是唯一的，不會套用至同一時間的所有記錄。 如需詳細資訊，請參閱[新增封面影像至記錄](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)。
* 您可以編輯記錄詳細資訊頁面中的欄位順序。 如需詳細資訊，請參閱[管理記錄頁面配置](/help/quicksilver/planning/records/manage-the-record-page.md)。
* 您可以在時間軸和行事曆檢視中調整記錄大小或重新定位記錄，以編輯記錄的「開始」和「結束」日期。

  當您為記錄選擇的開始和結束日期為唯讀時，無法調整記錄大小或重新定位記錄。 例如，當針對記錄的「開始」和「結束」日期使用查閱或公式欄位時，您無法調整時間軸和行事曆檢視中的記錄大小或重新放置記錄。<!--this also repeats below, for the timeline and the calendar views; also update there, if this changes-->

  若要編輯記錄的日期，請參閱本文中的下列其中一節：

  * [在記錄型別的行事曆檢視中編輯記錄](#edit-a-record-in-the-calendar-view-of-a-record-type)
  * [在記錄型別的時間軸檢視中編輯記錄](#edit-a-record-in-the-timeline-view-of-a-record-type)

<!--
<div class="preview">

* Single-line text and number fields can be set to have unique values. Any duplicate values are highlighted with a warning. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md). 

</div>
-->

## 編輯記錄

您可以從下列區域編輯記錄：

* [表格檢視](#edit-a-record-inline-in-the-table-view-of-a-record-type)
* [時間軸檢視](#edit-a-record-in-the-timeline-view-of-a-record-type)
* [行事曆檢視](#edit-a-record-in-the-calendar-view-of-a-record-type)
* [記錄在檢視中的預覽](#edit-a-record-from-the-records-preview-in-a-view)
* [紀錄的頁面](#edit-a-record-from-the-records-page)
* [「規劃」區段中的Workfront物件](#edit-a-record-from-a-workfront-object-in-the-planning-section)

### 在記錄型別的表格檢視中編輯內嵌記錄

當您從表格檢視編輯記錄時，會顯示您檢視記錄時其他使用者正在編輯哪個欄位。

如需詳細資訊，請參閱[管理記錄檢視](/help/quicksilver/planning/views/manage-record-views.md)。

當您在分組或子分組中的最後一個記錄之後新增記錄時，Workfront會自動更新新記錄的分組中包含的欄位。 如有需要，您可以手動編輯這些欄位，記錄可能會從分組中移除。

如需詳細資訊，請參閱[建立記錄](/help/quicksilver/planning/records/create-records.md)。

{{step1-to-planning}}

1. 按一下您要編輯其記錄的工作區

   工作區隨即開啟，且記錄型別會顯示為卡片。
1. 按一下記錄型別卡。

   記錄型別頁面隨即開啟。
1. （視條件而定）按一下表格檢視的索引標籤，或按一下&#x200B;**+檢視**&#x200B;以建立表格檢視。 表格檢視應該是預設檢視，除非您上次存取記錄型別時，已在其他型別的檢視中檢視該記錄型別。

   與所選記錄型別相關聯的記錄會顯示在表格檢視中。

1. （選擇性）按一下搜尋方塊並新增關鍵字，以尋找您要編輯的記錄。

   <!--
    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for records:
    >
    >* CTRL+K for Windows
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)
    -->

   <!--update the screen shot above-->

1. 在記錄列內按一下，開始編輯有關內嵌記錄的資訊。

   ![使用格式化表格檢視編輯記錄段落欄位](assets/edit-record-paragraph-field-with-formatting-table-view.png)

   >[!TIP]
   >
   >  您無法編輯下列欄位的資訊，因為這些欄位是唯讀欄位，且Workfront會自動更新它們：
   >  
   >  * 透過連線記錄型別和新增的查閱欄位建立的連線查閱欄位。 如需詳細資訊，請參閱[連線記錄型別](/help/quicksilver/planning/architecture/connect-record-types.md)。
   >  * 下列型別的欄位：「建立者」、「建立日期」、「上次修改者」、「上次修改日期」、「公式」欄位。

1. （選擇性和條件式）編輯「段落型別」欄位時，請使用下列&#x200B;**RTF格式**&#x200B;格式選項：

   * 粗體
   * 斜體
   * 底線
   * 新增連結
   * 新增專案符號清單
   * 新增編號清單

   <!--update screen shot at release of new rich test box and move it below the next step-->

   段落欄位![&#128279;](assets/rich-text-toolbar-on-paragraph-field.png)上的RTF文字工具列

   <!--
    1. <span class="preview">(Optional) Click the **Expand** icon ![Expand icon](assets/expand-icon.png) in the upper-right corner of the rich-text editing box to enlarge it, add your changes, then click **Save**.</span>
    -->

1. （選擇性）連按兩下連線的記錄欄位，以將連線的記錄或物件新增至其他記錄。 如需詳細資訊，請參閱[連線記錄](/help/quicksilver/planning/records/connect-records.md)。
1. 在鍵盤上按&#x200B;**Enter**，或按一下資料列外部以儲存變更。 變更會自動儲存。 **已儲存**&#x200B;指標會短暫顯示在表格檢視的右上角，顯示變更已儲存。

1. （選擇性）若要將某個欄位的資訊複製並貼到另一個欄位，請執行下列任一項作業：

   * 複製一個欄位的一或多個現有值，然後將它們貼到另一個記錄上相同型別的欄位中
   * 按一下欄的欄標題以選取並複製它，然後按一下其他欄的欄標題並貼上複製欄的內容。 欄必須包含類似的欄位型別。
   * 按住Shift鍵，按一下選取表格中的數列，複製選取列中的資訊，然後按一下其他列，然後將選取的資訊貼到新列中，接著再貼上後續的列。 預覽環境中無法執行此操作。
   * 複製一個儲存格的資訊，然後選取多個儲存格並在多個儲存格中貼上相同的資訊。 您可以選取多個儲存格，並在相鄰列和欄的多個儲存格中貼上相同的資訊。
   * Select位於現有儲存格的右下角，其中包含您要複製的資訊，然後拖放至您想要貼上相同資訊的相鄰儲存格。 所有儲存格都必須包含相同型別的資訊。

     ![可拖曳的右下角，用於複製貼上資料表檢視](assets/dragable-lower-right-corner-for-copy-paste-in-table-view.png)

   * 從外部來源複製一或多個儲存格（例如，Excel檔案），然後將其貼到下列其中一個欄位型別中：

     * 人員欄位。 僅支援具有一個值的欄位。
     * 文字欄位。
     * Select欄位。
     * 數字、百分比和貨幣欄位。

   您無法從外部來源複製資訊，並將其貼到任何其他欄位型別中，包括Workfront或其他應用程式的連線欄位。

   <!--
    * Workfront Planning connection fields.  
        This is not possible in the Preview environment.
    -->


   >[!NOTE]
   >
   >考慮以下事項：
   >
   >* 使用下列鍵盤快速鍵來複製和貼上資訊：
   >   * 複製： CTRL + C (⌘ + C （適用於Mac）
   >   * 貼上： CTRL + V (⌘ + V for Mac)
   >
   >* 您無法複製並貼上記錄詳細資訊頁面中的欄位值。 只有在記錄型別的表格檢視中才支援此功能。
   >* 您無法複製和貼上下列欄位型別的欄位值：
   >
   >    * 在連線記錄型別時建立的查詢欄位。 您可以複製並貼上連結的記錄欄位。 如需詳細資訊，請參閱[連線記錄型別](/help/quicksilver/planning/architecture/connect-record-types.md)。
   >    * 下列型別的欄位：建立者、建立日期、上次修改者、上次修改日期
   >* 當您複製並貼上連線欄位或選取欄位值時，複製的值必須首先存在於Workfront Planning中。

1. （可選）使用下列鍵盤快速鍵來復原或重做編輯或複製和貼上記錄資訊：

   * CTRL + Z （⌘ + Z代表Mac）可復原變更
   * 按CTRL + Shift + Z （⌘ + Shift + Z代表Mac）以重做變更

   >[!TIP]
   >
   >您可以在一列中多次使用鍵盤快速鍵來復原多項變更。

1. （選擇性）按一下記錄名稱右側的&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)，然後從下列選項中選擇：

   * **檢視**&#x200B;或&#x200B;**在新索引標籤中開啟**：這會開啟記錄頁面。
   * **複製連結**：複製記錄頁面的連結。
   * **編輯縮圖**：若要新增縮圖至記錄。
     如需詳細資訊，請參閱[新增縮圖至記錄](/help/quicksilver/planning/records/add-thumbnails-to-records.md)。
   * **重複**：這會建立記錄的相同重複。
   * **在上方插入記錄/在下方插入記錄**：新增資料列，以便新增記錄。 預覽環境中無法執行此操作。
   * **刪除**：刪除記錄。 刪除的記錄會儲存在「最近刪除」方塊中最長30天。


### 在記錄型別的時間軸檢視中編輯記錄

<!--add another step about drag and drop here when that is available-->

1. 在時間軸檢視中開啟記錄型別頁面。 如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

1. 暫留在記錄列的末端，按一下，將其邊界拖放到另一個日期。 這會自動更新記錄的開始或結束日期。

   時間軸檢視上的![左端列調整大小](assets/left-end-bar-handle-to-resize-timeline-view.png)

1. 按一下並保留記錄列，然後將其拖放到另一個位置以更新其時間軸和日期。 記錄的開始和結束日期會自動更新。

   >[!IMPORTANT]
   >
   >當您為記錄選擇的開始和結束日期為唯讀時，您無法拖放記錄列的結尾，也無法拖放記錄至另一個日期。 例如，當對記錄的「開始」和「結束」日期使用查閱或公式欄位時，不能在時間軸檢視中調整記錄大小或重新放置記錄。<!--this also repeats in Considerations and in editing in the calendar view; also update there, if this changes-->

1. 按一下記錄列以開啟其詳細資訊區域並編輯所有欄位。

   如需詳細資訊，請參閱本文中的[在檢視中編輯記錄預覽的記錄](#edit-a-record-from-the-records-preview-in-a-view)區段。

### 在記錄型別的行事曆檢視中編輯記錄

1. 在行事曆檢視中開啟記錄型別頁面。 如需詳細資訊，請參閱[管理行事曆檢視](/help/quicksilver/planning/views/manage-the-calendar-view.md)。
1. （視條件而定）在行事曆檢視中，將滑鼠游標停留在記錄列的末端，然後按一下，將其邊界拖放至另一個日期。 這會自動更新記錄的開始或結束日期。

   ![行事曆檢視上的左側列要調整大小](assets/left-end-bar-handle-to-resize-calendar-monthly-view.png)

1. 按一下並保留記錄列，然後將其拖放到另一個位置以更新其時間軸和日期。 記錄的開始和結束日期會自動更新。

   >[!IMPORTANT]
   >
   >當您為記錄選擇的開始和結束日期為唯讀時，您無法拖放記錄列的結尾，也無法拖放記錄至另一個日期。 例如，當針對記錄的「開始」和「結束」日期使用查閱或公式欄位時，您無法調整行事曆檢視中的記錄大小或重新放置記錄。<!--this also repeats in Considerations and in editing in the timeline view; also update there, if this changes-->

1. 按一下記錄列以開啟其詳細資訊區域並編輯所有欄位。

   如需詳細資訊，請參閱本文中的[在檢視中編輯記錄預覽的記錄](#edit-a-record-from-the-records-preview-in-a-view)區段。

### 在檢視中從記錄預覽編輯記錄

{{step1-to-planning}}

1. 按一下您要編輯其記錄的工作區

   工作區隨即開啟，且記錄型別會顯示為卡片。

1. 按一下記錄型別卡。

   記錄型別頁面隨即開啟。

1. 從任何型別的檢視中，按一下記錄

   或

   從表格檢視中，按一下第一欄中的&#x200B;**開啟詳細資料**&#x200B;圖示![在表格名稱欄位中開啟詳細資料圖示](assets/open-details-icon-in-table-name-field.png)。 記錄的預覽會在檢視中開啟。

   ![詳細資訊方塊](assets/details-box.png)

1. （選擇性）按一下記錄標題右側的&#x200B;**更多**&#x200B;功能表，然後按一下&#x200B;**重新命名**。 這會更新顯示為記錄標題的欄位。

   記錄的標題是在表格檢視中檢視時，記錄的主要欄位。 如需詳細資訊，請參閱[主要欄位概述](/help/quicksilver/planning/fields/primary-field-overview.md)。

1. 開始編輯記錄預覽中的欄位資訊。

   >[!TIP]
   >
   >  您無法編輯下列欄位的資訊，因為這些欄位是唯讀欄位，且Workfront會自動更新它們：
   >  
   >  * 透過連線記錄型別建立的其他記錄中的查閱欄位。 如需詳細資訊，請參閱[連線記錄型別](/help/quicksilver/planning/architecture/connect-record-types.md)。
   >  * 下列型別的欄位：「建立者」、「建立日期」、「上次修改者」、「上次修改日期」、「公式」欄位。

1. （可選）按一下記錄名稱左側的顏色圓圈以變更記錄顏色。
建立記錄時，系統會自動為記錄指定顏色。 按一下「**色票**」或「**自訂**」以選取新顏色。

1. （選擇性）按一下&#x200B;**新增封面**，將封面影像新增到記錄中。 如需詳細資訊，請參閱[新增封面影像至記錄](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)。

1. （選擇性）將滑鼠停留在縮圖圖示上，然後按一下&#x200B;**更多** ![更多功能表](assets/more-menu.png) > **編輯縮圖**&#x200B;以新增縮圖影像。 如需詳細資訊，請參閱[新增縮圖至記錄](/help/quicksilver/planning/records/add-thumbnails-to-records.md)。

   Workfront會自動儲存您的變更。

1. （選擇性）按一下記錄預覽方塊右上角的&#x200B;**即時指標** ![即時指標圖示](assets/real-time-indicator-icon.png)，然後啟用&#x200B;**顯示共同作業人員**&#x200B;設定以醒目提示其他人即時編輯的欄位。

   此區域會顯示同時存取記錄的所有使用者的名稱和頭像。

   停用此設定時，顯示圖片和名稱會列在即時指標區域中，而且不會反白顯示正在編輯的欄位。

   ![即時指標展開的記錄預覽方塊](assets/real-time-indicator-expanded-record-preview-box.png)

1. （選擇性）按一下記錄詳細資料頁面![&#128279;](assets/export-icon-in-record-details-page.png)中的&#x200B;**匯出**&#x200B;功能表匯出圖示，以匯出記錄的詳細資料。 如需詳細資訊，請參閱[匯出記錄的詳細資料](/help/quicksilver/planning/records/export-the-record-page.md)。

1. （選擇性）按一下記錄預覽右上角的&#x200B;**在新索引標籤中開啟**&#x200B;圖示![在新索引標籤圖示中開啟詳細資料](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it-->，以在新索引標籤中開啟記錄的頁面。 繼續編輯記錄，如本文中[從記錄頁面](#edit-a-record-from-the-records-page)區段編輯記錄。

### 從記錄的頁面編輯記錄

{{step1-to-planning}}

1. 按一下您要編輯其記錄的工作區

   工作區隨即開啟，且記錄型別會顯示為卡片。

1. 按一下記錄型別卡。

   記錄型別頁面隨即開啟。

1. 執行下列其中一項：

   * 從任何檢視存取記錄的預覽，如本文中[在檢視中編輯記錄預覽](#edit-a-record-from-the-records-preview-in-a-view)區段中所述，然後按一下&#x200B;**在新索引標籤中開啟**&#x200B;圖示![在記錄預覽右上角的新索引標籤中開啟詳細資料](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it-->，以在新索引標籤中開啟記錄的頁面。

   * 在&#x200B;**表格**&#x200B;檢視中，暫留在記錄名稱上，然後按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**檢視**

     ![記錄列](assets/contextual-menu-for-record-row.png)的內容相關功能表

     記錄頁面隨即開啟。

     ![詳細資料頁面](assets/details-page.png)

1. （選擇性）按一下記錄標題右側的&#x200B;**更多**&#x200B;功能表，然後按一下&#x200B;**重新命名**。 這會更新顯示為記錄標題的欄位。

   記錄的標題是在表格檢視中檢視時，記錄的主要欄位。 如需詳細資訊，請參閱[管理資料表檢視](/help/quicksilver/planning/views/manage-the-table-view.md)。

1. 按一下記錄頁面上的任何可編輯欄位以進行編輯。

   >[!TIP]
   >
   >  您無法編輯下列欄位的資訊，因為這些欄位是唯讀欄位，且Workfront會自動更新它們：
   >  
   >  * 透過連線記錄型別建立的連結欄位。 如需詳細資訊，請參閱[連線記錄型別](/help/quicksilver/planning/architecture/connect-record-types.md)。
   >  * 下列型別的欄位：「建立者」、「建立日期」、「上次修改者」、「上次修改日期」、「公式」欄位。

1. （選擇性）按一下顯示任何欄位右側的資訊圖示，以檢視欄位說明。
1. （可選）按一下記錄名稱左側的顏色圓圈以變更記錄顏色。
建立記錄時，系統會自動為記錄指定顏色。 按一下「**色票**」或「**自訂**」以選取新顏色。

   ![記錄詳細資訊方塊的檢色器方塊](assets/color-picker-box-for-record-color-in-details-page.png)

1. （選擇性）按一下「**新增封面**」以將封面影像新增至記錄

   或

   將滑鼠停留在現有的封面影像上，然後按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png) > **上傳**，為記錄新增封面影像。

   如需詳細資訊，請參閱[新增封面影像至記錄](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)。

1. （選擇性）將滑鼠停留在現有的縮圖上，或是&#x200B;**縮圖圖示** ![詳細資料頁面上的「錄製縮圖」圖示](assets/record-thumbnail-icon-on-details-page.png)，然後按一下&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png) > **編輯縮圖**&#x200B;以新增記錄的縮圖。

   如需詳細資訊，請參閱[新增縮圖至記錄](/help/quicksilver/planning/records/add-thumbnails-to-records.md)。

   Workfront會自動儲存您的變更。

1. （選擇性）按一下記錄頁面右上角的&#x200B;**即時指標** ![即時指標圖示](assets/real-time-indicator-icon.png)，然後啟用&#x200B;**顯示共同作業人員**&#x200B;設定以醒目提示其他人即時編輯的欄位。

   此區域會顯示同時存取記錄的所有使用者的名稱和頭像。

   停用此設定時，顯示圖片和名稱會列在即時指標區域中，而且不會反白顯示正在編輯的欄位。

   ![即時指標展開的記錄預覽方塊](assets/real-time-indicator-expanded-record-preview-box.png)

1. （選擇性）按一下記錄詳細資料頁面![&#128279;](assets/export-icon-in-record-details-page.png)中的&#x200B;**匯出**&#x200B;功能表匯出圖示，以匯出記錄的詳細資料。 如需詳細資訊，請參閱[匯出記錄的詳細資料](/help/quicksilver/planning/records/export-the-record-page.md)。


## 在Planning區段中編輯Workfront物件的記錄

將記錄與Workfront物件連線後，您可以在Workfront中編輯物件的Planning區段中的Workfront Planning記錄。

如需詳細資訊，請參閱[管理來自Workfront物件的記錄連線](/help/quicksilver/planning/records/manage-records-in-planning-section.md)。

## 更新其值時編輯單選或多選欄位設定

<!--some of this information is also available in Edit fields article - update both when necessary-->

當您更新單選或多選欄位中的資訊時，可以將新選擇新增到欄位中，而無需編輯欄位。

>[!IMPORTANT]
>
>本節中說明的功能只能在表格檢視中使用。 無法用於顯示單選或多選欄位的任何其他區域。

**範例**

您可能會有一個名為「狀態」的單選欄位，其選項為「新增」和「已關閉」，而且您要為「進行中」狀態新增選項。 您可以執行下列其中一項作業來新增選擇：

* 編輯欄位。 如需詳細資訊，請參閱[編輯欄位](/help/quicksilver/planning/fields/edit-fields.md)
* 在表格檢視中編輯記錄時新增選項，如下所述。

若要在編輯記錄時新增選擇至現有的選取欄位：

1. 移至記錄型別頁面並開啟表格檢視。
1. 新增您要在表格檢視中新增選擇的單一或多重選取欄位作為新欄。 如需詳細資訊，請參閱[建立欄位](/help/quicksilver/planning/fields/create-fields.md)。
1. 連按兩下欄位的儲存格，開始內嵌編輯欄位。
1. 輸入您要新增的選擇名稱，然後按一下[新增選擇]。**&#x200B;**

   ![在表格檢視中的單一選取欄位中新增選項](assets/add-choice-in-table-view-for-single-select-field.png)

   新選項會立即新增至單選欄位。

   每個選擇也會新增一個選擇值。 您可以在API呼叫或其他整合中使用選擇值。 如需詳細資訊，請參閱[建立欄位](/help/quicksilver/planning/fields/create-fields.md)。


