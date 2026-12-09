---
product-area: templates
navigation-topic: templates-navigation-topic
title: 複製和移動範本任務
description: 您可以將範本任務複製或移動到相同範本或另一個範本。
author: Alina
feature: Work Management
exl-id: a2e09e63-5c88-460c-9996-3a39fbb82150
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/aOCabFAMwrIrdKvjbjYgGcVTV5tBPbCL-rIdjs3FB64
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '2554'
ht-degree: 3%
---
# 複製和移動範本任務

<!--Audited: 05/2026-->

您可以將範本任務從範本複製到另一個範本，也可以將其移動到同一範本中的另一個範本或另一個位置。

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
   <p>規劃</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>編輯範本的存取權</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">物件許可權</td> 
   <td> <p>管理範本的許可權。</p> <p>您無法共用範本任務。</p> </td> 
  </tr> 
 </tbody> 
</table>

如需有關此表格的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to templates</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a template.</p> <p>You cannot share a template task.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## 複製或移動範本任務的注意事項

複製範本任務時，請考量下列事項：

* 下列資訊不會轉移到複製的任務：

  * 里程碑

* 在復製程式進行期間，您可以選取將某些與範本任務相關聯的專案複製到複製的任務。 但是，依預設，下列物件不會轉移到複製的任務：

  * 使用者註解

* 當您複製範本任務時，自訂表單會與範本任務一起複製。 只有在您選擇複製自訂資料時，自訂欄位中的資訊才會傳輸到新範本任務。

* 依預設，下列專案會轉移至複製的範本任務：

  * 子任務

移動範本任務時，請考量下列事項：

* 依預設，下列資訊會傳輸到已移動的工作：

  * 自訂表單和自訂欄位資訊
  * 子任務
  * 使用者註解

* 下列資訊不會轉移到已移動的任務：

  * 里程碑。

* 您可以在使用相同儲存模型的範本之間複製或移動範本任務。 您也可以將範本任務從舊版Workfront儲存範本複製或移動到Adobe雲端儲存範本。 您無法將範本任務從Adobe雲端儲存空間範本複製或移動至舊版Workfront儲存空間範本。 您的Workfront執行個體可能沒有這兩種型別的檔案儲存。

  如需詳細資訊，請參閱[Adobe雲端儲存空間的不同之處](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[物件可攜性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

* 將範本任務從舊版Workfront儲存範本複製到Adobe雲端儲存範本時：

  * 副本中包含子任務。
  * 不會複製檔案、檔案資料夾、校樣和工作核准。
  * 不會複製註釋上的檔案附件。

* 將範本任務從舊版Workfront儲存範本移至Adobe雲端儲存範本時：

  * 子任務會與範本任務一起移動。
  * 檔案、檔案資料夾、校樣和核准工作流程都會保留在原始範本上。
  * 已移除工作核准和解析物件連結。
  * 註釋上的檔案附件會被移除。

* 將範本任務從舊版Workfront儲存體範本複製或移動到Adobe雲端儲存體範本時，如果範本任務及其子任務的名稱不遵循Workfront雲端儲存體命名規則，Adobe會自動重新命名範本任務。 如需詳細資訊，請參閱[Adobe雲端儲存空間](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)的不同之處[物件命名規則](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)。

## 複製範本任務

您可以複製單一範本任務，也可以大量複製多個範本任務。

1. 移至包含要複製的範本任務或範本任務的範本。
1. 按一下左側面板中的&#x200B;**範本任務**。
1. 執行下列其中一項：
   * 按一下範本任務的名稱以開啟它。
   * Select清單中的一或多個範本任務。
1. （視條件而定）按一下範本工作清單頂端或範本工作名稱右側的&#x200B;**更多**&#x200B;功能表![更多圖示](assets/more-icon.png) （如果您已開啟工作），然後按一下&#x200B;**複製到**&#x200B;或&#x200B;**複製** （視您存取「複製」選項的位置而定）。
「複製範本任務」方塊開啟。
   ![複製範本任務方塊](assets/copy-template-task-box-unshimmed.png)
1. （選擇性）重新命名&#x200B;**範本任務名稱**&#x200B;欄位中的範本任務。

   >[!TIP]
   >
   >選擇複製清單中的多個範本任務時，此欄位會變暗且無法編輯。 您可以將滑鼠移至「範本任務名稱」欄位上，所有選取的範本任務清單隨即顯示。

1. 開始輸入您想要在&#x200B;**Select目的地範本**&#x200B;欄位中複製範本任務的&#x200B;**目的地範本**&#x200B;的名稱，然後在其顯示在清單中時選取它。

   >[!TIP]
   >
   >您也可以開始輸入「參照編號」或輸入範本的ID。 這可能會協助您區分具有相同名稱的範本。

   依預設會顯示目前的範本名稱。 如果要複製相同範本中的範本任務，請將此欄位保留不變。

   >[!TIP]
   >
   >您可以將範本任務複製到具有相同儲存模型的範本，或從舊版Workfront儲存範本複製到Adobe雲端儲存範本。 您無法將範本任務從Adobe雲端儲存空間範本複製到舊版Workfront儲存空間範本。 您的Workfront執行個體可能沒有這兩種型別的檔案儲存。
   >
   >如需詳細資訊，請參閱[Adobe雲端儲存空間的不同之處](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[物件可攜性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。


1. （視條件而定）如果您沒有所選範本的存取權，請按一下&#x200B;**要求存取權**&#x200B;來要求目的地範本的存取權。
1. （視條件而定）如果您有權將範本任務新增至目的地範本上的其中一個範本任務，請繼續將範本任務複製到所選目的地範本，而不要求存取權。

1. 按一下左側面板中的&#x200B;**選項**，然後取消選取您不想要與範本任務一起複製的範本任務屬性。 依預設會選取所有選項。

   >[!TIP]
   >
   >取消選取&#x200B;**Select all**&#x200B;會取消選取所有選項。

   取消選取下列選項，不會將它們轉移到複製的範本任務中。 下表說明取消選取選項時會發生什麼情況：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">全選</td> 
      <td>取消選取此選項，可在將範本工作複製到其新位置時，從範本工作移除所有資訊。 </td> 
     </tr>
     <tr> 
      <td role="rowheader">約束</td> 
      <td> <p>根據範本排程模式設定，範本任務限制設為「儘可能早」或「儘可能晚」。</p> <p> 選取後，範本任務的目前限制會轉移到複製的範本任務。 </p> 
      <p><b>附註</b>

   將具有日期特定限制的範本任務複製到另一個範本時，如果範本任務的限制日期在新範本日期之外，則範本任務的「限制」會變更為「儘可能早」或「儘可能晚」，或者會調整範本的「計劃開始」或「計畫完成」日期。

   以下是日期特定限制的範例：
   <ul>
      <li> 必須開始時間</li>
      <li> 必須完成時間</li>
      <li> 開始時間不早於</li>
      <li> 開始時間不晚於</li>
      </ul>
     </td> 
     </tr> 
     <tr> 
      <td role="rowheader">指派</td> 
      <td> <p>所有指派都將從範本任務中移除。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">核准流程</td> 
      <td><p>所有核准流程都會從範本任務中移除。</p>
      <p>將範本任務從舊版Workfront儲存範本複製到Adobe雲端儲存範本時，此選項會取消選取且無法使用。</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">所有前置任務</td> 
      <td> <p>這表示相依性不會延續到複製的範本任務。 </p> <p>選取後，會保留複製範本任務群組內的前置任務，而刪除其他前置任務。</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">自訂資料</td> 
      <td> <p>自訂欄位的值會被清除，且自訂表單會傳輸到複製的範本任務。 </p> <p>選取後，自訂欄位的表單和值都會轉移至複製的範本任務。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">財務資訊</td> 
      <td>已複製範本任務的財務資訊會被移除，而Workfront會將範本任務「成本型別」更新為「無成本」，並將範本任務「收入型別」更新為「不可開立帳單」。
      </td> 
     </tr> 
     <tr> 
      <td role="rowheader">文件</td> 
      <td> <p>附加到範本任務的檔案未轉移到複製的範本任務。 這包括版本、校樣和連結檔案。</p> <p><b>附註</b></p>

   <p>這不包括檔案核准。 複製範本任務時絕不能複製檔案核准。</p>
      <p>將範本任務從舊版Workfront儲存範本複製到Adobe雲端儲存範本時，此選項會取消選取且無法使用。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">提醒通知</td> 
      <td>範本任務提醒不會轉移到複製的範本任務。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">費用</td> 
      <td>範本任務上記錄的費用沒有轉移到複製的範本任務。 </td> 
     </tr>  
    </tbody> 
   </table>


1. （選擇性）按一下左側面板中的&#x200B;**Select Parent**，然後在目的地範本中選取要成為所複製範本任務之父系的範本任務。

   >[!TIP]
   >
   >選取複製清單中的多個範本任務時，所有選取的範本任務都會成為選取父系的子系，並新增到現有子系任務之後。

   執行下列任一項作業，為父級Select：

   * 在範本任務清單中，選取範本計畫中的父項之一。
   * 按一下搜尋圖示![搜尋圖示](assets/search-icon.png)並按名稱搜尋父範本任務。

   範本任務應出現在清單中。

1. 找到父系後，Select該選項按鈕。

   如果您未選取父範本任務，則會複製範本任務作為主要範本任務而非子任務，並將它們放置在目的地範本上的範本任務清單的末尾。

1. 按一下&#x200B;**複製範本任務**。

   複製的範本任務現在位於指定的範本上，並且是所選父範本任務的子任務，或範本上最後一個範本任務。


## 移動範本任務

您可以將範本任務移動到相同範本中的另一個範本任務或移動到另一個範本。 您可以大量移動一個範本任務或多個範本任務。

1. 移至包含您要移動之範本任務或範本任務的範本。
1. 按一下左側面板中的&#x200B;**範本任務**。
1. 執行下列其中一項：
   * 按一下範本任務的名稱以開啟它。
   * Select清單中的一或多個範本任務。
1. （視條件而定）按一下範本工作清單頂端或範本工作名稱右側的&#x200B;**更多**&#x200B;功能表![更多圖示](assets/more-icon.png) （如果您已開啟工作），然後依您存取「移動」選項的位置而定，按一下&#x200B;**移至**&#x200B;或&#x200B;**移動**。
「移動範本任務」方塊開啟。
   ![移動範本任務方塊](assets/move-template-task-box-unshimmed.png)

1. （選擇性）重新命名&#x200B;**範本任務名稱**&#x200B;欄位中的範本任務。

   >[!TIP]
   >
   >選擇移動清單中的多個範本任務時，此欄位會變暗且無法編輯。 您可以將滑鼠移至範本任務的「名稱」欄位上，所有選取的範本任務清單隨即顯示。

1. 在&#x200B;**Select目的地範本**&#x200B;欄位中，開始輸入您要移動範本任務的&#x200B;**目的地範本**&#x200B;的名稱，然後在範本顯示在清單中時選取它。

   >[!TIP]
   >
   >* 您也可以開始輸入「參照編號」或輸入範本的ID。 這可能會協助您區分具有相同名稱的範本。
   >
   >* 您可以將範本任務移動到具有相同儲存模型的範本，或從舊版Workfront儲存範本移動到Adobe雲端儲存範本。 您無法將範本任務從Adobe雲端儲存空間範本移至舊版Workfront儲存空間範本。 您的Workfront執行個體可能沒有這兩種型別的檔案儲存。
   >
   >如需詳細資訊，請參閱[Adobe雲端儲存空間的不同之處](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[物件可攜性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

1. （視條件而定）如果您沒有目的地範本的存取權，請按一下&#x200B;**要求存取權**&#x200B;來要求範本的存取權。
1. （視條件而定）如果您有權將範本任務新增至目的地範本上的其中一個範本任務，請繼續將範本任務移至所選目的地範本，而不要求存取權。

1. 按一下左側面板中的&#x200B;**選項**，然後取消選取您不想要與範本任務一起複製的範本任務屬性。 依預設會選取所有選項。

   >[!TIP]
   >
   >* 「選項」區段只有在您選取目的地範本後才能使用。
   >* 取消選取&#x200B;**Select all**&#x200B;會取消選取所有選項。

   取消選取下列選項，不會將資訊傳送至移動的範本任務。 下表說明取消選取選項時會發生什麼情況：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">全選</td> 
      <td>取消選取此選項，可在將範本任務移動到其新位置時，從範本任務中移除所有資訊。 </td> 
     </tr>
     <tr> 
      <td role="rowheader">約束</td> 
      <td> <p>根據範本排程模式設定，範本任務限制設為「儘可能早」或「儘可能晚」。</p> <p> 選取後，範本任務的目前限制會移轉至移動的範本任務。 </p>

   <p><b>附註</b>

   將具有日期特定限制的範本任務移動到另一個範本時，如果範本任務的限制日期在新範本日期之外，則範本任務的「限制」會變更為「儘可能早」或「儘可能晚」，或者會調整範本的「計劃開始」或「計畫完成」日期。

   以下是日期特定限制的範例：
   <ul>
      <li> 開始日期</li>
      <li> 必須完成時間</li>
      <li> 開始時間不早於</li>
      <li> 開始時間不晚於</li>
      </ul>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">指派</td> 
      <td> <p>所有指派都將從範本任務中移除。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">核准流程</td> 
      <td><p>所有核准流程都會從範本任務中移除。</p>
      <p>將範本任務從舊版Workfront儲存範本移至Adobe雲端儲存範本時，此選項會取消選取且無法使用。</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">所有前置任務</td> 
      <td> <p>這表示相依性不會延續到移動的範本任務。 </p> <p>選取時，會保留移動範本任務群組內的前置任務，而刪除其他前置任務。</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">自訂資料</td> 
      <td> <p>自訂欄位的值會被清除，並且自訂表單會隨移動的範本任務一起傳輸。 </p> <p>選取後，自訂欄位的表單和值都會隨移動的範本任務轉移。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">財務資訊</td> 
      <td>已移除已移動範本任務的財務資訊，且Workfront會將範本任務「成本型別」更新為「無成本」，並將範本任務「收入型別」更新為「不可記帳」。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">文件</td> 
      <td> <p>附加到範本任務的檔案不會與移動的範本任務一起轉移。 這包括版本、校樣和連結檔案。</p>

   <p><b>附註</b></p>

   <ul><li>
      <p>這不包括檔案核准。 移動範本任務時絕不能移動檔案核准。</p> </li>
      <li>如果您選擇不將檔案與範本任務一起移動，檔案會遭到刪除並放入資源回收筒30天。 管理員可以還原它們，它們將會在移動的範本任務上還原。

   如果範本任務在移動後刪除，則還原的檔案將放置在還原它們的管理員使用者頁面的「檔案」區域中。 </li> </ul>

   <p>將範本任務從舊版Workfront儲存範本移至Adobe雲端儲存範本時，此選項會取消選取且無法使用。 檔案會保留在原始範本上。</p>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">提醒通知</td> 
      <td>範本任務提醒不會轉移到已移動的範本任務。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">費用</td> 
      <td>範本任務上記錄的費用沒有與移動的範本任務一起轉移。 </td> 
     </tr>  
    </tbody> 
   </table>

1. （選擇性）按一下左側面板中的&#x200B;**Select Parent**，然後在目的地範本中選取要成為已移動範本任務之父系的範本任務。

   >[!TIP]
   >
   >選取移動清單中的多個範本任務時，所有選取的範本任務都會成為選取父系的子系，並在現有子系任務之後新增。

   執行下列任一項作業，為父級Select：

   * 在範本任務清單中，選取範本計畫中的父項之一。
   * 按一下搜尋圖示![搜尋圖示](assets/search-icon.png)並按名稱搜尋父範本任務。

   範本任務應出現在清單中。

1. 找到父系後，Select該選項按鈕。

   如果您未選取父範本任務，則範本任務會作為主要範本任務而非子任務移動，並放置在目的地範本上的範本任務清單的末尾。

1. 按一下&#x200B;**移動範本任務**。

   移動的範本任務現在位於指定的範本上，並且是所選父範本任務的子任務，或範本上最後的範本任務。
