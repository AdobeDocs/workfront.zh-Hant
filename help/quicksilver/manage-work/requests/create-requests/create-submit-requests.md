---
product-area: requests
navigation-topic: create-requests
title: 建立並提交請求
description: 計畫工作在Adobe Workfront中以專案和任務表示。 不過，您可能會在一個環境中工作，其中未計畫的工作（以隨機請求的形式）可以隨時進入。 Workfront透過使用請求佇列提供可容納這種環境型別的工作流程。
author: Alina
feature: Work Management
exl-id: 8b023a3d-326d-4d63-9e1e-8171553a9e23
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/6meiGiiAKIASHWC5a8p7WnQ9W1JY0xL71LsUqbAAukY
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2953'
ht-degree: 1%
---
# 建立及提交請求

<!--Audited: 03/2026-->

<!--
<p>(NOTE: Linked to the UI - do not change/ remove; THIS IS NOW SPLIT IN THREE ARTICLES>> MAKE SURE THE TRANSITION TO THE OTHER TWO IS CLEAR SINCE THIS IS LINKED TO UI)</p>
<p>(NOTE: this article is linked from Submitting Workfront Requests from Salesforce) </p>
-->

<span class="preview">本頁醒目提示的資訊指出尚未普遍可用的功能。 它僅在預覽環境中可供所有客戶使用。 在「預覽」版發行後，啟用的客戶每月可在「生產」環境中使用相同的功能。</span>

<span class="preview">如需快速發行資訊，請參閱[為您的組織啟用或停用快速發行](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

計畫工作在Adobe Workfront中以專案和任務表示。 不過，您可能會在一個環境中工作，在這種環境中，非計畫工作（以請求的形式）可以隨時進入。 Workfront透過使用請求佇列提供可容納這種環境型別的工作流程。

在「請求佇列」中建立請求後，您可以將請求指派給完成者，或將其轉換為任務或專案。\
如需將問題轉換為任務或專案的詳細資訊，請參閱文章[在Adobe Workfront中轉換問題的概觀](../../../manage-work/issues/convert-issues/convert-issues.md)。

您可以透過下列方式建立Workfront請求：

* 從頭開始，如本文所述。
* 從草稿。 如需詳細資訊，請參閱[從草稿建立請求](../../../manage-work/requests/create-requests/create-requests-from-drafts.md)。
* 從現有請求，透過複製和提交副本。 如需詳細資訊，請參閱[複製並提交請求](../../../manage-work/requests/create-requests/copy-and-submit-requests.md)。

如果貴公司已購買Adobe Workfront Planning，您也可以透過下列方式，從頭開始建立Workfront Planning請求：

* 從Workfront Planning請求表單的連結。

* 從Workfront請求區域中的Workfront計畫請求表單。

Planning請求會在Workfront Planning中建立記錄。

如需詳細資訊，請參閱本文中的[使用Workfront Planning要求表單](#create-requests-using-a-workfront-planning-request-form)建立要求。

本文說明如何使用Workfront請求佇列建立和提交Workfront請求。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 封裝</td> 
   <td> <p>任何Workfront或Workflow套件</p>
   <p>您必須有任何Adobe Workfront Planning套件才能建立Planning請求</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td> <p>Workfront Contributor或更高版本</p>
   <p>Workfront請求或更高版本</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>編輯問題的存取權</p>  </td> 
  </tr>  
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用請求佇列的先決條件

本節中的資訊適用於Workfront請求佇列。 如需Planning要求表單的相關資訊，請參閱[在Adobe Workfront Planning中建立和管理要求表單](/help/quicksilver/planning/requests/create-request-form.md)。

Workfront管理員必須先建立請求佇列，並讓使用者可以使用此功能。 擁有規劃者授權和編輯專案存取權及管理特定專案許可權的使用者也可以建立請求佇列。

如需有關如何建立請求佇列的資訊，請參閱文章[建立請求佇列](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)。

Workfront管理員必須建立「請求佇列」的下列元件：

* 處於目前狀態的專案，已發佈為說明請求佇列。
* 佇列主題。\
  如需詳細資訊，請參閱文章[建立佇列主題](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md)。

* 路由規則。\
  如需詳細資訊，請參閱文章[建立路由規則](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)。

* （選用）主題群組。\
  如需詳細資訊，請參閱文章[建立主題群組](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md)。

* （選用）要求自訂表格。\
  如需詳細資訊，請參閱文章[建立自訂表格](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

* （選用）要求核准流程。\
  如需詳細資訊，請參閱文章[建立工作專案的核准程式](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md)。

## 在Workfront網頁應用程式中建立請求並產生草稿

當您在Workfront網頁應用程式中建立請求時，Workfront會先將請求儲存為草稿，然後再提交。 當您選取請求佇列並開始輸入資訊時，Workfront會立即建立草稿。

您可以繼續提交請求，也可以儘可能填寫可用資訊，並離開請求以稍後完成。 Workfront會儲存您啟動的草擬請求。

您可在下列的請求體驗區域找到草擬的請求：

* 新的請求體驗：請求清單。 草稿為狀態為「草稿」的請求。
* 舊版請求體驗：請求清單的「草稿」資料夾。

>[!IMPORTANT]
>
>使用草稿時，請考量下列事項：
>
>* 當您從協力廠商應用程式提交草稿請求時，Workfront不會建立草稿請求，例如透過電子郵件傳送至Workfront，或使用任何其他應用程式建立草稿。 當您從Workfront網頁應用程式外部提交請求時，該請求會儲存在已提交區段中。
>* 如果請求佇列的結構變更，您將無法再存取現有的草稿。 例如，如果移除佇列主題或新增主題群組，則無法再存取已儲存的草稿。
>
>* 絕不會刪除草稿。 這些請求會保留在Workfront中，直到您提交這些請求，且這些請求變成已提交請求，或您將其刪除為止。

如需有關從現有草稿建立要求的資訊，請參閱[從草稿建立要求](../../../manage-work/requests/create-requests/create-requests-from-drafts.md)。 如需有關刪除請求草稿的資訊，另請參閱[刪除提交的請求或請求草稿](../../../manage-work/requests/create-requests/delete-request-draft.md)。

若要在Workfront網頁應用程式中建立請求：

{{step1-to-requests}}

1. （選擇性和條件性）Select畫面右上角的&#x200B;**切換至新體驗**&#x200B;設定。

1. （視條件而定）如果您正在使用舊版請求體驗，請按一下頁面右上角的&#x200B;**新請求**。

   >[!TIP]
   >
   >* 您可以從請求區域的任何區段存取新請求選項。
   >* 當您無權建立問題時，新請求選項會變暗。

   **新要求**&#x200B;方塊開啟。

1. （視條件而定）如果您切換至新體驗，請執行下列任一項作業：

   * Select其中一個Workfront請求佇列路徑或表單
   * 按一下頁面頂端的對話方塊
   * <span class="preview">在預覽環境中，按一下交談方塊中的&#x200B;**要求**。</span>

     當您按一下對話方塊時，會顯示一個下拉式清單，首先顯示最近使用的佇列和表單。 從清單中選取Select ，或開始輸入並在佇列或表單出現時加以選取。

     >[!TIP]
     >
     >此清單包含Workfront請求佇列和Workfront Planning請求表單。

1. （視條件而定）如果您切換至新體驗，請選取主題群組和佇列主題，並繼續更新表單。

   在舊版體驗中，按一下&#x200B;**要求型別**&#x200B;欄位，然後執行下列任一項作業：

   * 從&#x200B;**最近使用的路徑**&#x200B;區段中，選取您最近用來開啟要求佇列的路徑。 路徑包括請求佇列、主題群組，以及您最近提交的佇列主題。 依預設會顯示最後三個路徑。

     >[!NOTE]
     >
     >Workfront只會在您實際提交請求時才儲存路徑。 它不會為草擬的請求建立路徑。

     ![輸入新請求時最近的路徑和請求佇列清單](assets/list-of-recent-paths-and-request-queues-when-entering-new-request-nwe-350x295.png)

   * 從&#x200B;**要求佇列**&#x200B;區段中，選取要求佇列。
   * 輸入屬於先前存取路徑的關鍵字，以搜尋請求佇列。

     例如，如果您有一個名為「服務檯」的請求佇列，其主題群組名為「位置」，佇列主題名為「遠端」，則您可以輸入「遠端」，並在其路徑顯示的任何元素中輸入「遠端」的所有請求佇列。

     >[!TIP]
     >
     >當您輸入包含特殊字元的名稱時，即使您省略輸入字元，也會顯示請求佇列、佇列主題或主題群組。

     ![要求佇列搜尋結果，結果醒目提示](assets/request-queue-search-findings-with-highlighted-results-350x210.png)

     可用請求佇列和最近路徑清單會動態更新，以僅包含結果中反白顯示之關鍵字的路徑。

     搜尋結果會顯示在下列區域下：

     <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
       <tr> 
        <td role="rowheader">請求佇列</td> 
        <td>名稱中包含關鍵字的請求佇列</td> 
       </tr> 
       <tr> 
        <td role="rowheader">請求路徑</td> 
        <td> <p>在任何元素名稱中包含關鍵字的路徑（包括請求佇列、主題群組、佇列主題）</p> </td> 
       </tr> 
      </tbody> 
     </table>

   >[!TIP]
   >
   >* 根據預設，前200個請求佇列會依字母順序顯示。
   >* 請求佇列的名稱是已發佈為說明請求佇列的專案名稱。
   >* 設定為所選請求佇列的專案說明會顯示在請求佇列名稱的右側。
   >   
   >有關如何將專案發佈為說明請求佇列的詳細資訊，請參閱文章[建立請求佇列](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)。

1. （視條件而定）如果您從新請求體驗提交請求，而您的組織允許由AI支援的&#x200B;**表單填寫**，您可以上傳檔案、電子郵件或指向其他物件（專案、任務或問題）的連結作為提示。 AI使用這些專案填寫表單，您可以在提交請求之前接受或拒絕AI建議。


   如需指示，請參閱[使用AI支援的表單填入功能，使用提示或檔案填入請求](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md)。

1. 在&#x200B;**新要求**&#x200B;表單中，執行下列其中一項作業：

   * （視條件而定） Select是顯示在「請求型別」欄位下之通知訊息的可用草稿。

     只有在您之前儲存草稿而未提交時，才會顯示這個區域。

     預設會顯示三個不同佇列主題的最近三個草稿。

     ![新要求區域移除後的新草稿](assets/new-drafts-after-new-request-area-was-removed-350x162.png)

   * 開始在選取的佇列中輸入新請求。

     當您開始輸入新請求的資訊，並在「主旨」欄位中指定請求名稱后，新草稿會自動儲存到&#x200B;**草稿**&#x200B;區段中。

1. （選擇性）如果您的「請求佇列」包含「主題群組」 ，請在第一個下拉式欄位中選取「主題群組」的名稱。 否則，請選取佇列主題。

   >[!TIP]
   >
   >當您將滑鼠游標停留在「主題群組」或「佇列主題」上時，「說明」欄位就會顯示在右側。 這包含有關主題群組或佇列主題的其他資訊。
   >
   >
   >提交請求時![顯示佇列主題的描述](assets/show-description-on-queue-topic-when-submitting-request-nwe-350x81.png)
   >

   您的請求佇列中最多可包含10層主題群組。\
   如需有關如何建立主題群組的詳細資訊，請參閱文章[建立主題群組](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md)。 如需有關建立佇列主題的詳細資訊，請參閱文章[建立佇列主題](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md)。

   >[!TIP]
   >
   >如果您選取了草稿或之前的路徑，則會選取主題群組和佇列主題。 如有需要，您可以選取其他選項。

1. 根據Workfront管理員在專案的&#x200B;**佇列詳細資料**&#x200B;子標籤的&#x200B;**新問題欄位**&#x200B;區段中啟用的欄位，當您提交新請求時，可能會發現以下任何欄位：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>主旨</strong> </td> 
      <td>指定要求的名稱。 此為必填欄位。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>說明</strong> </td> 
      <td>指定要求的說明。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>URL</strong> </td> 
      <td> <p>指定可能與您的請求相關的URL。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>優先順序</strong> </td> 
      <td> <p>指定要求的優先順序。 優先順序應定義您認為解決此請求的速度。 預設選項為： </p> 
       <ul> 
        <li>無</li> 
        <li>低 </li> 
        <li>正常</li> 
        <li>高</li> 
        <li>緊急</li> 
       </ul> <p>您的系統管理員可以修改優先順序的名稱。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>嚴重性</strong> </td> 
      <td> <p>指定要求的嚴重程度。 嚴重程度應該定義如果不能及時解決此請求對您工作的影響。 預設選項為：</p> 
       <ul> 
        <li>輕微</li> 
        <li>導致混淆</li> 
        <li>有因應措施的錯誤</li> 
        <li>無因應措施的錯誤</li> 
        <li>致命錯誤</li> 
       </ul> <p>您的系統管理員可以修改嚴重程度的名稱。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>主要連絡人</strong> </td> 
      <td>您會預設為請求的主要聯絡人，因為您是處理任何與請求相關問題的直接人員。 不過，您可以將其變更為任何其他Workfront使用者。</td> 
     </tr> 
     <tr data-mc-conditions="QuicksilverOrClassic.Quicksilver"> 
      <td role="rowheader"><strong>指派</strong> </td> 
      <td> <p><span>指定應指派請求的使用中使用者、工作角色或團隊的名稱。</span> </p> <p>您只能指定一個群組。</p>

   <p> 視請求佇列的設定方式而定，您或許只能將一或兩種型別的資源指派給請求，而非全部三種（例如，您可能只能將請求指派給使用者）。</p>

   <p>如果路由規則也關聯到請求佇列，而且它會自動將請求路由到不同型別的資源（例如，小組），則您的請求會同時指派給提交請求時手動指定的實體（使用者）以及路由規則中指定的資源（小組）。 </p>

   <p> 如需詳細資訊，請參閱下列文章：</p> 
      <ul> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">建立請求佇列</a> </p> </li> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md" class="MCXref xref">建立路由規則</a> <br> </p> </li> 
      </ul> </p>

   <p><span>我們建議您使用要求佇列的路由規則，以便自動路由至適當的資源。</span> </p> </td> 
     </tr>

   <tr> 
      <td role="rowheader"><strong>規劃時數</strong> </td> 
      <td> <p>預估完成此請求所需的時間。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>計劃開始日期</strong> </td> 
      <td> <p>指定開始處理此請求的日期。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>計畫完成日期</strong> </td> 
      <td>指定您想要解決此請求的日期。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>狀態</strong> </td> 
      <td>新請求的預設狀態為「新增」。 您的系統管理員可能已變更此狀態的名稱。 您也可以從此下拉式功能表將狀態變更為其他專案。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>文件</strong> </td> 
      <td> <p>將檔案新增至您的請求。 </p> <p> 視請求佇列的設定方式而定，檔案區段可能會顯示在自訂欄位之前或之後。 </p> <p>您上傳至Workfront的檔案會在草擬的請求中儲存24小時。 之後，當您返回編輯並提交草稿時，必須重新附加它們。 從外部磁碟機連結的檔案會永久儲存在草稿上。 </p> 
      <p>根據您的Workfront管理員為您的環境選取的檔案儲存型別，附加至請求的檔案會新增至以下專案：</p>
      <ul><li>對於使用Workfront儲存空間的請求，檔案會新增到新建立請求的檔案區段。</li>
      <li>對於使用Adobe雲端儲存空間的請求，檔案會新增至新建立的資料夾（名稱與請求相同），並在提交過程中自動新增至請求。 </li></ul>
      <p>您的Workfront執行個體可能沒有這兩種型別的檔案儲存。</p>
      <p>問題和請求儲存型別繼承自專案。 </p>
      <p>如需詳細資訊，請參閱<a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">專案和相關物件的檔案管理概觀</a>。</p> 
      </td> 
     </tr> 
    </tbody> 
   </table>

1. （選用）如果您的Workfront管理員將自訂表單與請求佇列或佇列主題相關聯，請指定自訂表單內的欄位。

   每個Workfront例項的自訂表單都不同。

1. （選擇性和條件性）在輸入請求期間，如果想要刪除自動建立的草稿，請按一下&#x200B;[!UICONTROL **捨棄草稿**]。 這將刪除無法復原的草稿。 系統會顯示確認訊息，確認您正在刪除草稿。

1. （選擇性）如果要還原動作並保留草稿，請按一下確認訊息上的&#x200B;[!UICONTROL **還原**]。

1. 執行下列其中一項：

   * 如果您已準備好提交要求，請按一下&#x200B;**提交**。 請求會儲存在「已提交」區段。 根據「請求佇列」的「路由規則」，此請求可能會路由至指定為「請求佇列」的不同專案。 如需路由規則的詳細資訊，請參閱[建立路由規則](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)。

     或

     如果您尚未準備好提交，請按一下&#x200B;**關閉**，稍後可能會回來完成它。 您的請求會儲存在「草稿」區段，當您下次提交此請求佇列的請求時，即可使用此請求。

     ![新要求上的提交、關閉、捨棄草稿按鈕](assets/nwe-submit-close-discard-draft-buttons-on-new-request-350x340.png)

   當您提交請求時，草稿會自動刪除且無法還原。

   使用舊版體驗時，已提交的請求會列在請求區域的&#x200B;**已提交**&#x200B;區段中。 如果您使用新體驗，Workfront提交的請求會顯示在請求清單中。

   >[!NOTE]
   >
   >有關新請求體驗中的請求清單，請考慮以下事項：
   >
   >* 您可以依物件型別篩選清單。
   >
   >* 在與提交請求相同的清單中找到草稿。

   如需有關處理傳入請求的資訊，請參閱文章[管理工作和團隊請求](../../../people-teams-and-groups/work-with-team-requests/manage-work-and-team-requests.md)。

   如需尋找已提交或草擬之請求的詳細資訊，請參閱[檢視已提交的請求](../../../manage-work/requests/create-requests/locate-submitted-requests.md)。

## 從Workfront外部建立請求

提交新請求時，您可以分享請求佇列的直接連結，並將其嵌入其他應用程式。 從網站或其他應用程式存取此連結的使用者也必須以有效的Workfront帳戶登入，才能存取此佇列並向其提交請求。

如需詳細資訊，請參閱[分享要求佇列的連結](../../../manage-work/requests/create-requests/share-link-to-request-queue.md)。

## 透過傳送電子郵件至Workfront來建立請求

如果您的請求佇列已啟用透過電子郵件接收請求，您可以透過電子郵件直接將您的請求傳送到與請求佇列相關聯的電子郵件地址。

電子郵件的內文會新增為請求說明。

>[!NOTE]
>
>請求進入Workfront時，HTML格式會遭到移除，但簽名和現有的回覆對話串內容不會遭到移除，並會出現在請求說明中。

如需有關如何啟用要求佇列以透過電子郵件接收要求的資訊，請參閱[讓使用者透過電子郵件將問題傳送到要求佇列專案](../../../manage-work/requests/create-requests/enable-email-issues-into-projects.md)。

## 使用Workfront行動應用程式建立請求

您可以使用智慧型手機上的行動應用程式來提交請求。 您可以建立新請求，並將其提交至您有權在網頁應用程式中檢視的「請求佇列」。

如需透過行動應用程式提交請求的相關資訊，請參閱文章中的請求一節：

* 適用於Android的[Adobe Workfront](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-android.md#requests)
* [適用於iOS的Adobe Workfront](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-ios.md#requests)

## 從其他應用程式建立請求

您可以使用已與Workfront整合的任何應用程式來提交請求：

* 您可以建立Workfront與其他應用程式之間的自訂整合，好讓您從其他應用程式提交請求至Workfront。\
  如需自訂Workfront整合的詳細資訊，請參閱文章[Adobe Workfront整合](../../../administration-and-setup/configure-integrations/workfront-integrations-1.md)。

## 使用Workfront Planning請求表單建立請求

您可以使用Planning請求表單新增Workfront Planning請求。 如果請求表單已核准或不需要核准，新增Workfront Planning請求可能會建立Planning記錄。

貴組織必須購買Workfront Planning套件才能提交Planning請求。

如需詳細資訊，請參閱下列文章：

* [在Adobe Workfront Planning中建立和管理要求表單](/help/quicksilver/planning/requests/create-request-form.md)。
* [提交Adobe Workfront Planning要求以建立記錄](/help/quicksilver/planning/requests/submit-requests.md)。

## 找出已提交的請求

如需尋找已提交或草擬之請求的詳細資訊，請參閱[檢視已提交的請求](../../../manage-work/requests/create-requests/locate-submitted-requests.md)。
