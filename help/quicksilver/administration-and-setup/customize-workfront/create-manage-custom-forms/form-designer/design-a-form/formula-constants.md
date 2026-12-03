---
title: 建立及使用公式常數
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: 公式常數是全域定義的、可重複使用的運算式，您可以在計算欄位中參照。
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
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
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 3%
---
# 建立及使用公式常數

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

公式常數是全域定義的、可重複使用的運算式，您可以在Adobe Workfront的計算欄位中參照。

如同計算欄位，公式常數有三個元件：

* **名稱：**&#x200B;建立常數後無法變更的唯一識別碼。
* **運算式：**&#x200B;有效的公式運算式。
* **描述：** （選擇性）公式常數的用途。

與運算式定義在特定自訂表單中的計算欄位不同，公式常數是全域定義的。 您可以跨多個自訂表單重複使用相同的運算式，而不會重複計算邏輯。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront 封裝</td> 
   <td><p>任何</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront授權</td> 
   <td><p>標準</p>
       <p>規劃</p></td>
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td> <p>管理自訂表單的存取權</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 建立公式常數

{{step-1-to-setup}}

1. 在左側面板中，按一下&#x200B;**自訂Forms**，然後按&#x200B;**公式常數**。

   「公式常數」頁面會顯示現有公式常數的清單。

1. 按一下&#x200B;**新增公式常數**。
1. 輸入公式常數的唯一名稱。

   儲存公式常數後，就無法變更名稱。
1. 輸入有效的運算式。
1. （選擇性）輸入說明。
1. 按一下「**儲存**」。

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**範例：**&#x200B;下列公式常數會計算專案計劃開始日期與自訂發行日期之間的天數。
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">名稱</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">運算式</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">說明</td><td>計算計劃開始日期與發行日期之間的天數。</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>此運算式結合原生欄位(`plannedStartDate`)和自訂欄位(`releaseDate`)。

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## 在計算欄位中使用公式常數

1. 開啟自訂表單。
1. Select計算欄位。
1. 按一下&#x200B;**最大化**&#x200B;以開啟計算編輯器。
1. 在編輯器右側找到&#x200B;**公式常數**&#x200B;區段。
1. 按一下公式常數，將其插入運算式中，或直接在運算式編輯器中輸入其參照。

公式常數參考使用`{CONST:constantName}`語法，與使用`{DE:fieldName}`語法的自訂欄位參考類似。

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**範例：**&#x200B;若要參考DaysUntilRelease公式常數，請輸入`{CONST:DaysUntilRelease}`。
>
>您也可以將公式常數與其他函式、欄位和運運算元結合。 例如，下列運算式會檢查發行前的天數是否超過30：
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

如需有關計算欄位的詳細資訊，請參閱[將計算欄位新增至表單](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md)。

## 在公式常數中使用原生和自訂欄位

計算欄位與其自訂表單的物件型別相關聯，因此其運算式只能參考這些物件型別支援的欄位。 例如，您可以在使用者自訂表單的計算欄位中使用原生欄位`{firstName}`，但不能在專案自訂表單中使用。

公式常數未與特定物件型別相關聯。 定義一個欄位時，您可以參照系統中的任何原生或自訂欄位。

當您在運算式中使用公式常數時，物件型別限制仍然適用。 例如，名為FullName的公式常數具有下列運算式：

`CONCAT({firstName}, " ", {lastName})`

您可以在使用者自訂表單的計算欄位中使用此常數。 您無法將其用於「專案」自訂表單，因為「專案」物件型別不支援參考欄位。

全域定義公式常數不會覆寫物件型別限制。

## 巢狀內嵌公式常數

公式常數可參考其他公式常數。 這可讓您將複雜的計算分成較小且可重複使用的運算式。

>[!INFO]
>
>**範例：** ReleaseDurationInWeeks公式常數參考DaysUntilRelease公式常數來計算持續時間（以周為單位）。
>
>名稱： `ReleaseDurationInWeeks`
>
>運算式： `{CONST:DaysUntilRelease} / 7`

## 編輯公式常數

建立公式常數之後，便無法變更其名稱。 您可以更新其運算式。

當您編輯公式常數時，「編輯」對話方塊會列出在其計算欄位運算式中參照該常數的自訂表單。

當您儲存變更時，**套用至現有計算**&#x200B;核取方塊會控制是否使用更新的運算式重新計算現有的計算欄位值：

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">已選取</td> 
   <td>儲存之後，會針對附加了受影響自訂表單的所有現有物件重新計算計算。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">未選取</td> 
   <td>儲存時，現有的計算欄位值不會變更。 後續計算會使用更新的運算式。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## 公式常數限制

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">名稱唯一性</td> 
   <td>每個公式常數都必須有唯一的名稱。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">名稱修改</td> 
   <td>建立常數之後，就無法變更名稱。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">每個計算運算式的常數</td> 
   <td>最多100個。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">巢狀常數深度</td> 
   <td>最多10個層級。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">物件型別相容性</td> 
   <td>使用常數的物件型別必須支援所有參考欄位。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
