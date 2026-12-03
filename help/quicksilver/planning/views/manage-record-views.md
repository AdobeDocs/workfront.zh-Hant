---
title: 管理記錄檢視
description: 使用Adobe Workfront Planning時，您可以在表格、時間軸或行事曆檢視中顯示記錄。 本文說明如何建立檢視及編輯現有檢視。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '1653'
ht-degree: 1%
---
# 管理記錄檢視

<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>


{{planning-important-intro}}

在Adobe Workfront Planning區域中選取記錄型別後，您就可以以各種方式顯示該型別的所有記錄。

您可以檢視幾種格式的記錄，讓您以最適合自己的方式靈活地探索和瞭解資訊。 無論您想要結構化概觀、依時間順序的內文、以日期為基礎的版面，還是簡單的可捲動清單，每個檢視都提供獨特的視角。

您可以在下列檢視中檢視記錄：

* 表格

  如需詳細資訊，請參閱[管理資料表檢視](/help/quicksilver/planning/views/manage-the-table-view.md)。

* 時間軸

  如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

* 行事曆

  如需詳細資訊，請參閱[管理行事曆檢視](/help/quicksilver/planning/views/manage-the-calendar-view.md)。

* 清單

  您可以在清單檢視的「連線記錄」頁面中檢視記錄。

  >[!IMPORTANT]
  >
  >您無法將清單檢視套用至記錄型別頁面上的記錄清單。 您只能將記錄之「已連線」記錄頁面中的清單檢視套用至已連線專案的清單。<!--this will change-->

  如需詳細資訊，請參閱下列文章：

  * [將「連線的記錄」頁面新增至記錄](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [管理清單檢視](/help/quicksilver/planning/views/manage-the-list-view.md)

本文說明有關記錄檢視的下列資訊：

* [建立及編輯檢視](#create-or-edit-record-views)
* [在檢視中啟用即時狀態指標](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

如需有關管理Workfront Planning記錄檢視的詳細資訊，另請參閱下列文章：

* [刪除記錄檢視](/help/quicksilver/planning/views/delete-record-views.md)
* [複製記錄檢視](/help/quicksilver/planning/views/duplicate-record-views.md)
* [共用檢視](/help/quicksilver/planning/access/share-views.md)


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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td><p>工作流程指示燈或更高</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p> Planning Standard建立和刪除檢視</p>
   <p>Planning貢獻者或更高版本以更新檢視元素</p>
   <p><b>附註</b><p>
   <p>並非所有客戶都擁有Planning貢獻者授權</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> <p>擁有Workflow和Planning套件時，您必須將Workflow和Planning授權型別新增到存取層級</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td>   <p>管理檢視的許可權</p>  
   <p>檢視許可權以暫時變更檢視設定或複製檢視</p> </td> 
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
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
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
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## 使用記錄檢視時的注意事項

* Workfront Planning中的檢視是記錄型別專屬檢視。 您不能將相同的檢視套用至兩種不同的記錄型別。
* 您建立的檢視只對您和共用檢視的使用者可見。
* 當您修改或刪除檢視時，該檢視會被修改並刪除，以供擁有該檢視許可權的所有使用者使用。
* 每位使用者最多可建立100個檢視。 您可以為記錄型別顯示100個以上的檢視，但一個使用者只能建立100個檢視。
* 雖然某些檢視元素可以套用至相同記錄的多個檢視，但它們對每個記錄檢視都是獨一無二的：

  * 篩選器
  * 排序（適用於表格檢視）
  * 列顏色（用於表格檢視）
  * 欄位（適用於表格檢視）
  * 劃分（適用於時間表檢視）
  * 分組（針對表格和時間表檢視）
  * 長條圖外觀（適用於時間軸和行事曆檢視）
  * 列高（適用於表格和每月行事曆檢視）

  例如，在表格檢視中建立篩選時，篩選結果只會在選取的檢視（表格檢視）中顯示，而不會在與記錄型別關聯的所有檢視中顯示。

  >[!TIP]
  >
  >某些檢視元素並非對所有檢視都可用。

<div class="preview">

* 依預設，記錄檢視會整理在以下區段中：

  * **我的檢視**：您建立的檢視。
  * **共用的檢視**：其他人與您共用的檢視。
  * **系統檢視**：系統建立的檢視。 系統檢視僅適用於清單檢視。

  您無法重新命名修改預設檢視區段。

* 您可以為檢視建立自訂區段，並將您的檢視或與您共用的檢視移至自訂區段。 您無法將系統檢視移至自訂檢視。

</div>


## 記錄檢視之間的相似之處和差異

下表顯示表格、時間表與行事曆檢視之間的異同：

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| 功能 | 表格檢視 | 時間軸檢視 | 行事曆檢視 | 清單檢視 |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| 以表格格式顯示記錄 | ✓ |              | | ✓ |
| 將所有欄位顯示為表格或清單中的欄 | ✓ |              |    | ✓ |
| 隱藏或顯示欄位 | ✓ |               |    | ✓ |
| 編輯每個記錄的欄位值 | ✓ |               |             | ✓ |
| 在檢視中將記錄新增為新列 | ✓ |               |        | ✓ |
| 在檢視中新增欄位作為新欄 | ✓ |               |         | ✓ |
| 從外部清單複製列並將它們貼到表格中 | ✓ |               |          | ✓ |
| 在時間軸中顯示記錄 |            | ✓ |             |  |
| 篩選記錄 | ✓ | ✓ | ✓ | ✓ |
| 顯示行事曆上的記錄 |           |              | ✓ |  |
| 群組記錄 | ✓ | ✓ |  |  |
| 排序記錄 | ✓ |              |  | ✓ |
| 色彩代碼記錄 | ✓ | ✓ | ✓ |  |
| Color-code分組 |           | ✓ |  |  |
| 搜尋特定記錄 | ✓ | ✓ |  | ✓ |
| 與其他人共用檢視 | ✓ | ✓ | ✓ | ✓ |
| 從檢視開啟記錄頁面 | ✓ | ✓ |    | ✓ |
| 依年份和季度顯示記錄 |           | ✓ |    |  |
| 依月份顯示記錄 |           | ✓ | ✓ |  |
| 按周顯示記錄 |           |               | ✓ |  |
| 從檢視匯出資訊 | ✓ |               |    |  |
| 以全熒幕顯示 | ✓ | ✓ | ✓ |  |
| 在檢視中建立記錄 | ✓ | ✓ | ✓ | ✓ |
| 依其連線劃分記錄 |          | ✓ |    |  |
| 複製或複製檢視 | ✓ | ✓ | ✓ | ✓ |
| <span class="preview">檢視自訂部分</span> | ✓ | ✓ | ✓ | ✓ |

## 建立或編輯檢視 {#create-or-edit-views}

本節中的資訊適用於下列檢視型別：

* 表格
* 時間軸
* 行事曆

如需有關清單檢視的資訊，請參閱[管理清單檢視](/help/quicksilver/planning/views/manage-the-list-view.md)。

{{step1-to-planning}}


1. 按一下工作區的卡片。

   工作區隨即開啟，且記錄型別會顯示為卡片。

1. 按一下記錄型別卡。

   記錄型別頁面隨即開啟。

   依預設，選取型別的所有記錄都會顯示在表格檢視中。

1. 按一下目前檢視名稱旁邊的下拉式清單圖示![下拉式清單圖示](assets/drop-down-icon.png)，然後按一下&#x200B;**+新增檢視**。

1. 來自下列檢視型別的Select：

   * 表格
   * 時間軸
   * 行事曆

1. 選擇檢視型別，然後按一下[建立]。**&#x200B;** 新檢視已新增至&#x200B;**我的檢視**&#x200B;區段</span>中的下拉式功能表<span class="preview">。

   <span class="preview">共用檢視列在&#x200B;**共用檢視**&#x200B;區段下。</span>

   >[!TIP]
   >
   >建立記錄型別時，預設也會建立表格檢視。
   >
   >若要建立時間表或行事曆檢視，您為其建立檢視的記錄型別必須至少有兩個日期欄位。
   >
   >否則，「時間軸」和「行事曆」選項會變暗。
   >  

   ![建立檢視方塊](assets/create-view-box.png)


1. <span class="preview">（選擇性）從您建立或與您共用的檢視中，暫留在檢視名稱上，然後按一下&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png) > **移至區段** >選擇區段以將檢視移至另一個區段</span>

   <span class="preview">或</span>

   <span class="preview">按一下&#x200B;**新增節**&#x200B;以建立節。</span>

   <span class="preview"> **新區段**&#x200B;方塊開啟。</span>

1. <span class="preview">（條件式）在&#x200B;**新增區段**&#x200B;方塊中，新增區段名稱，然後按一下&#x200B;**建立**。</span>

   <span class="preview">![檢視的新區段方塊](assets/new-section-box-with-create-button.png)</span>

   <span class="preview">您選取的檢視會放置在新的區段下。 您可以隨時在區段之間移動檢視。</span>

   <span class="preview">您建立的區段只會顯示給您。 其他使用者可以建立自己的區段。</span>

1. <span class="preview"> （選擇性）將游標暫留在區段名稱上，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png)，然後按一下&#x200B;**重新命名**&#x200B;以重新命名區段。</span>

1. （選擇性）若要編輯現有檢視，請按一下目前檢視名稱右側的下拉式功能表，然後在&#x200B;**搜尋**&#x200B;欄位中輸入檢視名稱，然後在鍵盤上按Enter鍵。

   >[!TIP]
   >
   >您可以使用下列鍵盤組合，從任何Workfront Planning頁面開啟全域搜尋方塊並搜尋檢視：
   >
   >* Windows版CTRL+K
   >* 適用於Mac的⌘+K
   >
   >![全域搜尋方塊](assets/global-search-box.png)

1. （可選）從檢視下拉式功能表中，依您的偏好順序拖放檢視。

   ![記錄型別清單中的檢視型別下拉式清單](assets/view-types-drop-down-from-record-type-list.png)

1. （視條件而定）建立時間表或行事曆檢視時，按一下&#x200B;**下一步**。

   依預設，Workfront會提供下列其中一個檢視名稱：

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   數字是自動產生的增量。

1. （視條件而定）對於將在時間軸或行事曆檢視中顯示的記錄，Select會提供&#x200B;**開始**&#x200B;和&#x200B;**結束日期**。

   >[!NOTE]
   >
   >    您可以從記錄日期欄位中選取，或從連線的記錄或物件型別中查詢日期欄位。
   >
   >連線記錄型別時，當您選取查閱欄位時，必須為日期欄位使用彙總（MAX或MIN）。 僅新增彙總可讓您使用連線的日期作為時間軸和行事曆檢視的開始和結束日期。
   >
   >如需詳細資訊，請參閱[連線記錄型別](/help/quicksilver/planning/architecture/connect-record-types.md)。

1. 按一下「**建立**」。

   檢視會顯示為新標籤。 檢視會以建立或與您共用的時間順序顯示。
1. （選擇性）按一下最後一個檢視旁的&#x200B;**更多**&#x200B;功能表![更多向下插入符號圖示檢視](assets/more-caret-down-icon-views.png)，以顯示所選記錄型別的所有檢視。

1. （選擇性）若要在建立檢視後重新命名，請按一下檢視下拉式功能表，然後按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-menu.png) > **重新命名**&#x200B;以更新檢視名稱

   或

   連按兩下檢視名稱，然後開始輸入新名稱。 <!--ensure there is not another saving step here?!-->

1. （選擇性）按一下&#x200B;**全熒幕**&#x200B;圖示![開啟全熒幕圖示](assets/open-full-screen-icon.png)以全熒幕開啟任何檢視，然後按一下&#x200B;**退出全熒幕**&#x200B;圖示![退出全熒幕圖示](assets/exit-full-screen-icon.png)或鍵盤上的Escape以退出全熒幕。

1. （可選）若要管理特定型別的檢視，請參閱下列文章：

   * [管理表格檢視](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [管理行事曆檢視](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## 在檢視中啟用即時顯示狀態指示器

您可以依照檢視中的即時狀態指示器，檢視其他使用者是否與您同時編輯記錄。

>[!NOTE]
>
>您無法在清單檢視中檢視即時顯示狀態指示器。

根據預設，當您編輯記錄資訊的同時，其他使用者的頭像會顯示在所有記錄檢視的右上角。

當您顯示表格檢視時，也可以檢視另一個使用者在您檢視記錄時正在編輯的欄位。

如需詳細資訊，請參閱[管理資料表檢視](/help/quicksilver/planning/views/manage-the-table-view.md)。



<!--## Add a view as a favorite - this is not possible yet-->
