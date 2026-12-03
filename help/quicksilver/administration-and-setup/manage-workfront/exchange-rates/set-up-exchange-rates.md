---
user-type: administrator
product-area: system-administration;setup
navigation-topic: exchange-rates
title: 設定匯率
description: 匯率會影響Workfront中的所有財務元素。 基礎貨幣是整個系統內所有專案的預設貨幣。
feature: System Setup and Administration
role: Admin
author: Lisa
exl-id: 149c08de-fd3a-465a-afd1-0b53012d30d8
TQID: 'https://experienceleague.adobe.com/7D54XR0cFqGEbzYzRh9dWHVEKj0xZLR-GYLIe5-0NMo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6160084b5c3bafd50c86fe70b40bc02b184b0553
workflow-type: tm+mt
source-wordcount: '1085'
ht-degree: 3%
---
# 設定匯率

{{preview-fast-release-general}}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">*** DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->


身為Adobe Workfront管理員，您可以在Workfront中設定貨幣匯率。 這包含下列專案：

* 設定Workfront系統的預設貨幣
* 更新Workfront中的匯率以符合目前的匯率
* 設定多種貨幣的匯率（如此可讓使用者為個別專案選擇預設貨幣）

匯率會影響Workfront中的所有財務元素。 基本貨幣是整個系統內所有專案和報表的預設貨幣，除非針對特定專案或工作角色覆寫基本貨幣。 清單中目前的基本貨幣或預設貨幣會以圖示![預設貨幣圖示](assets/default-icon.png)表示。 您也可以選取在報表或清單中檢視時，以系統中可用的貨幣顯示財務資訊，這些貨幣與基礎貨幣或專案中的貨幣不同。 如需詳細資訊，請參閱[建立具有唯一匯率的財務資料報表](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-financial-data-reports-unique-exchange-rates.md)。

如需為專案和工作角色覆寫Workfront中基本貨幣的相關資訊，請參閱下列文章：

* [變更專案貨幣](../../../manage-work/projects/project-finances/change-project-currency.md)
* [建立和管理職務角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)

您設定匯率的方式會影響使用者是否可以修改指定專案的匯率。

>[!IMPORTANT]
>
>Workfront中的匯率不是動態的；您設定的值必須在匯率發生變更時更新。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront 封裝</td> 
   <td><p>若要設定匯率：任何Workfront或Workflow套件</p>
       <p>若要套用有效日期至匯率：工作流程Ultimate套件</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront授權</td> 
   <td><p>標準</p>
       <p>規劃</p></td>
  </tr> 
  <tr> 
   <td>存取層級設定</td> 
   <td>系統管理員</td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 設定匯率

{{step-1-to-setup}}

1. 按一下&#x200B;**專案偏好設定** > **匯率**。
1. 按一下&#x200B;**新增貨幣**。
1. 在&#x200B;**新增貨幣**&#x200B;方塊中，開始輸入貨幣的名稱，然後當它出現在下拉式清單中時按一下它。
1. 在&#x200B;**匯率**&#x200B;欄位中，輸入您所選取貨幣的匯率，與系統中設定為基礎貨幣的匯率比較。
1. 按一下&#x200B;**新增**&#x200B;以新增貨幣及其匯率。
1. （選用）若要變更基本（預設）貨幣，請執行下列任一項作業：

   * Select貨幣名稱旁的核取方塊，並在熒幕底部的動作列中選取&#x200B;**設定預設**。
   * 將滑鼠停留在貨幣名稱上，然後按一下出現的&#x200B;**更多**&#x200B;功能表。 然後，選取&#x200B;**設定預設值**。

     新的預設貨幣已更新，圖示為![預設貨幣圖示](assets/default-icon.png)。

     >[!NOTE]
     >
     >預設貨幣一律顯示在清單的第一位，無論清單如何排序。

1. <span class="preview"> （選擇性）若要停用貨幣以使用匯率，請選取貨幣名稱旁的核取方塊、選取畫面底部動作列中的&#x200B;**停用**，然後按一下確認方塊中的&#x200B;**停用**。 您無法停用預設貨幣。</span>

   <span class="preview">停用貨幣而非刪除貨幣可讓您稍後再次啟用。 已停用的貨幣不會顯示在清單中，而且已停用的貨幣無法設定為專案上的預設貨幣。 如果專案在停用前已設定貨幣和匯率，則貨幣仍會保留在專案上。</span>

   <span class="preview">已停用的貨幣會將&#x200B;**作用中**&#x200B;方塊顯示為未勾選。 若要重新啟用貨幣，請選取貨幣名稱旁的核取方塊，選取畫面底部動作列中的&#x200B;**啟動**，然後按一下確認方塊中的&#x200B;**啟動**。</span>

1. （選擇性）若要刪除貨幣，請選取貨幣名稱旁的核取方塊，在畫面底部的動作列中選取&#x200B;**刪除**，然後在確認方塊中按一下&#x200B;**刪除**。 您無法刪除預設貨幣。

## 設定貨幣匯率的有效日期

幣別匯率的有效日期設定為匯率值在特定日期結束，而另一個匯率開始。 然後會在財務計算中使用正確日期的匯率。

>[!NOTE]
>
>設定日期有效匯率會定義適用於特定日期的系統匯率。 這並不表示所有專案財務計算每天都使用不同的匯率。
>
>當專案的&#x200B;**使用來自系統**&#x200B;的生效日期匯率設定開啟時，計畫成本和收入使用專案的&#x200B;**匯率日期**&#x200B;生效的系統匯率。 他們不會自動使用每日計畫工作之有效率。
>
>如需有關設定專案以使用系統層級日期有效匯率的資訊，請參閱[編輯專案](/help/quicksilver/manage-work/projects/manage-projects/edit-projects.md#finance)。

{{step-1-to-setup}}

1. 按一下&#x200B;**專案偏好設定** > **匯率**。
1. Select為清單中的貨幣，然後按一下動作列上的&#x200B;**管理日期**。
1. 在&#x200B;**（貨幣名稱）日期有效匯率**&#x200B;對話方塊中，選擇目前匯率的&#x200B;**結束日期**。

   或

   選擇新匯率的&#x200B;**開始日期**。

   第一個匯率沒有開始日期，最後一個匯率沒有結束日期。 部分日期會自動新增。 例如，如果第一個匯率沒有結束日期，而您新增了開始日期為2025年12月1日的匯率，則結束日期為2025年11月30日的匯率會新增到第一個匯率，這樣就不會有間隙。

   ![日期有效匯率對話方塊](assets/euro-date-effective-rates.png)

1. 輸入新的&#x200B;**匯率**&#x200B;值。
1. （選擇性）按一下&#x200B;**新增日期有效匯率**&#x200B;以新增此貨幣的有效日期匯率。
1. 按一下「**儲存**」。

## 讓使用者修改專案的預設貨幣

使用者可在符合下列條件時修改專案的預設貨幣：

* 使用者擁有對匯率具有管理存取權的標準或計畫授權。

  如需詳細資訊，請參閱[授予使用者對特定區域的管理存取權](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md)。

* Workfront系統啟用多種貨幣。

若要瞭解使用者如何變更特定專案的預設貨幣，請參閱[變更專案貨幣](../../../manage-work/projects/project-finances/change-project-currency.md)。

## 允許使用者修改工作角色的預設貨幣

當滿足以下條件時，使用者可以修改工作角色的貨幣：

* 使用者擁有對工作角色具有管理存取權的標準或計畫授權。

  如需詳細資訊，請參閱[授予使用者對特定區域的管理存取權](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md)。

* Workfront系統中啟用了多種貨幣。

若要瞭解使用者如何變更指定工作角色的預設貨幣，請參閱[建立和管理工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)。



