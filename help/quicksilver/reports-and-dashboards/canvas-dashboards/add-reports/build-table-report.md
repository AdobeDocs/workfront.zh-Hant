---
product-area: Canvas Dashboards
navigation-topic: report-types
title: 在畫布儀表板中建立表格報告
description: 您可以將表格報表新增至畫布控制面板，以使用表格格式視覺化您的資料。
author: Courtney
feature: Reports and Dashboards
exl-id: a7aa8614-6e80-4fc1-88ff-d952d87ddcbc
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/Xcq8aeqqH-JPYtfmbcf1gld93O6N93O9j0wqohss7oQ
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 94d3b68729b0fec6c53a30a478a9177f5f813a3e
workflow-type: tm+mt
source-wordcount: '1290'
ht-degree: 7%
---
# 在畫布儀表板中建立表格報告

{{highlighted-preview}}

>[!IMPORTANT]
>
>畫布儀表板功能目前僅適用於參與Beta階段的使用者。 在此階段中，部分功能可能無法完成或如預期般運作。 請依照「畫布控制面板」測試版概觀文章中[提供意見回饋](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback)一節的指示，提交有關您體驗的任何意見回饋。<br>
>如果您對可能的錯誤或技術問題有回饋，請向Workfront支援提交票證。 如需詳細資訊，請參閱[聯絡客戶支援](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md)。<br>


您可以將表格報表新增至畫布控制面板，以使用表格格式視覺化您的資料。

![資料表報告範例](assets/table-example-main.png)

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
<p>標準 </p> 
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

在建置表格報表之前，您必須先建立儀表板。 如需詳細資訊，請參閱[建立畫布控制面板](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md)。


## 在畫布儀表板中建立表格報告

有許多組態選項可用來建置表格報告。 在本節中，我們將引導您進行建立資料庫的一般程式。

{{step1-to-dashboards}}

1. 在左側面板中，按一下&#x200B;**畫布控制面板**，然後按一下您要新增報告的控制面板名稱。

1. 按一下頁面右上角的&#x200B;**新增報告**。

1. 在&#x200B;**新增報告**&#x200B;方塊中，選取&#x200B;**建立報告**。

1. 在左側，選取&#x200B;**表格**。

1. 按一下右上角的&#x200B;**建立報告**。

1. （選擇性）請依照下列步驟設定&#x200B;**詳細資料**&#x200B;區段：

   1. 輸入報告&#x200B;**名稱**。

   1. 輸入報告&#x200B;**描述**。

   1. （選擇性）在&#x200B;**以**&#x200B;欄位存取權執行此報告，開始輸入您要報告使用之許可權的使用者名稱，然後在使用者出現在清單中時選取使用者。 當您設定報表以其他使用者身分執行時，無論儀表板的所有檢視者自己的存取層級為何，都會看到相同的資料。 如果您未選取使用者，每個檢視器會根據其許可權檢視資料。

      >[!IMPORTANT]
      >
      >如果所選的使用者被停用或失去對相關工作區或記錄型別的存取權，報告可能會顯示不完整的資料或無法呈現。

1. 請依照下列步驟設定&#x200B;**組建資料表**&#x200B;區段：

1. 在左側面板中，按一下&#x200B;**表格欄** ![建置表格圖示](assets/drilldown-column.png)圖示。

   1. 新增或移除欄：

      1. 按一下&#x200B;**新增欄**，然後選取您要在表格中顯示為欄的欄位。 欄會顯示在右側的預覽區段中。
      1. 對要新增的每個欄重複上述步驟。

   1. <span class="preview">設定預設排序選項：</span>

      1. <span class="preview">若要啟用資料行的排序，請在&#x200B;**資料行**&#x200B;索引標籤中按一下&#x200B;**排序** ![排序圖示](assets/add-sort-icon.png)圖示。</span>
      1. <span class="preview">若要設定升序或降序為預設值，請按一下頁面頂端附近的&#x200B;**排序**&#x200B;索引標籤，然後按一下您想要的欄旁的&#x200B;**升序** ![升序圖示](assets/ascending-icon.png)或&#x200B;**降序** ![降序圖示](assets/descending-icon.png)排序圖示。 資料表預覽會更新以反映新的排序順序。</span>
      1. <span class="preview">若要移除依欄排序的功能，請按一下頁面頂端附近的&#x200B;**排序**&#x200B;索引標籤，然後按一下您想要的欄旁的&#x200B;**刪除** ![遞增圖示](assets/delete.png)。 資料表預覽會更新以反映新的排序順序。</span>

1. 在左側面板中，按一下&#x200B;**篩選** ![篩選圖示](assets/filter-icon.png)圖示，然後設定條件以決定要顯示哪些資料。

   如需詳細資訊，請參閱[在畫布儀表板中篩選報告](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md)。

1. 在左側面板中，按一下&#x200B;**群組設定** ![群組設定圖示](assets/drilldown-group-icon.png)圖示，然後新增群組以組織報表列。

   如需詳細資訊，請參閱[在畫布儀表板中群組報表資料](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md)。

1. 按一下&#x200B;**儲存**&#x200B;以建立報告並將其新增到儀表板。

## 建立表格報表範例

在本節中，我們將逐步說明建立表格報告的步驟，以顯示擱置的檔案核准。

如需表格報表範例的詳細資訊，請參閱[建立報表儀表板以供檢閱和核准](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md)。

{{step1-to-dashboards}}

1. 在左側面板中，按一下&#x200B;**畫布控制面板**，然後按一下您要新增報告的控制面板名稱。

1. 按一下頁面右上角的&#x200B;**新增報告**。

1. 在&#x200B;**新增報告**&#x200B;方塊中，選取&#x200B;**建立報告**。

1. 在左側，選取&#x200B;**表格**。

1. 按一下右上角的&#x200B;**建立報告**。

1. 請依照下列步驟設定&#x200B;**詳細資料**&#x200B;區段：

   1. 在&#x200B;**名稱**&#x200B;欄位中輸入&#x200B;_擱置核准_。
   1. 在&#x200B;**描述**&#x200B;欄位中輸入描述。 此文字會在圖表名稱旁邊顯示為工具提示。

1. 請依照下列步驟設定&#x200B;**組建資料表**&#x200B;區段：

   1. 在左側面板中，按一下&#x200B;**表格欄** ![表格欄圖示](assets/drilldown-column.png)圖示。
   1. 按一下&#x200B;**新增資料行**。
   1. 向下捲動並選取&#x200B;**檔案核准** > **狀態**。
   1. 新增下列欄：

   <table>
    <tr>
    <td><strong>專案名稱</strong></td>
    <td>檔案版本&gt;檔案&gt;專案&gt;名稱</td>
    </tr>
    <tr>
    <td><strong>文件名稱</strong></td>
    <td>檔案版本&gt;檔案&gt;在搜尋方塊中輸入<em>名稱</em>。</td>
    </tr>
    <tr>
    <td><strong>檔案版本</strong></td>
    <td>檔案版本&gt;檔案&gt;版本</td>
    </tr>
    <tr>
    <td><strong>截止日期</strong></td>
    <td>檔案核准&gt;核准階段&gt;期限</td>
    </tr>
    <tr>
    <td><strong>請求者</strong></td>
    <td>檔案核准&gt;核准階段&gt;核准階段參與者* &gt;請求者&gt;在搜尋方塊中輸入<em>名稱</em>。</td>
    </tr>
    <tr>
    <td><strong>請求的日期</strong></td>
    <td>檔案核准&gt;核准階段&gt;核准階段參與者* &gt;建立於</td>
    </tr>
    <tr>
    <td><strong>核准者</strong></td>
    <td>檔案核准&gt;核准階段&gt;核准階段參與者* &gt;參與者使用者&gt;在搜尋方塊中輸入<em>名稱</em>。</td>
    </tr>
    </table>


   *核准階段參與者被截斷為&#x200B;_核准階段Pa.._


1. 請依照下列步驟設定&#x200B;**篩選器**&#x200B;區段：
   1. 在左側面板中，按一下&#x200B;**篩選器** ![篩選器索引標籤圖示](assets/filter-tab.png)圖示。
   1. 按一下&#x200B;**編輯篩選器**，然後按&#x200B;**新增條件**。
   1. 按一下空白條件篩選，然後按一下&#x200B;**挑選欄位**。
   1. Select **狀態**。
   1. 將運運算元變更為&#x200B;**等於**，然後在文字方塊中輸入&#x200B;_擱置核准_。
      ![擱置核准資料表篩選範例](assets/pending-approval-table-filter.png)
   1. （選擇性）新增其他篩選器，如下方&#x200B;**選擇性篩選器**&#x200B;一節所述。
1. 按一下熒幕右上角的&#x200B;**儲存**。

## 建立表格報表時的注意事項

### 含有財務資料的報表

在存取層級中具有「檢視」或「編輯」財務資料存取許可權的使用者，仍可在「畫布控制面板」視覺效果中看到財務資料 — 即使已在任務或專案層級移除「檢視財務」許可權。

* 在存取層級未具備財務資料權限的使用者，將無法在報告中看到財務資料。
* 能看到財務資料的使用者，僅限於他們已經有權限查看的記錄 (專案、任務、問題等)。 他們無法看到無法存取的記錄的財務數值。
* 報告建立者在將財務資料納入儀表板時應謹慎，並注意與誰分享儀表板，以防止未經授權的存取。

這是已知的限制，我們計畫在未來解決它。

### 利用欄位選擇器

**建置資料表**&#x200B;區段中的&#x200B;**區段**&#x200B;下拉式清單設計用來縮小欄位選取器中的選擇範圍，以便在建置資料表報告時更容易找到物件。 若要開始，您可以選取基礎實體物件。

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

