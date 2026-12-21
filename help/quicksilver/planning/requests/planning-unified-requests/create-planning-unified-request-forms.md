---
title: 建立Adobe Workfront Planning統一請求Forms
description: 統一請求是Workfront Planning中的單一請求表單體驗。 使用它來收集工作要求、將要求路由至正確的位置，以及控制誰可以看到、共用和操作每個要求。
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4cf202e9fcb76213cce2c7d3bc1f2db38149ac92
workflow-type: tm+mt
source-wordcount: '977'
ht-degree: 5%
---

# 建立Adobe Workfront Planning統一的請求表單

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">此頁面上的資訊是指尚未普遍提供的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

{{planning-important-intro}}

建立請求表單，收集請求並根據您的路由設定建立專案、任務或問題。 如需背景資訊，請參閱[Adobe Workfront Planning統一請求總覽](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md)。

## 存取權要求

您需要下列其中一項：

- 系統管理員存取權
- 具有建立表單許可權的標準授權（針對Planning，管理記錄型別的存取權）

輕量級/團隊和自由使用者無法建立表單。

## 開始之前

- 決定表單要用於哪個模組：工作流程或計畫。
- 決定提交的請求應該建立什麼：專案、任務或問題。
- 如果表單建立任務或問題，請識別目標專案。
- 如果您打算公開共用表單，請勿使用計算欄位、查詢、原生欄位參考、連線欄位或私人欄位。 請參閱共用表單(#4-share-the-form)。

## &#x200B;1. 建立表單

1. 開始新的申請表單。
2. Select模組： **工作流程**&#x200B;或&#x200B;**計畫**。

   您在此處選擇模組，而非物件型別。 您可在繞線設定中選擇物件型別。
3. 為表單命名。

## &#x200B;2. 新增和設定欄位

1. 在輸入表單產生器中，新增欄位至表單。 若要建立新欄位，請使用產生器中的欄位建立選項。 新欄位也會新增至自訂表單產生器的欄位程式庫中。
2. 開啟每個欄位的設定以進行設定，例如標籤和所需狀態。
3. 避免下列不支援的欄位型別：Planning連線、統計、單行統計和檔案。

### 新增邏輯（選擇性）

使用邏輯產生器新增條件，而不寫入運算式。

| 邏輯型別 | 如何設定 |
| --- | --- |
| 驗證 | 定義條件並輸入不符合條件時顯示的錯誤訊息 |
| 可編輯性 | 符合條件時，請選擇&#x200B;**可編輯**&#x200B;或&#x200B;**唯讀** |
| 預設值 | Select （根據欄位型別提供的預設值選項） |
| 格式設定 | 選擇顏色狀態（負值、正值、資訊性、通知）和文字樣式（粗體、斜體、底線） |
| 顯示/略過 | 定義顯示或略過欄位的條件 |

選擇、日期和預先輸入欄位支援邏輯。

## &#x200B;3. 設定物件建立和繞線

1. 移至&#x200B;**設定→物件建立和路由**。
2. 在&#x200B;**動作**&#x200B;下拉式清單中，選取下列其中一項。 其下方的設定取決於您的選擇。

### 建立單一專案

| 設定 | 附註 |
| --- | --- |
| 專案範本 | 用來建立專案的範本 |
| 自訂表單 | 要附加的自訂表單 |
| 專案所有者 | 新專案的所有者 |
| 模組選擇器 | Select工作流程或計畫 |

- 如果您在模組選擇器中選取&#x200B;**工作流程**，您可以選擇設定&#x200B;**Portfolio**&#x200B;和&#x200B;**程式**。
- 如果您選取&#x200B;**計畫**，則必須設定&#x200B;**Workspace**、**記錄型別**、**記錄**&#x200B;以及&#x200B;**專案連線欄位**。

### 建立單一任務

| 設定 | 附註 |
| --- | --- |
| 目標專案 | 必要 |
| 被指派者 | |
| 自訂表單 | |
| 優先順序 | |
| 父系任務 | |

### 建立單一問題

| 設定 | 附註 |
| --- | --- |
| 目標專案 | 必要 |
| 問題型別 | |
| 被指派者 | |
| 自訂表單 | |
| 優先順序 | |

> **注意：**&#x200B;在「建立單一任務」和「建立單一問題」之間切換動作會刻意保留相容的共用欄位（父專案、受指派人、優先順序），並只清除目標物件型別無效的欄位。<!--from Clint G in slack: https://workfront.slack.com/archives/C0CSDVBLXV3/p1797287893591089-->

<!--
Old, not accurate: 
Changing the **Action** clears any fields you already configured and shows only the fields for the new selection. Choose the action before you fill in the other settings.
-->

## &#x200B;4. 共用表單

決定誰可以提交表單。

- **內部共用：**&#x200B;與特定使用者、團隊、角色、群組或公司共用。 這始終可用。
- **公開連結（工作流程表單）：**&#x200B;在「共用」對話方塊中開啟公開（「擁有連結的任何人」）選項，然後儲存。 如果公開選項未顯示，表示您的環境並未啟用它。

### 修正「無法共用」或「無法儲存」訊息

如果表單有外部使用者無法使用的欄位，Workfront會封鎖公開共用或儲存。 訊息會列出欄位名稱。

- **共用：** 「您無法公開共用表單，因為它包含下列外部使用者無法使用的欄位： {fields}。 請移除這些欄位，然後再試一次。」
- **儲存已公開的表單：** 「您無法儲存或發佈表單，因為它是公開共用的，而且包含下列外部使用者無法使用的欄位： {fields}。 請移除這些欄位，然後再試一次。」

若要修正此問題，請移除列出的欄位，然後重新共用或儲存。 僅限管理員區段內的欄位會計為受限制，即使欄位本身未標示為私人。

## &#x200B;5. 設定請求許可權

1. 選擇提交者在其請求中接收的預設許可權：
   - **檢視：**&#x200B;可以檢視和註解
   - **Contribute：**&#x200B;可以檢視、編輯和評論
   - **管理：** Contribute允許的所有專案，加上刪除
2. 或者，新增核准者。 透過表單提交的每個請求都會轉至他們進行核准。

## &#x200B;6. 發佈表單

1. 檢閱欄位、邏輯、路由和共用設定。
2. 發佈表單。

必須先發佈，然後才能共用表單進行提交。

## &#x200B;7. 驗證表單

1. 以提交者身分開啟表單並提交測試請求。
2. 確認已建立正確的專案、任務或問題。
3. 在提交的請求清單中，確認請求是否以預期狀態出現。

## 疑難排解

| 問題 | 可能的原因和修正 |
| --- | --- |
| 缺少公開共用選項 | 您的環境未啟用公開共用 |
| 無法儲存表單 | 此表單已公開共用，並包含外部使用者無法使用的欄位。 移除列出的欄位 |
| 路由欄位消失 | 您已變更&#x200B;**動作**。 重新設定新選取範圍的欄位 |
| 欄位型別無法使用 | 不支援Planning連線、統計、單行統計和檔案 |
| 提交者找不到表單 | 輕量版/團隊版和免費版使用者只能找到與他們共用的表格。 外部使用者只能透過公開連結提交 |


