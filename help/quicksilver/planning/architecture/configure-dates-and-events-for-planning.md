---
title: 設定Adobe Workfront Planning的自訂季度
description: 您可以在系統層級行事曆中設定自訂季度、周、事件和假日，使其可在Planning時間表檢視中使用。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 2%
---
<!--add to TOC-->
<!--add to miniTOC-->

# 設定Adobe Workfront Planning的自訂季度

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>


身為Workfront管理員，您可以在設定組織的自訂季度時，為Adobe Workfront Planning建立自訂事件行事曆。

根據貴公司已購買的產品，您可以在Workfront設定區域中設定下列季度數：

* 僅購買Workfront的客戶最多可以為其Adobe Workfront系統設定8個自訂季度。

* 購買Workfront和Workfront Planning的客戶可以為其Workfront系統設定最多100個季度，這些季度也可在Planning中取得。

* 購買Workfront和Workfront Planning的客戶可設定每個自訂季度的自訂周數。 自訂周數會顯示在Planning時間表檢視中。

您可以在自訂活動行事曆中加入下列專案：

* 自訂季度和周
* <span class="preview">與您所在地點相關的地區國定假日</span>
* <span class="preview">自訂事件</span>

設定這些事件後，如果在檢視的「設定」區域中啟用，組織中的所有人都會在時間軸檢視中看到這些事件。

如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

此功能也適用於Workfront的同事和其他MCP工具。

>[!IMPORTANT]
>
>本文介紹當貴公司購買工作流程套件以外的Workfront規劃套件時，如何設定自訂季度、周、日期和事件。 在沒有Planning套件的情況下作為獨立套件購買時，此處說明的功能在Workfront中無法使用。
>
>如需當貴組織尚未購買Planning套件時，為Workfront Planning設定自訂季度之相關資訊，請參閱[啟用自訂季度](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。


## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 封裝</td> 
   <td><p>任何</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] 封裝</td> 
   <td><p>除了Workfront套件之外的任何Planning套件，或購買為獨立產品時的任何Planning套件</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] 授權</td> 
   <td><p>[!UICONTROL Workflow Standard] （如果購買了Workflow套件）</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] 授權</td> 
   <td><p>[!UICONTROL 規劃標準]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td>[!UICONTROL 系統管理員]</td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 設定Workfront Planning的自訂季度、日期和事件

<!--title might change at production??-->

根據您存取的環境而定，設定自訂季度、日期和事件的方式會有所不同。

### 在生產環境中設定Workfront Planning的自訂季度

{{step-1-to-setup}}

1. 按一下&#x200B;**[!UICONTROL 自訂季度]**。

1. Select **[!UICONTROL 啟用自訂季度]**。

1. 輸入自訂季度的名稱。 例如，「2021年第一財政年度」。
1. 自訂季度的Select開始和結束日期。

1. （選用） Select **開始新的自訂周順序**&#x200B;選項。

   選取後，此選項會在Planning時間表檢視中，將自訂季的開始設定為該季的第一個自訂周的開始。
1. （選擇性）在&#x200B;**自訂周標籤格式**&#x200B;區域，選擇自訂周標籤的&#x200B;**格式**。 從下列選項中選擇:

   * **W1、W2、W3 ...** 。 這是預設格式。
   * **FW1， FW2， FW3 ...**
   * **第1週、第2週、第3週……**
   * **自訂**

1. （視條件而定）如果您為&#x200B;**格式**&#x200B;欄位選取&#x200B;**自訂**，請輸入&#x200B;**自訂標籤**&#x200B;以識別自訂周數。

   自訂週會顯示在Planning時間表檢視中。

   >[!TIP]
   >
   >新增自訂標籤時，您最多可以輸入100個字元。
   >
   >您可以指定第一週的名稱，而接下來的幾週將使用相同的標籤，後面接著一個序號。
   >
   >例如，「會計週」的&#x200B;**自訂標籤**&#x200B;將新增「會計周1、會計周2、會計周3...」的標籤 到序列中的其餘周。

1. （選擇性）按一下&#x200B;**[!UICONTROL 新增自訂季度]**&#x200B;以新增其他自訂季度至系統。

1. （選擇性和條件性）若要在Workfront Planning中檢視自訂季度和周，請移至記錄型別頁面並開啟時間軸檢視。 檢視會顯示新的自訂季度和周。

   >[!TIP]
   >
   >如果您已設定這些引數，您可能需要重新整理頁面。


   如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

   >[!IMPORTANT]
   >
   > 如果季度之間存在間隔或重疊，則無法儲存自訂季度。
   >![含有重疊警告的自訂季度](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. （可選）前往記錄型別頁面並開啟時間表檢視。 檢視會顯示新的自訂季度。

   如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

   如需有關在Workfront中檢視自訂季度的資訊，請參閱[啟用自訂季度](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。

<div class="preview">

### 在預覽環境中設定Workfront Planning的自訂季度

除了自訂季度和周數之外，您也可以將自訂事件和假日新增至Planning時間表檢視。

{{step-1-to-setup}}

1. 按一下&#x200B;**[!UICONTROL 日期與事件]**。
1. 按一下下列其中一項，然後遵循下列各節中的步驟：

   * [自訂季度](#configure-custom-quarters)
   * [地區假日](#configure-regional-holidays)
   * [自訂活動](#configure-custom-events)

#### 設定自訂季度

1. 開始設定&#x200B;**日期與事件** （如上所述），然後按一下&#x200B;**自訂季度**。

   ![Planning的自訂季度](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. 輸入自訂季度的名稱。 例如，「2021年第一財政年度」。
1. 自訂季度的Select開始和結束日期。

1. （選用） Select **開始新的自訂周順序**&#x200B;選項。

   選取後，此選項會在Planning時間表檢視中，將自訂季的開始設定為該季的第一個自訂周的開始。
1. （選擇性）在&#x200B;**自訂周標籤格式**&#x200B;區域，選擇自訂周標籤的&#x200B;**格式**。 從下列選項中選擇:

   * **W1、W2、W3 ...** 。 這是預設格式。
   * **FW1， FW2， FW3 ...**
   * **第1週、第2週、第3週……**
   * **自訂**

1. （視條件而定）如果您為&#x200B;**格式**&#x200B;欄位選取&#x200B;**自訂**，請輸入&#x200B;**自訂標籤**&#x200B;以識別自訂周數。

   自訂週會顯示在Planning時間表檢視中。

   >[!TIP]
   >
   >新增自訂標籤時，您最多可以輸入100個字元。
   >
   >您可以指定第一週的名稱，而接下來的幾週將使用相同的標籤，後面接著一個序號。
   >
   >例如，「會計週」的&#x200B;**自訂標籤**&#x200B;將新增「會計周1、會計周2、會計周3...」的標籤 到序列中的其餘周。

1. （選擇性）按一下&#x200B;**[!UICONTROL 新增自訂季度]**&#x200B;以新增其他自訂季度至系統。

   >[!IMPORTANT]
   >
   > 如果貴公司已購買[!DNL Workfront Planning]，如果季度之間存在間隔或重疊，則您無法儲存自訂季度。
   >![自訂季度有重疊警告](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >只有[!DNL Workfront]個客戶才允許季之間的間隔和重疊。

1. （選擇性和條件性）若要在Workfront Planning中檢視自訂季度和周，請移至記錄型別頁面並開啟時間軸檢視。 檢視會顯示新的自訂季度和周。

   如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

   如需有關在Workfront中檢視自訂季度的資訊，請參閱[啟用自訂季度](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。


#### 設定地區假日

1. 開始設定&#x200B;**日期與活動** （如上所述），然後按一下&#x200B;**地區假日**。

   ![設定中的地區假日](assets/regional-holidays-in-setup.png)

1. 在&#x200B;**未選取行事曆**&#x200B;搜尋方塊中開始輸入國家/地區名稱，然後按一下+圖示以將其新增至&#x200B;**已選取行事曆**&#x200B;清單，或選取個別假日以新增至行事曆。

   在右側的行事曆預覽中，您開始看到與所選行事曆或假日相關聯的假日。

   Workfront會設定可用的行事曆，且無法加以編輯。
1. （可選）展開其中一個選取的日曆，並取消選取您不想包含的假日。

   行事曆會自動儲存。

1. 前往&#x200B;**主功能表** > **規劃** >工作區>記錄型別>時間表檢視，以檢視時間表檢視頂端的&#x200B;**假日和事件**&#x200B;區段。 您必須選取以將此區段顯示在檢視的&#x200B;**設定**&#x200B;中。

   如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

#### 設定自訂事件

1. 開始設定&#x200B;**日期與事件** （如上所述），然後按一下&#x200B;**自訂事件**。

   ![設定中的自訂事件](assets/custom-events-in-setup.png)

1. 執行下列其中一項：

   * 在預設&#x200B;**自訂活動**&#x200B;行事曆中開始輸入活動名稱，並新增&#x200B;**開始日期**&#x200B;和&#x200B;**結束日期**。

     >[!TIP]
     >
     >自訂事件行事曆預設為可用，但管理員可能會重新命名。
   * 從&#x200B;**下拉式功能表**，選取其他行事曆，或按一下&#x200B;**新增活動行事曆**&#x200B;以建立行事曆。 新增&#x200B;**名稱**，然後按一下&#x200B;**建立**。
   * 按一下「**上傳檔案**」新增包含您事件的CSV、Excel或iCalendar (.ics)檔案。
   * 連按兩下行事曆中的某天以開啟&#x200B;**新活動**&#x200B;方塊並新增自訂活動，選擇&#x200B;**名稱**、**活動行事曆**、**色彩**、**開始日期**&#x200B;以及&#x200B;**結束日期**&#x200B;以儲存它。

   在右側的行事曆預覽中，您會開始看見所選行事曆中的事件。

   行事曆會自動儲存。
1. （選擇性）若要從行事曆移除事件，請將游標移至行事曆左邊清單中的事件名稱上，然後按一下&#x200B;**更多** > **刪除**。 事件會立即從行事曆中移除，且無法復原。

1. 前往&#x200B;**主功能表** > **規劃** >工作區>記錄型別>時間表檢視，以檢視時間表檢視頂端的&#x200B;**假日和事件**&#x200B;區段。 您必須選取以將此區段顯示在檢視的&#x200B;**設定**&#x200B;中。

   如需詳細資訊，請參閱[管理時間表檢視](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

</div>
