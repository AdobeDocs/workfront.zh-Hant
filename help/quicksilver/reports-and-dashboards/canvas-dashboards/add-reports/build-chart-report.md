---
product-area: Canvas Dashboards
navigation-topic: report-types
title: 在畫布儀表板中建立圖表報告
description: 可將您的資料視覺化為橫條、欄、折線圖或圓餅圖的圖表報表，可新增至畫布控制面板。
author: Courtney
feature: Reports and Dashboards
exl-id: 4262cae8-602f-416d-94b9-409eb9d6241c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/9ZMHrzOvdpkdnbBapJ65HFLutu0lfYmSOCamto-AU0c
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 67b9e51f20f9f585ff259c68977b45d4bb1e1305
workflow-type: tm+mt
source-wordcount: '1957'
ht-degree: 4%
---
# 在畫布儀表板中建立圖表報告

{{highlighted-preview}}

>[!IMPORTANT]
>
>畫布儀表板功能目前僅適用於參與Beta階段的使用者。 在此階段中，部分功能可能無法完成或如預期般運作。 請依照「畫布控制面板」測試版概觀文章中[提供意見回饋](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback)一節的指示，提交有關您體驗的任何意見回饋。<br>
>如果您對可能的錯誤或技術問題有回饋，請向Workfront支援提交票證。 如需詳細資訊，請參閱[聯絡客戶支援](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md)。<br>


您可以建立圖表報表並新增至畫布控制面板，將資料視覺化為長條圖、欄圖、折線圖或圓餅圖。

![圖表報告](assets/chart-report-main.png)

## 存取需求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront 封裝</p></td> 
   <td> 
<p>任何 </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront授權</p></td> 
   <td> 
<p>標準</p> 
<p>規劃</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td><p>編輯報告、儀表板和行事曆的存取權</p>
  </td> 
  </tr>  
</tbody> 
</table>

如需有關此表格的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。
+++

## 先決條件

在建置圖表報告之前，您必須先建立儀表板。 如需詳細資訊，請參閱[建立畫布控制面板](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md)。

## 在畫布儀表板中建立圖表報告

有許多組態選項可用來建置圖表報告。 在本節中，我們將引導您進行建立資料庫的一般程式。

{{step1-to-dashboards}}

1. 在左側面板中，按一下&#x200B;**畫布控制面板**，然後按一下您要新增報告的控制面板名稱。

1. 按一下頁面右上角的&#x200B;**新增報告**。

1. 在&#x200B;**新增報告**&#x200B;方塊中，選取&#x200B;**建立報告**。

1. 在左側，選取&#x200B;**圖表**。

1. 按一下右上角的&#x200B;**建立報告**。

1. （選擇性）請依照下列步驟設定&#x200B;**詳細資料**&#x200B;區段：

   1. 輸入報告&#x200B;**名稱**。

   1. 輸入報告&#x200B;**描述**。

   1. 如有需要，請取消勾選&#x200B;**將額外系列顯示為「其他」**&#x200B;方塊。

      >[!NOTE]
      >
      >可在圖表中顯示的數目上限為60個序列。 核取此方塊時，超過限制的任何數列都會合併成圖表中的&#x200B;**其他**&#x200B;群組。

   1. （選擇性）在&#x200B;**以**&#x200B;欄位存取權執行此報告，開始輸入您要報告使用之許可權的使用者名稱，然後在使用者出現在清單中時選取使用者。 當您設定報表以其他使用者身分執行時，無論儀表板的所有檢視者自己的存取層級為何，都會看到相同的資料。 如果您未選取使用者，每個檢視器會根據其許可權檢視資料。

      >[!IMPORTANT]
      >
      >如果所選的使用者被停用或失去對相關工作區或記錄型別的存取權，報告可能會顯示不完整的資料或無法呈現。


1. 選擇要建立的圖表型別：
   * [橫條圖、直條圖或折線圖](#bar-column-or-line-chart)
   * [圓形圖](#pie-chart)

### 橫條圖、直條圖或折線圖

>[!NOTE]
>
>根據您選取的欄位型別，可能會有其他欄位。 以下概述的選項是所有欄位型別的標準選項。


1. 在左側面板中，按一下&#x200B;**建置圖表** ![建置圖表圖示](assets/build-chart-icon.png)圖示。

1. 在&#x200B;**圖表型別**&#x200B;下拉式清單中，選取&#x200B;**橫條圖**、**資料行**&#x200B;或&#x200B;**折線圖**。
1. 在第二個下拉式功能表中，選取長條圖、欄或行型別：
   * **簡單**
   * **多重系列**
   * **棧疊**

1. 在&#x200B;**底部(X)軸**&#x200B;區段中，選取&#x200B;**更新欄位**，然後尋找並選取包含將在圖表中摘要之資料的欄位。
1. 在&#x200B;**彙總型別**&#x200B;下拉式清單中，選取資料如何彙總以產生圖表輸出。
1. （選用）在提供的空間中加入軸標籤。
1. （選用）切換&#x200B;**隱藏座標軸**&#x200B;開啟。
1. （選擇性）輸入&#x200B;**參考線值**&#x200B;以在圖表上設定目標或臨界值。
1. 從下拉式功能表中選擇&#x200B;**行型別**。
1. Select第二區段下的&#x200B;**更新欄位**&#x200B;按鈕，然後尋找並選取您要顯示在圖表中的第二個欄位。


### 圓形圖

>[!NOTE]
>
>根據您選取的欄位型別，可能會有其他欄位。 以下概述的選項是所有欄位型別的標準選項。


1. 在左側面板中，按一下&#x200B;**建置圖表** ![建置圖表圖示](assets/build-chart-icon.png)圖示。

1. 在&#x200B;**圖表型別**&#x200B;下拉式清單中，選取&#x200B;**長條圖**。
1. 在&#x200B;**量度**&#x200B;區段中，選取&#x200B;**更新欄位**，然後尋找並選取包含將在圖表中摘要之資料的欄位。
1. 在&#x200B;**彙總型別**&#x200B;下拉式清單中，選取資料如何彙總以產生圖表輸出。
1. 在&#x200B;**區段**&#x200B;區段中，選取&#x200B;**更新欄位**，然後尋找並選取包含要顯示在圓餅圖中的區段的欄位。
1. （選擇性）在&#x200B;**圓形圖**&#x200B;區段中，將&#x200B;**顯示區段標籤**&#x200B;切換為開啟，以顯示區段標籤。
1. （選擇性）將&#x200B;**顯示總計**&#x200B;切換為開啟，以在圖表中間顯示總計。 啟用時，還有其他選項可顯示中心標籤並選擇值格式。

>[!NOTE]
>
>彙總型別顯示如下：
>
>* 計數彙總型別：顯示的中心值是圖表所有區段的計數。
>* 總和彙總型別：顯示的中心值是數值或貨幣值的總和。
>* 平均、最大和最小聚總型別：中心值會相應地顯示平均、最大或最小值。

1. （選擇性）在[圖例]區段中，將&#x200B;**顯示圖例**&#x200B;切換為開啟，以顯示圖表圖例。

1. （選擇性）從下拉式功能表中選擇&#x200B;**圖例位置**。

## 設定其他圖表報告設定

### 篩選器

在左側面板中，按一下&#x200B;**篩選** ![篩選圖示](assets/filter-icon.png)圖示，然後設定條件以決定要顯示哪些資料。

如需詳細資訊，請參閱[在畫布儀表板中篩選報告](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md)。

### 深入分析設定

請依照下列步驟設定&#x200B;**向下鑽研資料行設定**&#x200B;區段：

1. 在左側面板中，按一下&#x200B;**向下鑽研欄** ![向下鑽研欄圖示](assets/drilldown-column.png)圖示。 圖表中的欄位會自動顯示為右側預覽區段中的欄。

1. （選擇性）若要更新任何現有的欄設定，請在&#x200B;**目前的欄**&#x200B;區段中選取要更新的欄，然後更新所需的資訊（例如標籤、連結狀態和條件）。

1. 按一下&#x200B;**新增欄**，然後選取您要在表格中顯示為欄的欄位。 對要新增的每個欄重複此程式。

1. <span class="preview">設定預設排序選項：</span>

   1. <span class="preview">若要啟用資料行的排序，請在&#x200B;**資料行**&#x200B;索引標籤中按一下&#x200B;**排序** ![排序圖示](assets/add-sort-icon.png)圖示。</span>
   1. <span class="preview">若要設定升序或降序為預設值，請按一下頁面頂端附近的&#x200B;**排序**&#x200B;索引標籤，然後按一下您想要的欄旁的&#x200B;**升序** ![升序圖示](assets/ascending-icon.png)或&#x200B;**降序** ![降序圖示](assets/descending-icon.png)排序圖示。 資料表預覽會更新以反映新的排序順序。</span>
   1. <span class="preview">若要移除依欄排序的功能，請按一下頁面頂端附近的&#x200B;**排序**&#x200B;索引標籤，然後按一下您想要的欄旁的&#x200B;**刪除** ![遞增圖示](assets/delete.png)。 資料表預覽會更新以反映新的排序順序。</span>

### 向下鑽研群組設定

1. 在左側面板中，按一下&#x200B;**向下分析群組設定** ![群組設定](assets/drilldown-group-icon.png)圖示，然後新增向下分析表格的群組。

1. <span class="preview">（選擇性）若要依特定時段將日期欄位分組，請按一下&#x200B;**依**&#x200B;分組，然後選取所要的選項。</span>

   如需詳細資訊，請參閱[&#128279;](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports)在[畫布儀表板中的群組報告資料](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md)中，設定圖表和KPI報告中的深入分析群組。

1. 按一下&#x200B;**儲存**&#x200B;以建立報告並將其新增到儀表板。

## 建立圖表報告範例

在本節中，我們將逐步說明建立欄點陣圖表的步驟，該圖表依專案所有者顯示逾期任務。

{{step1-to-dashboards}}

1. 在左側面板中，按一下&#x200B;**畫布控制面板**，然後按一下您要新增報告的控制面板名稱。

1. 按一下頁面右上角的&#x200B;**新增報告**。

1. 在&#x200B;**新增報告**&#x200B;方塊中，選取&#x200B;**建立報告**。

1. 在左側，選取&#x200B;**圖表**。

1. 按一下右上角的&#x200B;**建立報告**。

1. 請依照下列步驟設定&#x200B;**詳細資料**&#x200B;區段：

   1. 輸入報告&#x200B;**名稱** （例如&#x200B;*專案所有者的逾期任務*）。

   1. 輸入報告&#x200B;**描述**。

1. 請依照下列步驟設定&#x200B;**建置圖表**&#x200B;區段：

   1. 在左側面板中，按一下&#x200B;**建置圖表**&#x200B;圖示。

   1. 在&#x200B;**圖表型別**&#x200B;下拉式清單中，選取&#x200B;**資料行**。

   1. 在&#x200B;**資料行型別**&#x200B;下拉式清單中，選取&#x200B;**簡單**。

   1. Select **底部(X)軸**&#x200B;區段下的&#x200B;**更新欄位**&#x200B;按鈕，然後尋找並選取&#x200B;**任務** > **專案** > **所有者** > **名稱**&#x200B;欄位。

      ![更新欄位](assets/bottom-x-axis.png)

   1. 按一下&#x200B;**左(Y)軸**&#x200B;區段下的&#x200B;**Select欄位**&#x200B;按鈕，然後找出並選取&#x200B;**任務** > **名稱**&#x200B;欄位。

   1. 在&#x200B;**彙總型別**&#x200B;下拉式清單中，選取&#x200B;**計數**。

      ![彙總型別欄位](assets/left-y-axis.png)

1. 請依照下列步驟設定&#x200B;**篩選器**&#x200B;區段：

   1. 在左側面板中，按一下&#x200B;**篩選器**&#x200B;圖示。

   1. Select **編輯篩選器**。

   1. 按一下&#x200B;**新增條件**。

   1. 按一下空的條件區域，然後選取&#x200B;**挑選欄位**。

   1. Select **完成百分比**&#x200B;欄位。

   1. 在&#x200B;**運運算元**&#x200B;下拉式清單中，選取&#x200B;**小於**，然後在求值器欄位中輸入&#x200B;*100*。

   1. 按一下&#x200B;**新增條件**，然後按一下&#x200B;**挑選欄位**。

   1. 在&#x200B;**計畫完成日期**&#x200B;欄位Select。

   1. 在&#x200B;**運運算元**&#x200B;下拉式清單中，選取&#x200B;**小於**。

   1. 將&#x200B;**設定相對日期**&#x200B;切換為&#x200B;**ON**。

   1. 在求值器欄位中輸入&#x200B;*$$TODAY*。

      如需詳細資訊，請參閱[Canvas儀表板的報告篩選器參考](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md)中的[日期型萬用字元篩選器變數](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#date-based-wildcard-filter-variables)。

      ![評估器欄位](assets/add-condition.png)

1. 請依照下列步驟設定&#x200B;**向下鑽研資料行設定**&#x200B;區段：

   1. 在左側面板中，按一下&#x200B;**向下鑽研欄** ![向下鑽研欄](assets/drilldown-column.png)圖示。 圖表中的欄位會自動顯示為右側預覽區段中的欄。

   1. 按一下&#x200B;**新增資料行**，然後選取&#x200B;**指派給** > **名稱**&#x200B;欄位。

   1. 按一下&#x200B;**新增欄**，然後選取&#x200B;**規劃開始日期**&#x200B;欄位。

   1. 按一下&#x200B;**新增欄**，然後選取&#x200B;**規劃完成日期**&#x200B;欄位。

   1. 按一下&#x200B;**新增欄**，然後選取&#x200B;**上次更新日期**&#x200B;欄位。

   1. （選擇性）若要顯示更新時間，請在&#x200B;**目前資料行**&#x200B;欄位中選取&#x200B;**上次更新日期**&#x200B;選項，然後在&#x200B;**日期格式**&#x200B;下拉式清單中選取時間值選項。

1. 請依照下列步驟設定&#x200B;**向下鑽研群組設定**&#x200B;區段：

   1. 在左側面板中，按一下&#x200B;**群組設定** ![群組設定](assets/drilldown-group-icon.png)圖示。

   1. 按一下&#x200B;**新增群組**&#x200B;按鈕，然後選取&#x200B;**專案** > **名稱**&#x200B;欄位。

1. 按一下&#x200B;**儲存**&#x200B;以建立報告並將其新增到儀表板。

## 建立圖表報表時的注意事項

### 含有財務資料的報表

在存取層級中具有「檢視」或「編輯」財務資料存取許可權的使用者，仍可在「畫布控制面板」視覺效果中看到財務資料 — 即使已在任務或專案層級移除「檢視財務」許可權。

* 在存取層級未具備財務資料權限的使用者，將無法在報告中看到財務資料。
* 能看到財務資料的使用者，僅限於他們已經有權限查看的記錄 (專案、任務、問題等)。 他們無法看到無法存取的記錄的財務數值。
* 報告建立者在將財務資料納入儀表板時應謹慎，並注意與誰分享儀表板，以防止未經授權的存取。

這是已知的限制，我們計畫在未來解決它。

### 利用欄位選擇器

**建置圖表**&#x200B;區段中的&#x200B;**區段**&#x200B;下拉式清單是用來縮小欄位選取器中的選擇範圍，以便在建置表格報告時更容易找到物件。 若要開始，您可以選取基礎實體物件。

* **所有區段**： Workfront和Workfront Planning中的所有物件型別。
* **Workfront物件**：原生Workfront物件。
* **Planning記錄型別**： Workfront Planning中定義的自訂記錄型別。

![區段下拉式清單](assets/sections-dropdown.png)

選取基底實體物件後，**區段**&#x200B;下拉式清單會以適用的欄位型別選項更新，以便從中進行選擇。

* **所有區段**：原生欄位、自訂欄位和相關物件。
* **所有欄位**：原生和自訂欄位（排除關係）。
* **自訂欄位**：自訂表單或Planning記錄上的客戶定義欄位。
* **Workfront欄位**：僅限原生欄位。
* **關係**：連線的記錄。

![可報告物件選擇](assets/reportable-objects-selection.png)

### 參照子物件

欄、篩選器和群組有某些父子關係。 如需詳細資訊，請參閱[Canvas儀表板的報告篩選參考](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md)中的[參考子物件](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects)。
