---
title: 2027年第一季度管理員增強功能
description: 2027年第一季度管理員增強功能
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 0%
---

# 2027年第一季度管理員增強功能

本頁說明管理員在2027年第一季度版本中對「預覽」環境所做的增強功能。 如上所述，這些增強功能將於生產環境中提供。

如需2027年第一季發行週期目前可用的所有變更清單，請參閱[2027年第一季發行概觀](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)。

## 新的系統偏好設定，可在大量編輯中套用進階顯示邏輯

>[!NOTE]
>
>預覽： 2026年12月3日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日
>[!BADGE 工作流程Prime或更高版本]{type=Informative}

您現在可以使用系統偏好設定中的新設定，設定當大量編輯物件時進階顯示邏輯是否運作。

選取&#x200B;**在大量編輯中啟用進階顯示邏輯**&#x200B;時，會在大量編輯物件期間評估並套用進階顯示邏輯。 欄位的可見度和行為會根據設定的規則和條件動態控制。

未選取此選項時，邏輯不會套用至大量選取物件上的欄位。

目前，選項僅適用於進階顯示邏輯，不適用於任何其他邏輯型別。

如需詳細資訊，請參閱[設定系統偏好設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)和[新增邏輯規則至自訂表單和欄位](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)。

## 將基本顯示邏輯轉換為進階顯示邏輯

>[!NOTE]
>
>預覽： 2026年12月3日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日
>[!BADGE 工作流程Prime或更高版本]{type=Informative}

當您將基本顯示邏輯套用至自訂表單上的欄位並開啟進階邏輯選項時，現有的基本邏輯會自動轉換為進階顯示邏輯公式。 您不需要重新建立邏輯。

如需詳細資訊，請參閱[新增邏輯規則至自訂表單和欄位](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)。

## 在版面配置範本中將自訂應用程式新增為釘選頁面

>[!NOTE]
>
>預覽： 2026年12月3日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日

系統使用者目前可以前往Workfront中的自訂應用程式，並將其設定為個人釘選頁面。 此增強功能可讓管理員將自訂應用程式新增為版面配置範本中的釘選頁面。

自訂應用程式必須個別建立，才能在版面配置範本中作為釘選頁面選項使用。

如需詳細資訊，請參閱[使用版面配置範本自訂釘選頁面](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md)和[使用Adobe App Builder為Workfront建立自訂應用程式](/help/quicksilver/app-builder/app-builder.md)。

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## 自訂季度變更

>[!NOTE]
>
>預覽： 2026年12月3日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日

「設定」中的「自訂季度」區域已重新命名為「日期和事件」。

根據貴公司已購買的套件，您作為系統管理員可能會遇到以下情況：

* 對於擁有Workfront套件的客戶， 「設定」中的「自訂季度」區域已重新命名為「日期和事件」 。 這些客戶在該區域的功能沒有改變。
* 對於擁有Workfront和Planning套件的客戶，除了將「自訂季度」區域重新命名為「日期」和「事件」外，還將以下三個區段新增到新區域中：
  * 自訂季度
  * 地區假日
  * 自訂活動

您現在可以在其他區域設定自訂行事曆，包括假日或自訂活動。 假日和自訂事件會顯示在Workfront Planning的時間軸和行事曆檢視中。 在Workfront中看不到這些專案。

如需詳細資訊，請參閱[設定自訂季度、日期和事件](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。

## 公式常數

>[!NOTE]
>
>預覽： 2026年12月2日
>生產快速發佈：待定
>適用於所有人的生產環境：待定

管理員現在可以建立公式常數：可在計算欄位中參考的全域定義、可重複使用的運算式。 在&#x200B;**設定** > **自訂Forms** > **公式常數**&#x200B;中定義一次運算式，然後在多個自訂表單的計算欄位中使用{CONST:constantName}語法參考該運算式，而不會重複計算邏輯。 公式常數也可以參考其他公式常數。

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## 週期性時程表及小時型別清單的介面更新

>[!NOTE]
>
>預覽： 2026年11月19日
>生產快速發行： 2026年11月19日
>適用於所有人的生產： 2026年11月19日
>[!BADGE 不在排程]{type=Neutral}內

我們已更新「設定」區段中「週期性時程表」和「小時型別」清單的外觀和風格，並將其轉換為增強型清單。

如需詳細資訊，請參閱[使用增強型清單](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md)。

## 適用於Workfront Planning的環境升級

>[!NOTE]
>
>生產和沙箱快速發行： 2026年11月12日
>適用於每個人的生產、預覽、沙箱： 2026年12月17日
>[!BADGE 不在排程]{type=Neutral}內

>[!NOTE]
>
>Workfront Planning的環境促銷活動僅適用於已購買Workfront Planning套件以及Workflow套件的客戶。 已購買Workfront Planning作為獨立產品的客戶無法使用此功能。

Workfront管理員現在可以將Workfront Planning工作區及其物件從一個環境提升至另一個環境，因此您不再需要手動重建設定。 這樣可節省時間並減少手動設定帶來的錯誤。

不屬於匯出工作區的記錄、自動化和欄位無法提升。

此功能需要Prime或Ultimate Workflow及Planning套件、標準授權和Workfront管理員存取權。

如需詳細資訊，請參閱[使用Workfront Planning的環境升級](/help/quicksilver/planning/general/planning-environment-promotion.md)。

## 移除附加自訂表單的許可權

>[!NOTE]
>
>預覽： 2026年10月29日
>生產快速發行： 2026年11月12日
>適用於所有人的生產： 2027年1月21日

共用自訂表單時，您現在可以為具有表單管理存取許可權的使用者設定許可權，以從表單附加至的物件中移除表單。

如需詳細資訊，請參閱[共用自訂表格](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)。

## 將自訂欄位標籤為精選欄位

>[!NOTE]
>
>預覽： 2026年10月29日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日

您現在可以在欄位清單或自訂表格設計工具中，將自訂欄位標示為精選欄位。 當您使用某些清單和報告（例如專案、任務和問題清單）並建立篩選器、檢視和群組時，這些欄位會顯示在&#x200B;**精選欄位**&#x200B;區段中的可用欄位清單頂端。

標示為精選的欄位也會出現在表單設計工具的欄位資料庫頂端。

如需詳細資訊，請參閱[建立自訂表格](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

## 變更格式時已在自訂欄位上驗證的值

>[!NOTE]
>
>預覽： 2026年10月29日
>生產快速發行： 2026年11月12日
>適用於所有人的生產： 2027年1月21日

現在，當您將現有的文字自訂欄位格式變更為數字或貨幣時，系統會檢查不相容的值。

如果欄位的現有值都是數字，則系統僅會更新欄位格式。 但是，如果任何現有值為非數值，系統會顯示警告訊息，指出當您儲存欄位時，系統會清除不相容的值。

如需詳細資訊，請參閱[建立自訂表格](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

## 變更記錄現在會追蹤畫布控制面板物件

>[!NOTE]
>
>預覽： 2026年10月29日
>生產快速發行： 2026年10月29日
>適用於所有人的生產： 2026年10月29日
>[!BADGE 不在排程]{type=Neutral}內

變更歷史記錄現在會記錄對畫布儀表板的變更。 您可以檢視誰建立、更新或刪除了儀表板或報表，以及他們何時進行該操作及變更了哪些內容。

若要開始追蹤畫布儀表板變更，您必須在「設定>變更追蹤>設定」中設定&#x200B;**儀表板**、**報表**&#x200B;和&#x200B;**報表設定**&#x200B;物件。

如需詳細資訊，請參閱[檢視及管理變更記錄](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md)。
