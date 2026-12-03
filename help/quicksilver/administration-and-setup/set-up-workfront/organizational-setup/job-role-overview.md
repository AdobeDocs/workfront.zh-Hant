---
user-type: administrator
product-area: system-administration;user-management
navigation-topic: organization-setup
title: 工作角色總覽
description: 職務角色代表使用者可能填入的功能容量或技能集。 本文說明Adobe Workfront中工作角色的各種用法。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: dead6081-dfd2-4b1a-8be2-32a0ba813bc3
TQID: 'https://experienceleague.adobe.com/mnbklDR2PuLvTiu1QgzPih4Cp-jkZ2wy-pYj4-Qa5Zo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b524776012c6437f9b753b437093ecfd8a8d387b
workflow-type: tm+mt
source-wordcount: '504'
ht-degree: 3%
---
# 工作角色總覽

<!-- becky check me: Added the Preview notice below because this article now has highlighted date-effective job role content. The source says the date-effective-user-job-roles flag is currently on only for some customers (agency package, some sandboxes). Confirm whether the notice should instead say this is limited availability. Remove the notice and the preview highlighting when the feature is GA. -->

<div class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。</div>


職務角色代表使用者可能填入的功能容量或技能集。 本文說明[!DNL Adobe Workfront]中工作角色的各種使用方式。

如需有關管理工作角色的詳細資訊，請參閱下列文章：

* [建立和管理職務角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)
* [刪除職位角色](../../../administration-and-setup/set-up-workfront/organizational-setup/delete-job-roles.md)
* [停用職位角色](../../../administration-and-setup/set-up-workfront/organizational-setup/deactivate-job-roles.md)

您可以將工作角色用於下列用途：

* 您可以將使用者與工作角色建立關聯，以指出他們能夠執行的技能。 您可以將使用者與多個職位角色建立關聯。 如需詳細資訊，請參閱[新增使用者](../../../administration-and-setup/add-users/create-and-manage-users/add-users.md)和[編輯使用者的設定檔](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)。
<!-- becky check me: Added the next bullet to point to date effective job roles. Confirm the wording and placement. -->

* <span class="preview">您可以為使用者提供不同時間段的不同職務角色。 接著Workfront會使用工作日期當其計算成本和收入時有效的工作角色。 如需詳細資訊，請參閱[編輯使用者的設定檔](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)。</span>
* 使用[!DNL Workfront]資源管理工具時，您必須將使用者與工作角色相關聯。 在某些情況下，這是在[!DNL Workfront]中管理資源的先決條件。 如需詳細資訊，請參閱[開始使用資源管理](../../../resource-mgmt/resource-mgmt-overview/get-started-resource-management.md)。
* 您可以將工作角色新增至資源集區。 與新增角色相關聯的所有使用者都會成為資源集區的一部分。 如需詳細資訊，請參閱[建立資源集區](../../../resource-mgmt/resource-planning/resource-pools/create-resource-pools.md)
* 當您還不知道誰可能能夠完成工作時，可以使用工作角色作為預留位置，將其指派給工作專案。

  例如，在建立範本時，我們建議您建立任務與工作角色的關聯，目前還不清楚稍後會將哪個使用者指派給實際工作。 如需詳細資訊，請參閱下列文章：

  * [建立專案範本](../../../manage-work/projects/create-and-manage-templates/create-template.md)
  * [指派任務](../../../manage-work/tasks/assign-tasks/assign-tasks.md)
  * [指派問題](../../../manage-work/issues/manage-issues/assign-issues.md)

* 您可以將工作角色與專案、任務或問題核准流程建立關聯，任何可以履行工作角色的使用者都可以對核准做出決定。 如需詳細資訊，請參閱[建立工作專案的核准程式](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md)。
* 您可以與工作角色共用下列物件：

  * 專案
  * 任務
  * 問題
  * 專案組合
  * 計劃
  * 範本
  * 範本任務
  * 報告
  * 儀表板

    如需共用物件的相關資訊，請參閱[物件共用許可權簡介](../../../workfront-basics/grant-and-request-access-to-objects/sharing-permissions-on-objects-overview.md)。

* 建立請求佇列時，您可以將工作角色與路由規則產生關聯。 如需詳細資訊，請參閱[建立路由規則](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)。
* 您可以將版面配置範本指派給工作角色。 任何擁有指派的工作角色作為其主要角色的人都可以根據指派的版面配置範本檢視[!DNL Workfront]。

  >[!NOTE]
  >
  >如果將配置範本指派給使用者的使用者設定檔，該範本會優先於指派給其主要工作角色的範本。 如需詳細資訊，請參閱[將使用者指派給配置範本](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md)。

* 您可以使用[!DNL Adobe Workfront Scenario Planner]將職位角色指派給計畫和方案，以管理資源的可用性。 這需要[!DNL Scenario Planner]的額外授權。 如需詳細資訊，請參閱[開始使用 [!DNL Scenario Planner]](../../../scenario-planner/get-started-with-scenario-planning.md)。

