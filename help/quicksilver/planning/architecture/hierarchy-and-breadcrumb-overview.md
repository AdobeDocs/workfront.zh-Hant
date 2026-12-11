---
title: 階層與階層連結概觀
description: 身為工作區管理員，您可以在Adobe Workfront Planning中的連線記錄型別與其他物件型別之間，定義彈性但結構化的階層。 階層是記錄型別之間的連線，或記錄型別與Workfront專案之間的連線。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: de066d44-d214-47cc-8483-37c2623585ea
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/5fAVg3RVgnHdJraHxLwM-u4rrUwzou9wDzR6KUKW1xY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1130'
ht-degree: 0%
---
# 階層與階層連結概觀

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

身為工作區管理員，您可以在Adobe Workfront Planning中的連線記錄型別與其他物件型別之間，定義彈性但結構化的階層。

階層是記錄型別之間的連線，或記錄型別與Workfront專案之間的連線。

如需建立階層的相關資訊，請參閱[建立工作區階層](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md)。

下列是在工作區中使用階層的好處：

* 組織工作，以反映您的團隊實際規劃、運作及交付的方式。
* 讓使用者透過參考一組階層連結來瞭解他們在系統中的位置，如何連結記錄型別，以及策略如何進入執行。
* 提供更佳的導覽功能，並為所有工作流程建立清楚度和持續性。
* 定義符合組織運作方式的流程，支援所有工作階段的彈性與一致性。

## 使用階層時的注意事項

* 您最多可以為一個工作區建立5個階層。
* 您最多可以在一個階層中連線4個記錄和物件型別。
* 記錄型別之間的連線會進一步轉移至這些型別記錄之間的連線。 您可以在它們的階層連結<!--<span class="preview">or the hierarchy map tab</span>-->中檢視記錄連線。
* 您只能在工作區階層中連線下列物件型別：
  * 記錄屬於您建立階層之工作區的型別。
  * Workfront專案。 Workfront專案無法新增為其他記錄型別的父項。 它們永遠是階層中的最後一個物件型別。
* 您無法在階層中新增下列物件型別：
  * 來自其他工作區的記錄型別，即使這些記錄型別設為可連線或全域記錄型別亦然。 只有在全域記錄型別已新增至您建立階層的工作區時，您才可以將全域記錄型別新增至階層。
  * 所有其他Workfront物件。
  * Adobe Experience Manager Assets或內容片段。
* 階層可同時包含Planning記錄型別和Workfront專案。

  例如，您可以將具有規劃策略和Workfront專案的Campaign記錄型別當做相同工作區階層中的子項。

* 如果選取的記錄型別之間已經存在連線，系統會重複使用現有的連線。
* 如果沒有任何連線，Workfront會在階層設定中建立一個連線。
* 對於要包含在階層中的記錄和物件型別，必須為連線的欄位開啟&#x200B;**在連結的記錄型別上建立對應的欄位**&#x200B;設定。
* 如果記錄型別是階層的一部分，則無法刪除該記錄型別。
* 如果欄位中參照的記錄型別是階層的一部分，則無法刪除連線欄位。 您必須先從階層中移除記錄型別或刪除階層，才能刪除記錄型別。
* 您可以從連線的記錄型別中刪除查詢欄位。 無法復原欄位中的資訊。
* 以下是階層設定的規則：
  * 在指定的工作區中，記錄型別只能有一個父記錄型別。

    例如，策略記錄型別不能同時具有行銷活動和目標籤錄型別作為相同工作區中的父級。
  * 記錄型別可以是多個階層中的父項。

    例如，一個工作區中可以有三個不同的階層，而且每個階層都可以將「行銷活動」當作其父記錄型別。
  * 當您將一個記錄連線到多個或多個或多個記錄型別時，可以將一個記錄連線到多個相同型別的父記錄。

    例如，策略A可同時屬於促銷活動X和促銷活動Y。
  * 一個記錄型別一次只能連線到一個子記錄型別。 子記錄型別也可以是另一個記錄型別的父記錄型別。

    例如，行銷活動記錄型別可以是相同階層（戰術）中僅一個其他記錄型別的父級，而戰術則可以是計畫的父級，而計畫可以是專案的父級。
  * 記錄型別不能是同一工作區中一個階層的父項，也不能是另一個階層的子項。
  * 將全域記錄型別新增至多個工作區後，它們可能會出現在多個階層內的多個工作區中。

    例如，如果促銷活動是全域記錄型別，且屬於Workspace 1的階層，則可將其新增為Workspace 2的現有記錄型別，並成為該階層的一部分。 但是只有當在Workspace 1中指定為全域記錄型別，但未新增到Workspace 2時，它才能成為Workspace 2中階層的一部分。
  * 當連線的記錄型別是階層的一部分時，您可以從子記錄型別連線一個記錄，到從父記錄型別連線最多10個記錄。

    例如，如果您在作為父項的「行銷活動」與作為子項記錄的「角色」之間建立階層，則可以將相同的角色連線到最多10個行銷活動。
  * 如果您的組織購買了Adobe GenStudio for Performance Marketing套件，則有下列情況：

    * 您無法從Planning記錄型別連線到GenStudio記錄型別。
    * 您可以在GenStudio工作區中連結GenStudio記錄型別。
    * 您可以將GenStudio Brands連線至GenStudio記錄型別和Planning記錄型別。
    * 您不能在階層中包含GenStudio品牌。

## 檢視階層連結時的注意事項

當您在記錄型別之間建立階層時，它們會對屬於這些記錄型別的記錄產生階層連結。

例如，如果您建立階層並連結「促銷活動」與「戰術」，然後連結「活動」，當您導覽至階層中連線之任何型別的記錄時，您可以檢視記錄在階層中的放置位置。 如果記錄顯示在多個工作區中，您可以檢視每個工作區中的路徑（從階層連結中的工作區名稱開始）。

![階層連結](assets/breadcrumbs-on-activities-planning-only.png)

<!--
<div class="preview">

In addition, you can view connections between records in the hierarchy map on the Connections tab of a record. For information, see [Manage the record page](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>

-->

考慮以下事項：

* 階層連結會顯示在記錄的預覽區域中，以及記錄的詳細資訊頁面中。
* 如果記錄型別是多個階層的一部分，您可以從記錄頁面上的記錄階層連結切換階層。
* 如果階層中的記錄型別有多個記錄，您可以從階層連結中選取記錄。
* 如果貴公司同時購買Workfront和Planning套件，階層連結可跨Workfront和Planning運作。

  例如，檢視連結至Planning行銷活動和戰術以及Workfront產品組合和方案的專案時，您可以從階層連結在Planning和Workfront物件型別之間切換。

  如需詳細資訊，請參閱[建立工作區階層](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md)。
* 當您編輯記錄時，所有工作區及記錄所屬的所有階層都會顯示變更。
