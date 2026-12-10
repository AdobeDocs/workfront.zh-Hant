---
navigation-topic: get-started-with-workfront
title: 使用優先順序篩選、分組和排序您的工作
description: 您可以使用篩選器來尋找您要尋找的工作，然後套用分組，讓工作保持井然有序。
author: Courtney
feature: Get Started with Workfront
recommendations: noDisplay, noCatalog
exl-id: 8eb9dcaf-bba3-466d-b06d-5383991bc4ea
TQID: 'https://experienceleague.adobe.com/PNUMhekotNpz3n3bmmwWdH6fRL1-6b0T0PNwQIeR8Eg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 7%
---
# 使用「優先順序」篩選、分組及排序您的工作

您可以使用篩選器來尋找您要尋找的工作，然後套用分組以使其保持井然有序。

優先順序顯示指派給您的工作專案。 您無法在「優先順序」工作清單中看到指派給您團隊的工作專案。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

您必須具有下列存取權才能執行本文中的步驟：

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><strong>Adobe Workfront 封裝</strong></td> 
   <td> <p>任何</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>Adobe Workfront授權</strong></td> 
   <td> 
   <p>要求或更高版本</p>
   <p>投稿人或以上</p> 
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>存取層級設定</strong></td> 
   <td> <p>檢視或編輯更新所在物件的存取權</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>物件許可權</strong></td> 
   <td> <p>檢視物件的存取權</p></td> 
  </tr> 
 </tbody> 
</table>

*如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用標準篩選器篩選您的工作

您可以篩選指派給您的任務和問題。

{{step1-to-priorities}}

1. 按一下工作清單左上角的&#x200B;**篩選器**。
1. 在&#x200B;**標準篩選器**&#x200B;區段中，選取一或多個篩選器以縮小您的工作專案範圍。
   ![篩選](assets/filter-060226.png)

   +++展開以檢視有關可用篩選器的詳細資訊
   <table>
     <tbody>
      <tr>
      <th>篩選器</th>
      <th>說明</th>
      </tr>
       <tr>
         <td>正在處理</td>
         <td>顯示您目前正在處理的專案</td>
       </tr>
       <tr>
         <td>已就緒可開始</td>
         <td>顯示專案與 
         <ul>
         <li>沒有未完成的前置任務或任務限制</li>
         <p>和</p>
         <li>計劃開始日期是過去或未來最多兩週</li>
         </ul>
         </td>
       </tr>
       <tr>
         <td>尚未就緒</td>
         <td>顯示具有
          <ul>
         <li>未完成的前置任務或無法處理專案的任務限制</li></ul>
         <p>或</p>
         <ul>
         <li>超過兩週的計劃開始日期</li>
         </ul>
          </td>
       </tr>
       <tr>
         <td>已請求</td>
         <td>顯示您尚未開始處理的問題</td>
       </tr>
       <tr>
         <td>完成</td>
         <td>顯示過去兩週內完成的工作。 此篩選選項不包含核准。</td>
       </tr>
       <tr>
          <td>專案</td>
          <td>顯示包含您已受指派的任務或問題的專案</td>
       </tr>
       <tr>
          <td>到期日期</td>
          <td>按計畫完成日期顯示工作</td>
       </tr>
       <tr>
          <td>我的焦點</td>
          <td>顯示已指派焦點層級的任務或問題。 焦點層級是由個別使用者指派和管理。</td>
       </tr>
       <tr>
          <td>狀態</td>
          <td>顯示新增、進行中和完成狀態的任務或問題。</td>
       </tr>
     </tbody>
   </table>

   +++

1. （選擇性）按一下&#x200B;**返回預設值**&#x200B;以重設您的選擇。

## 使用智慧型篩選器篩選您的工作

使用自然語言快速篩選工作。

>[!NOTE]
>
>此功能僅適用於使用AI Assistant的統一Adobe體驗客戶。 如需AI助理的詳細資訊，請參閱[AI助理概述](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)。

{{step1-to-priorities}}

1. 按一下工作清單左上角的&#x200B;**篩選器**。
1. 按一下&#x200B;**智慧型濾鏡**。
1. 輸入您要如何篩選您的工作。

   您可以輸入如下的內容：

   * *顯示延遲的任務*
   * *顯示我的優先順序*
   * *顯示今天到期的工作*

## 將您的工作分組

{{step1-to-priorities}}

1. 按一下工作清單左上角的&#x200B;**群組**。
1. Select群組，用以組織您的工作清單。

![群組](assets/groupings-060226.png)

+++ 展開以檢視有關可用群組的詳細資訊

| 群組 | 說明 |
|-----------|-------------|
| 專案 | 這會依專案分組專案。 |
| 到期日期 | 這會將專案依到期時間分組。 到期日由計畫完成日期決定。 |
| 我的焦點 | 這會根據您指派的焦點層級來分組專案。 |
| 狀態 | 這會依下列狀態分組專案：新增、進行中、完成。 <br><b>注意</b>：您目前無法在[優先順序]中使用自訂狀態。 |

+++

### 依「我的優先順序」或「狀態」分組時，拖放工作專案

按「我的優先順序」或「狀態」分組時，您可以在類別之間拖放個別工作專案。

1. 依&#x200B;**狀態**&#x200B;或&#x200B;**我的焦點**&#x200B;將您的工作分組。
2. 將滑鼠停留在工作專案上，按一下&#x200B;**拖曳**&#x200B;圖示並將其移至所需類別。
   ![拖曳圖示](assets/drag-and-drop.png)

## 排序您的工作

### 依群組排序

若要在群組內排序您的工作，請開啟&#x200B;**群組**，並選取是否要以遞增或遞減順序排序。

![分組排序](assets/sort-in-groups.png)

### 排序欄

若要排序個別欄，請移至欄並按一下向下箭頭。

![欄](assets/sort-columns.png)中的向下箭頭

### 展開或摺疊所有群組區段

若要展開或收合所有群組區段，請開啟&#x200B;**群組**，如果群組已收合，請按一下&#x200B;**全部展開**；如果群組已展開，請按一下&#x200B;**全部收合**。

![展開或收合群組](assets/expand-collapse-groups.png)
