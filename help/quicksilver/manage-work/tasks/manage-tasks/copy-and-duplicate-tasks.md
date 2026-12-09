---
product-area: projects
navigation-topic: manage-tasks
title: 複製和複製任務
description: 您可以將一個專案中的任務複製到另一個專案，也可以複製同一專案中的任務。
author: Alina
feature: Work Management
exl-id: daf89062-cf58-4c39-83ff-727d969a9630
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/4woD6-qOZKqPQvGDYALAku7uX3-wD90jxj58zAjc2N0
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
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
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1937'
ht-degree: 2%
---
# 複製和複製任務

您可以將一個專案中的任務複製到另一個專案，也可以複製同一專案中的任務。

您可以一次複製或複製一或多個任務或父系任務。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 封裝</td> 
   <td> <p>任何</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td> <p>標準</p> 
   <p>工作或更高層級</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>編輯任務與專案的存取權</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">物件許可權</td> 
   <td> <p>管理任務的許可權</p> <p>貢獻專案或更高的許可權</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Current license: Standard</p> 
   Or
   <p>Legacy license: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to Tasks and Projects</p> <p><b>NOTE</b>
   
   If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information on how a Workfront administrator can modify your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   <p>For information on requesting additional access, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## 複製任務的考量事項

複製任務時，請考量下列事項：

* 將任務從一個專案複製到另一個專案時，可能會重新計算任務日期。 重新計算將考慮新專案使用的排程和專案的「排程起始日期」資訊。
* 自訂表單會與任務一起複製。 只有在複製任務時您選擇複製自訂資料時，自訂欄位中的資訊才會傳輸到複製的任務。
* 在復製程式進行期間，您可以選取將某些與工作相關的專案複製到複製的工作。 但是，依預設，下列物件不會轉移到複製的任務：
  * 問題
  * 記錄時數
  * 使用者註解<!--not sure about this, enable only if requested by users and verified by Product: System activity comments transfer to the new task if they relate to information that you specifically select to be copied. For example, if you select to copy Expenses to the new task, system comments that identify adding expenses to the task will transfer to the copied task. -->
* 依預設，下列專案會移至複製的工作：

  * 里程碑會傳輸到複製的任務並從原始任務中移除。
  * 子任務會轉移至新任務。

* 您可以一次複製一個任務，也可以在編輯清單中的任務時一次複製多個任務。

* 當您的組織同時使用舊版Workfront儲存空間和Adobe雲端儲存空間時，您可以在使用相同儲存模式的專案之間複製任務。 您也可以將任務從舊版Workfront儲存空間專案複製到Adobe雲端儲存空間專案。 您無法將任務從Adobe雲端儲存空間專案複製到舊版Workfront儲存空間專案。

  如需詳細資訊，請參閱[Adobe雲端儲存空間的不同之處](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[物件可攜性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

* 將任務從舊版Workfront儲存體專案複製到Adobe雲端儲存體專案時：

  * 副本中包含子任務。
  * 不會複製檔案、檔案資料夾、校樣和工作核准。
  * 註解上的註解和檔案附件不會被複製。

  如果複製的任務及其子任務的名稱不遵循Workfront雲端儲存空間命名規則，Adobe會自動重新命名這些任務。

  如需詳細資訊，請參閱[Adobe雲端儲存空間](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)的不同之處[物件命名規則](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)。

## 複製清單中的任務 {#copy-tasks-in-a-list}

1. 移至包含您要複製之一或多個任務的專案。

   或

   前往任務報告。

1. （視條件而定）如果您開啟包含任務的專案，請按一下左側面板中的&#x200B;**任務**。
1. 按一下&#x200B;**計畫模式**&#x200B;圖示![清單模式或儲存模式圖示](assets/qs-list-mode-or-save-mode-icon-small.png)，並確認已啟用&#x200B;**自動儲存**&#x200B;選項。

   ![自動儲存圖示開啟並反白顯示](assets/autosave-icon-on-highlighted-350x202.png)

   >[!IMPORTANT]
   >
   >只有在自動儲存變更時，您才能複製清單中的任務。 如需有關編輯任務時儲存選項的資訊，請參閱[在清單中編輯任務](../../../manage-work/tasks/manage-tasks/edit-tasks-in-a-list.md)。

1. Select您要複製的一項或多項工作，並執行下列任一項工作：

   * 按一下工作清單頂端的&#x200B;**更多功能表**，然後按一下&#x200B;**複製到**。
   * 以滑鼠右鍵按一下選取的工作，然後按一下&#x200B;**複製到**。
   * 選取一個任務時，按一下清單中任務名稱旁的工作清單![&#128279;](assets/more-icon-task-list.png)上的&#x200B;**更多**&#x200B;功能表更多圖示，然後按一下&#x200B;**複製到**。

   ![在清單中複製任務](assets/copy-task-in-list-nwe-350x131.png)

1. 繼續複製工作，如從步驟4開始的[複製工作層級](#copy-a-task-at-the-task-level)的工作一節中所述。

   <!--
      (NOTE: is this still accurate?!)
   -->

## 在任務層級複製任務 {#copy-a-task-at-the-task-level}

除了複製工作清單中的工作之外，您也可以在開啟工作後複製工作。

1. 透過搜尋來尋找Workfront系統中的任務。
1. 按一下工作名稱以開啟。
1. 按一下工作名稱旁的&#x200B;**更多**&#x200B;下拉式功能表![更多功能表](assets/qs-more-menu.png)，然後按一下&#x200B;**複製到**。

   ![工作層級的](assets/taskcopy-to-at-the-task-level-nwe-350x200.png)工作復本至選項

   「複製工作」方塊隨即顯示。

1. （選用）更新&#x200B;**工作名稱**。

   >[!TIP]
   >
   >選擇複製清單中的多個任務時，此欄位會變暗且無法編輯。 您可以將滑鼠游標停留在「任務名稱」欄位上，所有選取的任務清單隨即顯示。
   >
   >![在多個任務方塊中複製任務](assets/copy-task-multiple-tasks-box-with-list-of-task-names-nwe-350x130.png)

1. 在&#x200B;**Select目的地專案**&#x200B;欄位中，輸入您要複製任務的&#x200B;**目的地專案**&#x200B;的名稱。

   >[!TIP]
   >
   >* 專案名稱區分大小寫。
   >* 您也可以開始輸入「參考編號」或輸入專案的ID。 這可能會協助您區分具有相同名稱的專案。
   >* 清單中只會顯示100個專案。

   依預設會顯示目前的專案名稱。 如果您想要複製相同專案中的任務，請保持此欄位不變。

1. （視條件而定）如果您沒有選取專案的存取權，請按一下&#x200B;**要求存取權**&#x200B;以要求存取專案。
1. （視條件而定）如果您有權將任務新增至目標專案上的任務之一，請繼續將任務複製到所選的目標專案，而不要求存取權。

   ![從專案複製任務要求存取權](assets/copy-task-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >如果Workfront管理員防止將任務新增到這些專案時，選取的專案處於未決核准、已完成或廢棄狀態，則會顯示類似訊息。 如需詳細資訊，請參閱[設定全系統的專案偏好設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)。

1. 按一下左側面板中的&#x200B;**選項**，然後取消選取您不想要與工作一起複製的工作屬性。 依預設會選取所有選項。

   >[!TIP]
   >
   >選取，然後取消選取&#x200B;**Select全部**，取消選取所有選項。

   取消選取下列選項，不將它們轉移到複製的工作。 下表說明取消選取選項時會發生什麼情況：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">約束</td> 
      <td> <p>任務限制會根據專案排程模式設定為儘可能早或儘可能遲。</p> <p> 選取後，任務的目前限制會移轉至複製的任務。 </p> <p>備註：將具有日期特定限制的任務移轉或複製到其他專案時，如果任務的限制日期在新專案日期之外，則「任務限制」會變更為「儘可能早」或「儘可能晚」，或調整專案的「計劃開始日期」或「計畫完成日期」。 某些日期特定限制的範例為必須開始於、必須完成於、開始不得早於、開始不得晚於等。如需有關任務限制以及任務限制或專案日期如何受到影響的資訊，請參閱<a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">任務限制總覽</a>並尋找特定限制。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">指派</td> 
      <td> <p>所有指派都將從任務中移除。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">核准流程</td> 
      <td><p>所有核准流程都會從任務中移除。</p>
      <p>將任務從舊版Workfront儲存體專案複製到Adobe雲端儲存體專案時，此選項會取消選取且無法使用。</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">進度</td> 
      <td>任務狀態為「新增」。 否則，複製的任務會保留現有任務的狀態。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">財務資訊</td> 
      <td>工作的財務資訊即被移除。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">所有前置任務</td> 
      <td> <p>這表示相依性不會延續到複製的任務。 </p> <p>選取時，會保留複製任務群組內的前置任務，而刪除其他前置任務。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">文件</td> 
      <td> <p>附加到任務的檔案不會轉移到複製的任務。 這包括版本、校樣和連結檔案。</p> <p>這不包括檔案核准。 在複製任務時永遠不能複製檔案核准。</p>
      <p>將任務從舊版Workfront儲存體專案複製到Adobe雲端儲存體專案時，此選項會取消選取且無法使用。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">提醒通知</td> 
      <td>任務提醒不會轉移到複製的任務。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">費用</td> 
      <td>登入任務的費用不會轉移到複製的任務。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">權限</td> 
      <td>Workfront會移除顯示在任務之「共用」清單中的所有實體名稱。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">自訂資料</td> 
      <td> <p>自訂欄位的值會被清除，且自訂表單會傳輸到複製的任務。 </p> <p>選取後，自訂欄位的表單和值都會轉移至複製的任務。 </p> </td> 
     </tr> 
    </tbody> 
   </table>

1. （選擇性）按一下左側面板中的&#x200B;**Select Parent**，然後在目的地專案中選取您要成為所複製任務之父系的任務。

   >[!TIP]
   >
   >選取複製清單中的多個任務時，所有選取的任務都會成為選取父級的子項。

   執行下列任一項作業，為父級Select：

   * 在任務清單中，選取專案計畫中的父項之一。
   * 按一下搜尋圖示![搜尋圖示](assets/search-icon.png)並按名稱搜尋父系任務。

   任務會顯示在清單中。

   使用搜尋功能![&#128279;](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)移動任務時，Select父系任務

1. 找到父系後，Select該選項按鈕。

   如果您未選取父系任務，任務會作為主要任務而非子任務複製，並放置在目標專案上任務清單的末尾。

1. 按一下&#x200B;**複製任務**

   或

   當您在清單中選取多個任務時，請按一下&#x200B;**複製任務**。
   複製的任務現在位於指定的專案上，且為所選父系任務的子任務，或專案上的最後一個任務。

## 複製任務

如果您在相同專案上需要相同的任務，可以快速複製任務清單中的任務。

* [複製任務的考量事項](#considerations-for-duplicating-tasks)
* [複製任務](#duplicate-tasks)

### 複製任務的注意事項 {#considerations-for-duplicating-tasks}

* 只有當清單按任務編號排序時，您才能複製任務清單中的任務。
* 新任務將與原始任務同名。
* 您無法選取哪些資訊會複製到新任務。 根據預設，幾乎所有來自原始任務的資訊都會轉移到複製任務，包括父項關係。
* 下列專案未轉移到新任務：

  * 記錄時數
  * 附註
  * 問題
  * 只有同一組複製任務中的前置任務會與其後續任務一起複製。

    **範例**

    例如，如果您同時複製任務2及其前置任務任務1，則會有任務2的副本和任務1的副本。 任務1的副本將是任務2的副本的前置任務。 但如果您只複製任務2而沒有複製其前置任務，則其副本將沒有前置任務。

* 當您複製父任務時，即使未選取子任務，也會複製所有子任務。
* 您可以同時複製一或多個工作。

  不過，您無法同時複製多個非循序的工作。

* 里程碑會移至新任務並從原始任務中移除。

### 複製任務

1. 移至包含您要複製之一或多個任務的專案。
1. 按一下左側面板中的&#x200B;**工作**。
1. 執行下列其中一項：

   * （視條件而定）按一下&#x200B;**計畫模式**&#x200B;圖示![清單模式或儲存模式小型圖示](assets/qs-list-mode-or-save-mode-icon-small.png)並確認已啟用&#x200B;**自動儲存**&#x200B;選項，選取您要複製的工作，然後按一下&#x200B;**更多功能表** ![更多功能表](assets/qs-more-menu-29x11.png) > **複製**。

     ![清單功能表專案中的重複工作](assets/duplicate-tasks-in-list-nwe-350x196.png)

   * （視條件而定）按一下&#x200B;**計畫模式**&#x200B;圖示![清單模式或儲存模式小型圖示](assets/qs-list-mode-or-save-mode-icon-small.png) > **手動儲存** > **標準**&#x200B;或&#x200B;**時間表計畫**，然後執行下列動作：

     1. Select您要複製的一個或多個任務，然後按一下&#x200B;**複製**。
     1. （選擇性）按一下&#x200B;**還原**&#x200B;以迴轉您的變更，並且不複製工作。
     1. （選擇性和條件性）如果您先前已按一下&#x200B;**復原**，請按一下&#x200B;**重做**&#x200B;以保留變更並複製工作。

     1. 按一下[儲存]儲存變更。**&#x200B;**

        任務會重複，並新增到與原始任務相同的專案。
