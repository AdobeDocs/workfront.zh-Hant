---
navigation-topic: get-started-with-workfront
title: 使用增強型清單
description: 增強型清單使用表格格式來顯示清單專案，而且它們具有與標準清單不同的外觀和風格。
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d8cb4b6666f9b113ebe1b085e0045fd1090f6b8d
workflow-type: tm+mt
source-wordcount: '3716'
ht-degree: 1%
---
# 使用增強型清單

{{preview-fast-release-general}}

Adobe Workfront的部分割槽域提供增強型清單。 這些清單使用表格格式來顯示清單專案，並且它們具有與標準清單不同的外觀和感覺。 也增強了檢視管理，包括篩選、分組、管理欄和搜尋。

如需有關標準清單的資訊，請參閱[開始使用Adobe Workfront中的清單](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md)。

>[!NOTE]
>
>每個增強型清單的設定方式可能有所不同，以協助您顯示所需的資料。 並非每個清單都會使用本文所述的所有功能，有些清單可能會有僅適用於該清單的特殊功能。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto">
 <col> 
 <col>
 <tbody> 
  <tr> 
   <td>Adobe Workfront 封裝</td> 
   <td><p>任何</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront授權</td> 
   <td>
   <p>投稿人或以上</p>
   <p>要求或更高版本</p></td>
  </tr>
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用增強型清單的物件

以下是一些型別的Workfront物件清單，這些清單使用增強型清單格式，以及在您有權檢視物件時預設會顯示這些清單的一些區域。

>[!NOTE]
>
>此清單並不完整。 這些物件清單中的每一份也都會出現在報表或儀表板上。 例如，請求報告或包含請求報告的儀表板也會顯示請求清單。

| Workfront清單 | 物件清單的位置 |
| --- | --- |
| 優先順序 | <ul><li>首頁>選取左側功能表中的「優先順序」圖示</li><li>主要功能表>優先順序</li></ul> |
| 請求清單 | <ul><li>主要功能表>請求（僅限新體驗）</li><li>首頁上的我的請求Widget</li></ul> |
| 設定中的狀態、優先順序、嚴重性、條件和匯率清單 | <ul><li>設定>專案偏好設定>狀態</li><li>設定>專案偏好設定>優先順序</li><li>設定>專案偏好設定>嚴重程度</li><li>設定>專案偏好設定>條件</li><li>設定>專案偏好設定>匯率</li></ul> |
| 更新摘要中的動作和追蹤欄位清單 | <ul><li>設定>介面>更新摘要>追蹤的欄位索引標籤</li> <li>設定>介面>更新摘要>動作標籤</li></ul> |
| 計分卡清單 | 設定>計分卡 |
| 風險型別清單 | 設定>風險型別 |
| 費率卡上的職務角色和費率清單 | 設定>費率卡>選取費率卡>職務角色與費率 |
| 位置清單 | 設定>位置 |
| 翻譯清單 | 設定>本地化 |
| 整合清單 | <ul><li>設定>檔案> SharePoint整合</li><li>設定>檔案>自訂整合</li><li>設定>檔案> Experience Manager Assets</li></ul> |
| <span class="preview">配置範本清單</span> | <span class="preview">設定>介面>配置範本</span> |
| <span class="preview">事件通知清單</span> | <ul><li><span class="preview">設定>電子郵件>通知>事件通知</span></li><li><span class="preview">群組詳細資料頁面>事件通知</span></li></ul> |
| 報告清單 | 主要功能表>報表（**使用可共用資料夾**&#x200B;必須開啟） |
| 佇列主題、主題群組及路由規則的清單 | <ul><li>專案或範本>佇列主題</li><li>專案或範本>主題群組</li><li>專案或範本>路由規則</li></ul> |
| 快照清單 | 專案>快照 |
| 計費的資源清單 | 專案>計費資源 |
| 前置任務清單 | 設定>任務或範本任務>前置任務 |
| 在任務中新增進階指派 | 任務>工作總攬>進階 |
| 檔案的所有版本檢視 | 專案>檔案>檔案詳細資訊>所有版本 |
| 面板管理員檢視 | 面板>管理員檢視 |
| Adobe雲端儲存空間上的檔案 | 專案，任務，問題，投資組合，方案，範本，範本任務>檔案 |
| 案例計畫<!--and initiatives-->的清單 | 主要功能表>案例 |
| 目標和進度指標清單 | <ul><li>主要功能表>目標</li><li>主要功能表>目標>進度指示器</li></ul> |
<!--
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## 將專案新增至增強型清單

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

請根據您檢視的增強型清單，執行下列任一項作業：

1. 按一下清單右上角的&#x200B;**新增**&#x200B;或&#x200B;**新增**&#x200B;藍色按鈕。 此選項會開啟對話方塊，您可以在其中輸入資訊。 資料會儲存為表格中的新列。

   或

1. 按一下清單底部的&#x200B;**新列**。 此選項會將新的一列新增至表格。 在儲存格中連按兩下以輸入資訊。 每個儲存格代表清單專案的欄位。 欄位必須先存在，您才能在清單中看到它們。

   增強型清單支援這些欄位型別：

   * 單行文字：您可以輸入有限的英數字元資訊。
   * 數字：您必須以數字格式輸入資訊。
   * 貨幣：您必須以數字格式輸入資訊，並在其前面加上貨幣符號。
   * 日期：使用行事曆來選取日期。
   * 日期與時間：使用行事曆來選取日期與時間。
   * 單選或多選下拉式清單：從下拉式選單中選取Select一或多個選項。 如果清單支援，當找不到結果時，您可以直接從下拉式清單中建立新選項。
   * 預先輸入：輸入現有物件的名稱（例如群組或專案的名稱），然後從建議清單中選擇名稱。
   * 段落：您可以輸入多行英數字元資訊。
   * 受指派人（一或多個）：Select一或多個使用者作為清單專案的受指派人。
   * 檢色器：從檢色器選擇顏色，或輸入代碼，例如十六進位或RGB。

   「受託人」、「單選」下拉式清單及「多選」下拉式欄位支援下列鍵盤指令：

   * 使用鍵盤上的向上和向下箭頭在專案清單中移動。
   * 按空格鍵以選取專案。
   * 按下Delete鍵以移除選取的專案。

   >[!NOTE]
   >
   >每個欄位型別都有自己的編輯選項。 有些欄位可能是唯讀的。
   >
   >請注意，並非所有清單都支援所有欄位型別。

![增強型清單範例](assets/glist-exchange-rates.png)

## 編輯內嵌專案

有些增強型清單可讓您內嵌編輯物件。 當您編輯清單中顯示的物件資訊時，物件會立即更新。

在清單上：

1. 找到您要編輯的專案，然後在清單中的任何欄位中按一下。
1. 編輯此儲存格內的資訊，然後按Enter。
1. 按Tab鍵移至下一個可編輯的儲存格。
1. 修改完所有儲存格後，請按Enter儲存變更。

![編輯內嵌增強型清單](assets/edit-enhanced-list-inline.png)

## 使用動作列編輯專案

您可以使用增強型清單中的動作列來編輯清單中的專案。 並非所有動作列都包含相同的選項。 此外，有些清單可能不允許您選取專案，而且動作列無法使用。

1. Select增強型清單中專案旁的核取方塊。

   動作列會顯示在畫面底部。

   >[!NOTE]
   >
   >根據您編輯的清單，您可以選取一個或多個專案來使用動作列。

1. 按一下列上的動作以編輯專案。 您可以選擇的動作範例包括：

   * 檢視
   * 編輯
   * 刪除
   * 複製
   * 移至資料夾
   * 共用

   如果選取的專案沒有可用的動作，動作列會顯示「沒有可用的動作」。

   ![動作列範例](assets/glist-action-bar-statuses.png)

1. 暫留在清單專案的主要欄位上，然後按一下&#x200B;**更多**&#x200B;功能表![更多功能表圖示](assets/more-icon.png)以檢視其他動作。 有些動作可能特定於該清單。

   >[!TIP]
   >
   >主要欄位會顯示在清單的第一欄。

   ![更多功能表範例](assets/glist-more-menu-priorities.png)

## 自訂欄

根據您在增強型清單中檢視的物件，您可以隱藏、顯示或重新排序清單中的欄。

1. 按一下清單上方的&#x200B;**欄**。

   ![顯示資料行範例](assets/display-columns-090126.png)

1. 使用切換來顯示或隱藏清單中的欄。

   您可以在搜尋方塊中搜尋欄。

1. 若要重新排序欄，請按一下&#x200B;**拖曳**&#x200B;圖示![拖曳圖示](assets/drag-icon.png)並將欄移至您想要的位置。 移動欄會自動變更清單。

   >[!NOTE]
   >
   >主要欄位是清單中的第一欄。 它在第一個位置是固定的，您無法變更其欄。 如果欄數很大，則主要欄位會凍結在左側，當您水準捲動時，您永遠可以看到它。
   >
   >欄位名稱旁的圖示會顯示欄位型別，例如文字或日期欄位。

   當欄隱藏時，**欄**&#x200B;按鈕上會出現指示器。 當您重新排序欄時，指示器未出現。

   隱藏資料行的![指標](assets/glist-columns-hidden-indicator.png)

   有些清單也可讓您將欄本身拖放至偏好的順序。

### 重新命名欄

有些欄可讓您儲存欄標題的自訂名稱。

1. 將游標停留在欄上，然後按向下箭頭並選取&#x200B;**重新命名**。

   ![資料行](assets/glist-rename-or-sort-column.png)上的Select重新命名

1. 在&#x200B;**重新命名**&#x200B;對話方塊中，在&#x200B;**自訂標籤**&#x200B;欄位中輸入資料行的名稱，然後按一下&#x200B;**儲存**。

   新欄名稱會出現在清單中。

### 使用欄管理員新增和移除欄

您可以在某些增強型清單中使用&#x200B;**資料行管理員**，以輕鬆地新增及移除清單上的資料行。 您可以將已存在於Workfront中作為欄的系統欄位和自訂欄位新增或移除至增強型清單。

若要新增和移除欄：

1. 按一下表格右上角的+圖示以開啟&#x200B;**欄管理員**&#x200B;方塊。
1. 搜尋&#x200B;**可用**&#x200B;欄位中的現有物件欄位，然後按一下欄位名稱右側的+ ，以將其新增至&#x200B;**已選取**&#x200B;欄。
1. 按一下&#x200B;**已選取**&#x200B;欄中欄位右側的 — 以將其從清單中移除。

   >[!NOTE]
   >
   >部分欄位可能已修正且無法移除。

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. （選擇性）若要重新排序欄，請將游標停留在&#x200B;**選取的**&#x200B;區段中的欄名稱上，然後按一下&#x200B;**拖曳**&#x200B;圖示![拖曳圖示](assets/drag-icon.png)。 垂直移動欄以依序放置。
1. 按一下「**儲存**」。

   ![資料行管理員](assets/glist-column-manager.png)

   清單會根據您所做的選擇更新欄。

## 自訂列

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

若要檢視清單中的專案總數，請執行下列任一項作業：

* 在生產環境中：

  1. 開啟增強型清單。
  1. 捲動至清單底部。

     專案總數（考量了套用的任何篩選器）會顯示在清單的右下角。

<div class="preview">

* 在預覽環境中：

  1. 開啟增強型清單。
  1. 可用時，在清單的右上角，檢視快速搜尋方塊左邊的專案總數。
  1. （視條件而定）如果預設畫面上未顯示專案，請捲動頁面以顯示更多專案。

</div>

若要變更檢視中的列高：

1. 按一下增強型清單中的&#x200B;**列高**&#x200B;圖示![列高圖示](assets/row-height-icon.png)。

   這會更新列的垂直長度。 從下列選項中選擇:
   * 短
   * 標準。 這是預設選擇。
   * 媒體
   * 高

若要變更列的順序：

1. 將列拖放至您偏好的順序。

   >[!NOTE]
   >
   >如果您已套用排序，則無法手動變更列順序。

## 更新增強型清單元素

下列元素是增強型清單的元件：

* **檢視**：使用預設集設定定義清單中的欄、篩選器和群組
* **篩選器**：限制清單中顯示的資訊量
* **群組**：根據通用欄位組織清單專案
* **排序**：根據您識別特定欄位的順序排列清單中的專案
* **搜尋**：使用搜尋關鍵字快速尋找專案

### 套用和建立檢視

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

若要套用或建立檢視：

1. 按一下&#x200B;**檢視**&#x200B;下拉式清單，然後選取現有檢視以將其套用至清單

   或

   按一下&#x200B;**新檢視**&#x200B;以建立檢視。

1. （視條件而定）若要新增檢視，請輸入檢視的名稱，然後按一下[建立]。**&#x200B;**
1. （選用）隱藏、顯示或重新排列欄。 如需詳細資訊，請參閱[自訂增強型清單中的欄](#customize-columns-in-an-enhanced-list)。
1. （選用）篩選清單。 如需詳細資訊，請參閱[篩選增強型清單](#filter-items-in-an-enhanced-list)中的專案。
1. （選用）將清單中的專案分組。 如需詳細資訊，請參閱本文章的[增強型清單](#group-items-in-an-enhanced-list)中的群組專案。

   檢視的變更會自動儲存。 下次套用此檢視時，欄和篩選設定仍會保留您設定的方式。

### 共用檢視

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

在&#x200B;**檢視**&#x200B;下拉式清單中，您可能會看到檢視分為三個區段：

* **系統檢視**：系統管理員指派給您的檢視。 您無法共用系統檢視。
* **共用的檢視**：其他使用者與您共用的檢視。
* **我的檢視**：您建立且可與其他人共用的檢視。 您可以與其他使用者、團隊或群組共用檢視。

當您共用檢視時，會包含所有檢視元素（欄、篩選器和群組）。

您也可以建立自訂區段。 如需詳細資訊，請參閱本文中的[建立檢視的自訂區段](#create-custom-sections-for-views)區段。

共用檢視：

1. 在&#x200B;**檢視**&#x200B;下拉式清單中，將滑鼠停留在您要共用的&#x200B;**我的檢視**&#x200B;中的檢視上，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-icon.png)，然後按一下&#x200B;**共用**。
1. 在「共用」對話方塊中，輸入您要共用檢視的使用者、專案團隊、群組、公司或工作角色的名稱，然後在它們出現時從清單中選取它們。

   您可以授予收件者下列許可權：

   * **檢視**：使用者可以將檢視套用至清單，但不能共用它。

     當檢視存取權使用者更新檢視時，這些變更會儲存到使用者的個人偏好設定中。 檢視名稱（在使用者的&#x200B;**共用檢視**&#x200B;中）上的藍點顯示個人更新已套用至檢視。

   * **管理**：使用者可以重新命名、共用或刪除檢視，以及編輯檢視的元素。

     當「管理存取權」使用者變更檢視時，所有擁有共用檢視的使用者都會在檢視套用至清單時看到這些更新。

1. 按一下「**儲存**」。

   如果您與某個使用者共用一個檢視，然後移除該存取權，則該檢視會從使用者的&#x200B;**共用檢視**&#x200B;中移除。 如果移除使用者存取權時，已將共用檢視套用至清單，則會套用系統預設檢視。

### 複製檢視

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

當您共用一個檢視且您沒有許可權編輯時，您可以複製該檢視並以新名稱儲存它。 您必須先對檢視進行變更，才能進行複製。

1. 在「檢視」下拉式清單中，將滑鼠停留在您修改設定且想要複製的&#x200B;**共用檢視**&#x200B;中的檢視，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-icon.png)，然後按一下&#x200B;**使用偏好設定複製**。

   系統會自動建立新檢視。 所複製檢視的名稱遵循下列模式： `Original view name (copy)`它顯示在檢視的&#x200B;**我的檢視**&#x200B;區段中。

   您是此檢視的所有者，且可以重新命名、編輯、共用或刪除此檢視。 如果原始檢視的擁有者移除您對該檢視的共用存取許可權，您仍可透過複製共用原始檢視來存取您建立的檢視。

   >[!NOTE]
   >
   >**使用偏好設定複製**&#x200B;選項只有在您變更與您共用的檢視時才可用。

<!--
At release, replace "Copy a view" section above with this:

### Copy a view

Depending on which environment you use to copy a view, do one of the following actions, described in the next two sections. 

#### Copy a view in the Production environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences** option is only available when you have made changes to a view that was shared with you.

<div class="preview">

#### Copy a view in the Preview environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

There are two ways to copy a view:

* Copy a view with its original settings. This copy option is available for views that you manage, in the **My Views** section, as well as views that you do not have permission to edit, such as system views and views that were shared with you.

   This option removes any settings that you changed in the view and copies the original settings.

* Copy a view that you have modified. This copy option is available for views that you do not have permission to edit, such as system views and views that were shared with you.

   This option copies all modifications that you have made to the view settings.

To copy a view with its original settings:

1. In the Views dropdown, hover over the view in **System Views**, **Shared Views**, or **My Views** that you want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the original view was shared with you and its owner removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy** option is available on all views.

To copy a view with your modifications:

1. In the Views dropdown, hover over the view in **System Views** or **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with my changes**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy with my changes** option is only available when you have made changes to a system view or a view that was shared with you.

</div>

-->

### 重設檢視

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

當您共用的檢視沒有編輯許可權，而您更新該檢視時，您可以將其重設為原始檢視。

1. 在&#x200B;**檢視**&#x200B;下拉式清單中，將滑鼠游標停留在您要重設的&#x200B;**共用檢視**&#x200B;中的檢視上，按一下&#x200B;**更多**&#x200B;功能表![更多](assets/more-icon.png)，然後按一下&#x200B;**重設為預設值**。

   檢視元素（欄、篩選器和群組）會重設為與您共用的原始設定。

   >[!NOTE]
   >
   >**重設為預設值**&#x200B;選項只有在您變更與您共用的檢視時才可用。

   ![複製和重設檢視選項](assets/glist-copy-view-shared-with-you.png)

### 在檢視中套用條件式格式

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

條件式格式可協助您根據通用准則，在檢視中反白顯示重要資訊。

1. 按一下&#x200B;**格式化儲存格**&#x200B;圖示![格式化儲存格圖示](assets/format-cells-icon.png)。 **格式**&#x200B;方塊開啟。

1. 按一下&#x200B;**新增條件**。
1. 在&#x200B;**If**&#x200B;行中，選取欄位並選擇欄位值並新增修飾元。 修正因子會根據您選擇的欄位型別而變更。

   >[!TIP]
   >
   >只有增強型清單中的可見欄位才適用於條件式格式。

1. （選擇性）按一下&#x200B;**與另一個欄位比較**&#x200B;圖示![與另一個欄位比較](assets/compare-to-another-field-icon.png)並選擇您要與所選欄位值進行比較的欄位，而不新增欄位值。 例如，您可以比較請求專案的主旨和說明欄位。

   >[!TIP]
   >
   >只有清單檢視中顯示的欄位才適用於條件式格式。 您比較的欄位必須屬於相同型別。

1. （選擇性）按一下&#x200B;**If**&#x200B;行中的「**新增條件**」，將更多條件新增至相同規則。

   >[!TIP]
   >
   >您可以在條件規則中新增最多10個條件，而且一個欄位最多可以有20個規則。

1. 按一下條件之間的&#x200B;**Or**&#x200B;聯結器，變更為&#x200B;**和**，並指示必須同時符合多個條件。 **或**&#x200B;是預設聯結器。
1. 在&#x200B;**格式**&#x200B;行中，選取欄位以指示要格式化的欄。
1. （選擇性）按一下所選欄位旁的&#x200B;**顏色圓形**&#x200B;圖示![顏色格式圖示](assets/color-format-icon.png)，展開該欄位並在&#x200B;**儲存格填滿**&#x200B;區域中選擇另一種顏色，以變更儲存格中的背景顏色，或是從&#x200B;**文字顏色**&#x200B;區域挑選一種顏色，以變更儲存格中的文字顏色。
1. 按一下&#x200B;**文字格式**&#x200B;圖示![文字格式圖示](assets/text-format-icon.png)並從下列選項中選取，以格式化儲存格中的文字：
   * 粗體
   * 斜體

1. 開啟&#x200B;**套用至列**&#x200B;設定，將格式套用至符合條件的欄位整列。

1. （選擇性）在&#x200B;**格式**&#x200B;方塊中按一下&#x200B;**新增條件**，為其他欄位新增另一個規則，並重複上述步驟。
1. （選擇性）按一下「全部清除&#x200B;**」**&#x200B;以移除所有格式設定。
1. 按一下&#x200B;**格式**&#x200B;方塊外部以關閉它。

   這會將您帶回清單檢視。
   格式會立即套用至清單檢視。
   **格式化儲存格**&#x200B;圖示旁有一個藍點，表示檢視已套用特殊格式。

### 篩選增強型清單中的專案

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

篩選器可協助您減少在清單中顯示的資訊量。

1. 按一下清單上方的&#x200B;**篩選器**。
1. 在[篩選]方塊中，按一下[**新增條件**]。
1. Select要作為篩選依據的欄位。
1. Select為篩選器修飾元，例如「為任何」、「不為」、「早於」或「晚於」。 修正因子選項會因您篩選的欄位型別而異。

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. Select一或多個欄位值。 根據您篩選的欄位型別，系統可能會提示您從清單中選取專案、搜尋專案，或使用日曆來選取日期範圍。

   ![在增強型清單中篩選](assets/glist-filter-with-options.png)

   篩選器會自動套用至清單。

   >[!TIP]
   >
   >若要套用個人化篩選，請為欄位值選取下列其中一個選項：
   >
   >* **我（已登入的使用者）**&#x200B;在引用使用者的欄位中引用已登入的使用者。
   >
   >* **我的團隊**&#x200B;或&#x200B;**我的主團隊**&#x200B;在引用團隊的欄位中引用您的團隊。
   >
   >* **我的群組**&#x200B;或&#x200B;**我的主群組**&#x200B;在引用群組的欄位中引用您的群組。
   >
   >* **我的公司**&#x200B;在引用公司的欄位中引用您的公司。
   > 
   >* **我的角色**&#x200B;或&#x200B;**我的主要角色**，在引用角色的欄位中引用您的工作角色。

1. 按一下&#x200B;**新增條件**&#x200B;以新增其他條件至篩選器。

   您可以使用AND或OR聯結器聯結多個篩選器。

1. 套用篩選器時，您可以再次開啟&#x200B;**篩選器**&#x200B;選項來變更篩選器選項或清除所有篩選器。

   將篩選器套用至清單時，**篩選器**&#x200B;按鈕上會出現指示器。

   ![已套用篩選指示器](assets/glist-filter-applied-indicator.png)

### 在增強型清單中將專案分組

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

分組會根據特定條件將清單上的物件分成多個區域。

Workfront提供有限數量的預先定義群組，且您無法加以修改。

1. 按一下清單上方的&#x200B;**群組**。
1. Select會分組，用以組織您的清單。

   ![Select群組](assets/glist-grouping-choose-a-group-by.png)

1. 按一下「全部摺疊&#x200B;**」**&#x200B;以顯示包含所有摺疊群組的清單。 預設選項是顯示所有群組展開的清單。<!--Delete this line at January release-->
1. 套用群組時，您可以再次開啟「群組」選項以一次摺疊或展開所有群組、將群組變更為依不同欄位分組，或清除所有群組。

   ![在增強型清單中分組](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   將分組套用至清單時，**分組**&#x200B;按鈕上會出現指示器。

   ![群組已套用指標](assets/glist-grouping-applied-indicator.png)

   <span class="preview">若要摺疊或展開清單中的所有群組，請按一下第一個欄標題旁的箭頭。</span>

   <span class="preview">![摺疊所有群組](assets/collapse-expand-all-groupings.png)</span>

### 在增強型清單中排序

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

若要排序個別欄，請執行下列動作：

1. 將游標停留在欄上，然後按向下箭頭並選取&#x200B;**排序**。

   欄名稱旁的圖示表示清單會依該欄中的值排序，以及排序的方向。

   >[!NOTE]
   >
   >視清單而定，某些欄可能無法排序。

   ![依資料行排序](assets/glist-sort-by-column.png)

1. （選擇性）若要排序群組內的工作，請按一下&#x200B;**群組**，移至套用之群組的行，按一下排序下拉式清單，然後選取遞增或遞減順序。

   ![在群組中排序](assets/sort-in-groups.png)

   >[!TIP]
   >
   >排序順序會因您排序的欄位型別而異。

## 在增強型清單中搜尋

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

1. 在清單右上角的&#x200B;**搜尋**&#x200B;方塊中，輸入您要搜尋的關鍵字。

   在生產環境中，當您鍵入時，結果會在清單中反白顯示。

   <span class="preview">在預覽環境中，清單經過篩選，只會顯示符合搜尋條件的專案。 快速搜尋方塊左側的記錄總數被找到的專案數取代。</span>

   ![強調的搜尋字詞](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >搜尋會檢視所有清單專案中的所有欄。 如果清單很長，則搜尋會包含您可能需要捲動才能檢視的專案。 篩選清單時，搜尋只會檢視目前顯示的內容。

## 匯出增強型清單

>[!NOTE]
>
>並非所有增強型清單都具有本節所述的所有元素。

您可以將增強型清單中的部分資訊匯出至.CSV或Excel檔案。

1. 從增強型清單中，按一下頁面右上角的&#x200B;**匯出**。
1. Select提供下列其中一個選項：

   * CSV
   * XLSX
1. 瀏覽檔案儲存位置，然後儲存檔案。

<!--

<div class="preview">

## Create custom sections for views

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

In addition to the default sections that list views are organized by, you can add custom sections.

1. (Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-icon.png) > **Move to section** > choose a section to move the view to another section

   Or

   Click **New section** to create a section.

   The **New section** box opens.
1. (Conditional) In the **New section** box, add a name for the section, then click **Create**.


   The view you selected is placed under the new section. You can move views between sections any time.
   Sections you create are visible only to you. Other users can create their own sections.

1. (Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-icon.png), then click **Rename** to rename a section.

</div>
-->


