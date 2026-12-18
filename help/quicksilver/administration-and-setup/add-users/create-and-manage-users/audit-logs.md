---
title: 稽核記錄概觀
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: 作為Adobe Workfront管理員，您可以使用稽核記錄來追蹤過去90天期間在系統中觸發的使用者變更。
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 6adb4146-42fd-4eda-b46f-c61d7ff71df6
TQID: 'https://experienceleague.adobe.com/b8KE8bhRtjvjNMP7PITNODthh1ihA-RufLVZZFo427A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1661'
ht-degree: 3%
---
# 稽核記錄概觀

<!--Audited: 08/2025-->

身為Adobe Workfront管理員，您可以使用下述稽核記錄追蹤過去90天內系統中觸發的使用者變更。

如需有關檢視和篩選您想要在這些稽核記錄中檢視內容的指示，請參閱[檢視和匯出稽核記錄](../../../administration-and-setup/add-users/create-and-manage-users/view-and-export-audit-logs.md)。

## 您可以在稽核記錄檔中找到的資訊

下列欄位會記錄在每個稽核記錄專案中：

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">日期與時間</td> 
   <td>動作發生的時間。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">記錄類型</td> 
   <td>稽核記錄的型別，例如「存取層級」或「自訂表格」。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">使用者名稱</td> 
   <td> <p>執行動作之使用者的名稱。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">動作</td> 
   <td> 使用者執行的動作，例如「變更」、「建立」和「刪除」。 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">物件</td> 
   <td> 受動作影響的物件名稱。 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">詳細資料</td> 
   <td>此動作的其他詳細資料。 將滑鼠移到文字上以讀取完整訊息。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">IP 位址</td> 
   <td> <p>執行動作時執行動作之使用者的IP位址。</p> <p>某些系統動作無法使用IP位址。</p> </td> 
  </tr> 
 </tbody> 
</table>

## 稽核記錄型別和觸發它們的動作

* [所有記錄類型](#all-log-types)
* [存取層級](#access-level)
* [企業設定檔](#business-profiles)
* [業務規則](#business-rules)
* [公司](#company)
* [條件](#condition)
* [自訂欄位](#custom-field)
* [自訂表單](#custom-forms)
* [自訂節](#custom-section)
* [匯率](#exchange-rate)
* [群組](#group)
* [工作角色](#job-role)
* [Portfolio轉換](#portfolio-conversion)
* [主要資料夾](#primary-folder)
* [優先順序](#priority)
* [專案喜好設定](#project-preference)
* [嚴重性](#severity)
* [狀態](#status)
* [沙箱重新整理](#sandbox-refresh)
* [任務和問題偏好設定](#tasks-issues-preferences)
* [使用者](#user)
  <!--* [Login Attempt](#login-attempt)-->

### 所有記錄類型

稽核記錄會記錄下列專案：

* 成功的登入
* 明確登出
* Workfront處理的登入失敗事件，包括在Adobe Admin Console上線後從其驗證服務接收的事件。

涵蓋範圍取決於驗證流程。 這些記錄檔並非Adobe IMS或外部身分提供者驗證嘗試失敗的完整記錄，而且不一定記錄每個工作階段到期或終止的時間。

專案不會將瀏覽器與行動活動區分開來，也不一定代表全新的互動式登入。

當Workfront管理員使用登入身份時，產生的登入稽核專案在「使用者名稱」欄位中顯示「系統」，而不是個別使用者的名稱。 系統歸因也用於其他系統內容事件，其本身不會識別「登入身份」動作。

### 存取層級 {#access-level}

當使用者執行下列其中一項動作時，系統會產生「存取層級」記錄專案：

* 建立存取層級
* 刪除存取層級
* 變更存取層級：

  * 修改授權型別
  * 變更專案、任務、問題、投資組合、計畫、報告、檔案、使用者或範本的許可權

    >[!NOTE]
    >
    >系統不會記錄對財務資料或以下存取型別的任何許可權變更：檢視和編輯。
    >
    >例如，如果使用者將「規劃工具」存取型別從「檢視」變更為「編輯」，則系統不會顯示「微調您的設定」下拉式選單中所包含的資訊。

### 企業設定檔

當使用者執行下列其中一項作業時，系統會產生「企業設定檔」稽核記錄專案：

* 建立企業設定檔
* 編輯企業檔案：
* 刪除企業檔案

### 業務規則

Business Rules僅適用於已購買Ultimate Workfront套件的客戶。 如需詳細資訊，請參閱[建立和編輯商業規則](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/business-rules.md)。

當使用者執行下列其中一項作業時，系統會產生「商業規則」稽核記錄專案：

* 建立商業規則
* 編輯商業規則：

  * 重新命名
  * 新增或移除運算式
  * 變更觸發器

* 刪除商業規則

### 公司 {#company}

當使用者執行下列其中一項作業時，系統會產生「公司」稽核記錄專案：

* 建立公司
* 變更公司：

  * 重新命名
  * 新增或移除成員
  * 在其群組欄位中新增、編輯或刪除值
  * 新增或編輯工作角色的公司收費率
  * 移除工作角色的公司收費率
  * 將其設為組織的主要公司
  * 附加或移除自訂表單

* 刪除公司

如需有關狀態的詳細資訊，請參閱[狀態概觀](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md)。

### 條件 {#condition}

當使用者執行下列其中一個動作時，系統會產生「條件」稽核記錄專案：

* 建立條件
* 變更條件：

  * 變更名稱
  * 變更顏色
  * 設為預設值
  * 變更或移除條件的說明
  * 隱藏或顯示條件

* 刪除條件

如需設定工作角色的詳細資訊，請參閱[建立或編輯自訂條件](../../../administration-and-setup/customize-workfront/create-manage-custom-conditions/create-edit-custom-conditions.md)。

### 自訂欄位 {#custom-field}

當使用者執行下列其中一個動作時，系統會產生「自訂欄位」稽核記錄專案：

* 建立自訂欄位
* 變更自訂欄位：

  * 變更API名稱、標籤、指示或格式
  * 變更顯示型別

    僅當欄位是以下型別之一時，此選項才可用：單行、段落、下拉式清單、核取方塊、選項按鈕

  * 變更欄位大小

    只有當欄位是以下其中一種型別時，才能使用此功能：單行、段落、RTF文字

  * 新增、移除或隱藏欄位選擇
  * 編輯欄位選擇標籤或值
  * 設定預設為選取或未選取的欄位選擇
  * 設定下拉式欄位以允許多個選取專案或單一選取專案
  * 設定日期欄位以顯示或不顯示當日時間
  * 編輯超連結或變更描述性文字欄位中的值

* 刪除自訂欄位
* 共用自訂欄位

### 自訂表單 {#custom-form}

當使用者執行下列其中一項動作時，系統會產生自訂Forms稽核記錄專案：

* 建立自訂表單
* 變更自訂表格：

  * 變更名稱或說明
  * 啟用或停用作用中
  * 新增或移除欄位或區段
  * 對於自訂區段，會變更「其他設定」底下的設定
  * 將欄位變更為必要或非必要
  * 變更自訂欄位中的計算
  * 隱藏或顯示「指示」暫留文字中與計算欄位相關聯的公式
  * 啟用或停用更新先前的計算
  * 新增或變更欄位邏輯

    <!--   
     <li data-mc-conditions="QuicksilverOrClassic.Draft mode"><p>Adds or changes a filter for a typeahead field</p></li>   
     -->

* 刪除自訂表單
* 共用自訂表單

### 自訂區段 {#custom-section}

當使用者在自訂表單中執行以下動作之一時，系統會產生「自訂區段」稽核記錄專案：

* 建立自訂區段
* 變更自訂區段的名稱或說明
* 刪除自訂部分

如需自訂表單中自訂區段的資訊，請參閱[建立自訂表單](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

### 匯率 {#exchange-rate}

當使用者執行下列其中一個動作時，系統會產生「匯率」稽核記錄專案：

* 建立匯率
* 變更匯率：

  * 新增貨幣
  * 變更貨幣的匯率
  * 將貨幣設定為整個系統的所有專案和報表的基礎（預設）貨幣

* 刪除匯率

如需設定匯率的詳細資訊，請參閱[設定匯率](../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)。

### 群組 {#group}

當使用者執行下列其中一個動作時，系統會產生「群組」稽核記錄專案：

* 建立群組
* 刪除群組
* 變更群組：

  * 新增或移除使用者
  * 新增或移除子群組

### 職務角色 {#job-role}

當使用者執行下列其中一個動作時，系統會產生「工作角色」稽核記錄專案：

* 建立工作角色
* 變更工作角色：

  * 變更名稱
  * 新增、變更或移除說明
  * 新增、變更或移除每小時成本（成本/小時）
  * 新增、變更或移除帳單費率（計費/小時）

* 刪除工作角色

如需設定工作角色的詳細資訊，請參閱[建立和管理工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)。

### Portfolio 轉換

產品組合轉換為使用企業儲存時的記錄。

如需詳細資訊，請參閱[Adobe雲端儲存空間概觀](/help/quicksilver/review-and-approve-work/esm-overview.md)。

### 主要資料夾

記錄建立、重新命名、移動、刪除和共用與任務相關的主要檔案資料夾的變更，以及儲存Adobe雲端儲存空間檔案的發行專案。


<!--

### Login Attempt {#login-attempt}

this filter was removed, no longer visible in the UI; however this information is still visible if you choose "All Log Types", so I moved what Garnik Nersisyan told me to update here to that section instead - see slack - https://workfront.slack.com/archives/CK10D8X53/p1795437469739109?thread_ts=1795162441.606009&cid=CK10D8X53
-->

<!--
Old note for this section:
Delete me October 2026
-->

<!--
Old text, Garnik asked me to replace it with the below text instead:

The system generates a Login Attempt audit log entry when a user does one of the following actions:

* Logs in, logs out, or fails a login attempt in Workfront (in a browser and in the mobile app)
* Logs in, logs out, or fails a login attempt in any Workfront integration (such as Workfront for Slack)
* Logs in or logs out of the Workfront API

Login Attempt Logs do not record when a Workfront administrator uses the Log In As feature.
-->

<!--

I got a slack from Miyuki Hazeyama and Garnik Nersisyan on Dec 2 that said this is still working, so I made the note available again (above) and I hid this note because they said this is inaccurate: 

>[!NOTE]
>
>Because all organizations have been onboarded to the Adobe Admin Console, this feature is no longer available.See your network or IT administrator if you need more information.
-->

<!-- 
this info is valid, per Garnik, but needs to be under All Log Types; I moved it there: 

The audit logs record the following: 

* A successful login
* An explicit logout
* A failed-login event processed by Workfront, including events received from its authentication service after Adobe Admin Console onboarding.

Coverage depends on the authentication flow. These logs are not a complete record of failed Adobe IMS or external identity-provider authentication attempts, and not every session expiration or termination is necessarily recorded. 

Entries do not distinguish browser from mobile activity and do not necessarily represent a fresh interactive login.

When a Workfront administrator uses Log In As, the resulting login audit entry displays System in the User Name field rather than an individual user's name. System attribution is also used for other system-context events and does not, by itself, identify a Log In As action.
-->


### 優先順序 {#priority}

當使用者執行下列其中一個動作時，系統會產生「優先順序」稽核記錄專案：

* 建立優先順序
* 變更優先順序：

  * 變更名稱
  * 變更顏色
  * 設為預設值
  * 新增、變更或移除優先順序的說明
  * 隱藏或顯示優先順序

* 刪除優先順序

如需設定優先順序的詳細資訊，請參閱[建立及自訂優先順序](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md)。

### 專案偏好設定 {#project-preference}

當使用者執行下列其中一個動作時，系統會產生「專案偏好設定」稽核記錄專案：

* 建立自訂季度
* 變更專案偏好設定：

  * 鎖定或解除鎖定
  * 變更其中一個設定
  * 啟用、停用或編輯它
  * 編輯時間表計算

* 刪除自訂季度

如需有關專案偏好設定的詳細資訊，請參閱[設定全系統的專案偏好設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)。

### 嚴重程度 {#severity}

當使用者執行下列其中一個動作時，系統會產生「嚴重程度」稽核記錄專案：

* 建立問題嚴重程度
* 變更問題嚴重性：

  * 變更名稱
  * 變更顏色
  * 設為預設值
  * 變更或移除嚴重程度的說明
  * 隱藏或顯示嚴重性

* 刪除問題嚴重程度

如需設定職位角色的詳細資訊，請參閱[建立或自訂問題嚴重程度](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-issue-severities.md)。

### 沙箱重新整理

紀錄沙箱重新整理的排程和取消。 它不會記錄重新整理的完成。

### 狀態 {#status}

當使用者執行下列其中一個動作時，系統會產生「狀態」稽核記錄專案：

* 在系統或群組層級上建立狀態
* 變更系統或群組層級的狀態：

  * 重新命名
  * 設為預設狀態
  * 鎖定或解除鎖定
  * 隱藏或取消隱藏它
  * 變更顏色或說明

* 刪除系統或群組層級的狀態

如需有關狀態的詳細資訊，請參閱[狀態概觀](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md)。

### 任務和問題偏好設定 {#tasks-issues-preferences}

當使用者以下列方式之一變更任務與問題偏好設定時，系統會產生「任務與問題偏好設定」稽核記錄專案：

* 鎖定或解除鎖定偏好設定
* 變更偏好設定的設定
* 變更任務、問題或請求的存取設定

如需有關任務和問題偏好設定的詳細資訊，請參閱[設定全系統的任務和問題偏好設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)。

### 使用者 {#user}

當使用者執行下列其中一個動作時，系統會產生「使用者」稽核記錄專案：

* 建立使用者

  <!--
  DRAFTED IN FLARE:
  Gevorg checking with Jonah on whether this note should be here:
  
  -->

  >[!NOTE]
  >
  >由於所有組織都已上線至Adobe Admin Console，因此此功能已無法使用。如需詳細資訊，請洽詢您的網路或IT管理員。

* 刪除使用者
* 變更使用者的存取層級、公司、團隊或群組
* 啟動使用者
* 停用使用者
