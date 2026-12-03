---
title: 2027年第一季Financial Management增強功能
description: 2027年第一季Financial Management增強功能
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 0%
---

# 2027年第一季Financial Management增強功能

本頁面說明2027年第一季度發行版本對「預覽」環境所進行的Financial Management增強功能。 如上所述，這些增強功能將於生產環境中提供。

如需2027年第一季發行週期目前可用的所有變更清單，請參閱[2027年第一季發行概觀](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)。

## 使用者的生效日期職務角色

>[!NOTE]
>
>預覽： 2026年12月3日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日

您現在可以為使用者提供不同時段的不同職務角色。 編輯使用者設定檔時，請按一下&#x200B;**依日期定義角色**，選取主要角色與其他角色，輸入每個角色的配置百分比，並選取角色生效的日期。 您可以設定未來的開始日期、檢視使用者先前的角色，以及移除日期定義。

Workfront在計算財務資訊時，會使用在工作日期時有效的職務角色。 例如，使用者在擔任資深Designer期間記錄的時數，將按資深Designer費率計算成本及計費，即使使用者晉升為資深Designer亦然。 日期有效職務角色用於資源規劃工具中的實際成本與收入、計畫成本與收入、人員配置計畫及每小時成本。

直接在使用者設定檔上設定的成本費率或收費率，仍優先於職務角色費率。

如需詳細資訊，請參閱[編輯使用者的設定檔](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)和[收入與成本階層概覽](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md)。

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## 停用匯率

>[!NOTE]
>
>預覽： 2026年12月3日
>生產快速發行： 2026年12月17日
>適用於所有人的生產： 2027年1月21日

系統管理員現在可以從匯率清單中停用貨幣。

停用貨幣而非刪除貨幣可讓您稍後再次啟用。

已停用的貨幣不會顯示為清單選項。 例如，已停用的貨幣不能設為專案上的預設貨幣。 如果專案在停用前已設定該貨幣和匯率，則該貨幣仍會保留在專案上。

如需詳細資訊，請參閱[設定匯率](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)。
