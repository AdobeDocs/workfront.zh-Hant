---
title: 在構思空間建立簡報
description: 本文說明如何在創意空間進行腦力激盪和策略化，以建立簡報。 您可以將完成的創意力摘要匯出至檔案或Workfront Planning，以建立或更新記錄。
feature: Workfront Planning
role: User, Admin
author: Alina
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
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '2414'
ht-degree: 1%
---

# 在構思空間建立簡報

<!--add to TOC and miniTOC-->

<span class="preview">此頁面上的資訊是指尚未普遍提供的功能。 它只能做為&#x200B;**創意空間Beta**&#x200B;程式的一部分。</span>

<span class="preview">如需詳細資訊，請參閱[開始使用Adobe Workfront Planning的創意空間](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md)。</span>


>[!IMPORTANT]
>
>本文資訊為僅供同時擁有Adobe Workfront Planning的Workfront客戶使用的功能。 貴公司必須購買額外的Planning套件。
>
>如果您的組織以獨立產品形式購買Workfront Planning，則此處說明的功能無法使用。
>
>如需Workfront Planning的一般資訊，請參閱[開始使用Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md)。
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

使用Adobe Workfront Planning的新功能Ideation Space，您可以將摘要轉換為Planning記錄，或儲存為外部檔案。 匯出的摘要會建立新記錄或更新現有記錄。

本文說明如何在創意空間進行腦力激盪和策略化，以建立簡報。

您可以執行下列動作：

* 若要建立或更新記錄，請將完成的創意力簡報匯出至Workfront Planning。

* 若要在其他應用程式中使用簡介資訊，請將其匯出為下列其中一種檔案型別：

  * PDF
  * 字詞
  * PowerPoint
  * PowerPoint範本

## 存取權要求

+++ 展開以檢視本文中功能的存取需求。 

<!--
are there additional license restrictions or packages to be purchased to have access to Ideation space?? If yes, update the table below
-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr> 
<tr> 
   <td role="rowheader"><p>雲端提供者需求</p></td> 
   <td><p>Amazon Web Services (AWS)</p>
   <p><b>注意：</b></p>
   <p>我們不支援任何其他雲端服務提供者。</p>
   </td> 
  </tr>
<tr> 
   <td role="rowheader"><p>Adobe Workfront 封裝</p></td> 
   <td> 
<ul> 
<li><p>具有Planning套件的任何工作流程</p></li>
<!--
Add this at GA - not available in beta:
Or
<li><p>Any Planning package when purchased as a standalone product</p></li>
-->
</ul>
   </td> 
<!--
<tr> 
<td role="rowheader"><p>Additional products</p></td> 
<td><ul>
<li><p>Adobe GenStudio for Performance Marketing</p></li>
<li><p>Adobe Customer Journey Analytics</p></li>
</ul>
</td> 
</tr> 
-->
<tr> 
   <td role="rowheader"><p>系統需求</p></td> 
   <td><p>必須開啟[設定]區域中[系統偏好設定]中的[同事與MCP偏好設定]設定</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe工作流程授權</p></td> 
   <td><p>標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe計畫授權</p></td> 
   <td><p>標準</p>
   </td> 
  </tr>  
<tr> 
   <td role="rowheader"><p>存取層級設定</p></td> 
   <td> 
   <ul>
   <li><p>您必須將Workflow和Planning授權型別新增到存取層級 <!--when you have both a Workflow and a Planning package--></p>   </li>
   <li><p>必須取消選取存取層級中的停用創意空間設定</p></li>
   <li><p>必須取消選取存取層級中的「在Workfront中停用CX Coworker面板」設定</p></li></ul>
</td> 
  </tr>  
   <tr> 
   <td role="rowheader"><p>物件許可權</p></td> 
   <td> <p>提供或更高許可權給您要新增記錄的工作區和記錄型別 </p>
      <p>系統管理員擁有所有工作區的許可權，包括他們未建立的工作區</p>
      <!--
      not available right now:
      <p>View permissions to Workfront objects to add them to briefs </p>
      -->
      <p>創意力空間的編輯器許可權以建立簡報</p>
   </td> 
  </tr>  
    <!--
    <tr> 
    <td role="rowheader"><p>Adobe GenStudio for Performance Marketing user roles</p></td> 
    <td><p><ul><li>Any GenStudio user role to access Campaigns, Products, and Personas</li>
    <li>GenStudio System Manager to access Activations and Events</li></ul>
    For information, see <a href="https://experienceleague.adobe.com/zh-hant/docs/genstudio-for-performance-marketing/user-guide/intro/user-roles">User roles and permissions</a>. 
    </p>
    </td> 
    </tr> 
    -->
</tbody> 
</table>

如需Workfront存取需求的詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++  

## 建立創意力空間簡報

您可以建立摘要來建立或編輯Planning記錄，或是建立可匯出至其他應用程式的檔案。

1. 使用Planning （Co-worker已開啟）登入Workfront，並執行下列其中一項作業，以首次開啟Ideation空間來建立簡介：

   * 移至&#x200B;**主功能表** ![主功能表](assets/main-menu-lines.png) >按一下&#x200B;**創意空間**

     **創意力空間**&#x200B;主區域隨即開啟。

     主要功能表中的![創意力空間](assets/ideation-space-area-icon-in-main-menu.png)

   * 移至&#x200B;**主功能表** ![主功能表](assets/main-menu-lines.png) > **規劃** >按一下工作區>按一下記錄型別>按一下&#x200B;**新記錄** >按一下&#x200B;**開始創意空間**

     隨即開啟立即連線至新記錄的新畫布。

     ![新記錄中的創意力空間](assets/ideation-space-in-planning-new-record.png)

   * 移至&#x200B;**主功能表** ![主功能表](assets/main-menu-lines.png) > **規劃** >按一下工作區>按一下記錄型別>按一下現有記錄>按一下&#x200B;**在創意空間開啟**

     與所選記錄連線的畫布隨即開啟。

     ![記錄中的創意力空間](assets/ideation-space-button-in-details-page.png)

     如需有關使用創意力空間建立Planning記錄的詳細資訊，請參閱[從創意力空間摘要建立Planning記錄](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md)。

     >[!IMPORTANT]
     >
     >您從中啟動創意力空間的時間點會決定簡短結構。 存在下列情況：
     >
     >* 當您從Planning中的「新增記錄」按鈕啟動摘要時，摘要會包含與您開始使用的記錄型別相同的欄位。
     >
     >* 當您從Planning現有記錄啟動摘要時，摘要會包含與記錄具有相同值的相同欄位。
     >
     >* 當您從Workfront的主要功能表啟動摘要時，摘要會包含您上傳至畫布之檔案的欄位和資訊。

1. 閱讀Beta版合約，然後按一下&#x200B;**同意**。 您必須簽署合約才能使用創意力空間。
1. （視條件而定）如果您從&#x200B;**主要功能表**&#x200B;存取創意力空間，請執行下列其中一個動作，以開啟創意力畫布：

   * 按一下最近開啟的畫布。
   * 按一下&#x200B;**建立新畫布**&#x200B;以開啟新畫布並開始建立創意力簡報。

     創意力空間畫布隨即開啟，新創意力會以下列格式自動加上標題：

     `Untitled ideation - Month date, year at time`

     ![空的創意畫布具有最小化的簡短和同事](assets/empty-ideation-space-with-brief-minimized.png)
   * 搜尋&#x200B;**所有畫布**&#x200B;清單右上角的現有畫布，然後當它出現在清單中時按一下它

     ![創意空間主區域](assets/ideation-space-home-area.png)

     >[!TIP]
     >
     >創意空間首頁區域並非所有畫布都連線至Planning記錄。

1. （選擇性）在&#x200B;**所有畫布**&#x200B;區域中，執行下列任一項作業：

   * 按一下&#x200B;**篩選器**&#x200B;圖示![篩選器圖示](assets/filter-icon.png)，將篩選器套用至畫布清單。 您可以依下列條件篩選：

     * 連結到創意力空間畫布的記錄型別
     * 上次修改或建立畫布的日期。
   * 按一下&#x200B;**重新整理** ![重新整理圖示](assets/refresh-icon.png)以更新所有可用畫布的清單。
   * 按一下&#x200B;**卡片圖示** ![卡片圖示](assets/card-icon.png)，將可用的畫布顯示為卡片。
   * 按一下&#x200B;**清單圖示** ![清單圖示](assets/list-icon.png)，在清單檢視中顯示可用的畫布。
1. （選擇性）在開啟的畫布上，按一下畫面左上角區域中的&#x200B;**首頁**&#x200B;圖示![創意空間首頁圖示](assets/ideation-space-home-icon.png)以返回&#x200B;**創意空間**&#x200B;主區域。

   >[!TIP]
   >
   >創意力空間首頁圖示![創意力空間首頁圖示](assets/ideation-space-home-icon.png)可在任何畫布中使用，即使您從Workfront Planning開啟它亦然。

1. （建議）如果您是第一次開啟構思，請按一下構思名稱來變更名稱。

1. （條件式與選擇性）若要開啟另一個現有畫布，請按一下創意力名稱右側的下拉式功能表，依名稱搜尋，然後按一下顯示在清單中的創意力。

1. 使用「同事」提示來說明您要建立的簡報。

   例如，輸入「為K-12學生建立返校行銷活動，以在美國進行8月份的活動，對象為美國的家長和教師」。  為了儘可能提供簡報，請儘可能指明可用於哪些行銷活動、時間表、利害關係人、核准查核點和其他詳細資訊的資訊。
1. （選擇性）按一下Co-worker提示方塊中的&#x200B;**+**&#x200B;圖示，然後以下列方式附加資訊：

   * **命令**：使用清單中的命令提示同事輸入內容。
   * **附加檔案**：將檔案附加至提示方塊，以將檔案或其資訊新增至創意畫布。 您必須要求同事根據檔案建立卡片，以便稍後將卡片傳送至簡報。
   * **參考物件**：從清單中Select物件，以在您的創意中參考它。 物件必須存在於Workfront中。

1. 按Enter鍵。

1. 回答同事的問題以繼續構思，然後按一下&#x200B;**提交**

   或

   按一下&#x200B;**略過問卷**&#x200B;以略過其他問題。

1. （視條件而定）當同事提議建立創意的卡片時，回答&#x200B;**是**。

   卡片會新增至創意畫布，您可以檢視每個卡片的來源，並決定要將哪一個新增至您的簡報。

   >[!TIP]
   >
   >您不能直接將檔案新增到簡報。 您必須先將檔案資訊傳輸到可傳送給簡報的卡片。

1. （選擇性）按一下Co-worker面板右上角的&#x200B;**聊天**&#x200B;圖示![聊天圖示](assets/chats-icon-coworker.png)，然後按一下&#x200B;**新增聊天**&#x200B;以開啟新的提示，或按一下清單中先前聊天內容之一以返回較舊的聊天。

   如需有關聊天室的詳細資訊，請參閱Adobe CX Enterprise Coworker檔案中的[管理您的聊天室](https://experienceleague.adobe.com/zh-hant/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/ui-guide#manage-your-chats)。

1. 按一下「**搜尋**」圖示「![搜尋」圖示](assets/search-icon.png)以搜尋創意力畫布中的專案，然後按一下畫布在清單中顯示時即可導覽至該畫布。

1. （選擇性）按一下每張卡片底部的&#x200B;**來源**，瞭解資訊的收集來源。

   您可從Workfront Planning或網頁匯入資訊。

   您也可以按一下空間右上角的&#x200B;**來源**&#x200B;圖示![來源圖示](assets/sources-icon.png)，以顯示空間中所有卡片的來源清單。
1. （選擇性）按一下畫布右上角的&#x200B;**註解** ![註解圖示](assets/comments-icon.png)和&#x200B;**@**&#x200B;標籤其他專案，以開始在分享空間中進行腦力激盪。

   使用者將收到有關標籤的電子郵件通知。

   >[!TIP]
   >
   >您可以為一張卡片或一組卡片新增註解。

1. （選擇性）按一下註解卡片內的&#x200B;**篩選器**&#x200B;圖示![篩選器圖示](assets/filter-comments-icon.png)，依下列條件篩選註解：


   * 審閱者
   * 新增註解的時間
   * 狀態（註解已解決或尚未處理的位置）
   * 未讀取（只顯示未讀取的註解）
1. （選擇性）使用卡片上的&#x200B;**向上縮圖**&#x200B;或&#x200B;**向下縮圖**&#x200B;圖示![向上縮圖或向下縮圖圖示](assets/thumbs-up-and-down-icons.png)，對卡片上的資訊的正確性提供意見反應。
1. 按一下卡片或按一下包含所有卡片的框架，然後按一下&#x200B;**新增至簡報**，將其資訊新增至簡報。

   Workfront會將其找到的每個資訊與最可能儲存它的欄位進行比對。

   例如，時間表會新增到日期型別欄位，說明會新增到段落型別欄位。

1. （視條件而定）按一下卡片，然後按一下&#x200B;**詢問AI至……**&#x200B;以取得下一個步驟的想法，然後再將資訊新增至簡報。 答案取決於每張卡片資訊的內容。
1. 按一下「創意力畫布」左上角的&#x200B;**「新增檔案」**&#x200B;圖示![「新增檔案」圖示](assets/add-documents-in-ideation-space.png)，將檔案上傳至空間。 您可以新增先前已新增至空間的新檔案或檔案。

   >[!TIP]
   >
   >必須開啟檔案設定，才能存取檔案並將檔案上傳至空間。
   >如需詳細資訊，請參閱本文中的[設定創意空間畫布](#configure-the-ideation-space-canvas)一節。
   > 
1. 按一下&#x200B;**新增Workfront Connected Planning記錄**&#x200B;圖示![新增Workfront Connected Planning記錄](assets/add-from-wf-planning-on-ideations-space.png)並選取連線記錄型別，然後選取每個型別的記錄，將該記錄的資訊新增至您選取的記錄型別。

   系統會為您選取要新增至空間的記錄建立卡片。 記錄型別會顯示在記錄卡片的左上角。

   >[!TIP]
   >
   >* 從[主要]功能表存取Ideation space時，**新增Workfront連線的Planning記錄**&#x200B;圖示無法使用，而且簡介未連線到Planning記錄。
   >
   >* 只有已連線的規劃記錄才可新增至創意空間畫布，作為您創意內容的前後關聯。 每個新增到畫布的已連線記錄卡都會影響已建立的內容型別，並在您構思期間適用的地方使用該內容。
   >
   >   例如，如果您想要建立必須運用現有記錄型別的行銷活動，則請將這些記錄新增至畫布。

1. （選擇性）在連線的記錄卡上按一下&#x200B;**更多**&#x200B;功能表![更多功能表](assets/more-menu.png)，然後按一下&#x200B;**在Workfront中檢視**。

   記錄的詳細資訊頁面會在Workfront Planning的另一個瀏覽器標籤中開啟。
1. （選擇性）在創意力框架或卡片上Select，按一下&#x200B;**刪除**&#x200B;圖示，然後按一下&#x200B;**刪除**&#x200B;確認。 此卡片會從「創意空間」畫布中移除。

   當您刪除與儲存檔案或記錄相對應的卡片時，專案會從畫布中移除，但會保留在各自的應用程式中。

1. （選擇性）隨時使用右下角的&#x200B;**詢問同事任何**&#x200B;方塊來調整您的想法。

   例如，針對特定卡片輸入`regenerate`，讓AI使用更新的內容重做該卡片。 創意空間會重新執行其推理步驟（搜尋、合成、引證）並更新受影響的卡片。

1. （選擇性）按一下任何表意卡片組中的其中一個紫色聯結器，然後按一下&#x200B;**複製完整提示**&#x200B;圖示，以將產生該卡的提示複製到剪貼簿，然後貼到同事提示方塊中。

   ![複製到提示列圖示](assets/copy-to-prompt-bar-icon-highlighted.png)

1. （選擇性）按一下畫布頂端的&#x200B;**還原**&#x200B;或&#x200B;**重做**&#x200B;圖示![還原和重做圖示](assets/undo-redo-icons.png)以取消或反轉動作。
1. 縮小範圍以檢視完整圖片：您的原始行銷活動目標、所有AI產生的概念卡和引文、其他檔案，以及您拉入的實際Workfront Planning記錄（產品、角色等）。 左下角的&#x200B;**簡介**&#x200B;摘要卡片會將其拉在一起。

1. 按一下左下角的簡介預覽影像並檢閱簡介，然後按一下下列其中一個選項：

   * **匯出至檔案**。 您可以將簡介匯出為下列檔案型別：

     * PDF
     * 字詞
     * PowerPoint （使用或不使用範本）
   * **匯出至Workfront Planning**。 匯出會覆寫Planning記錄中對應到創意的所有現有欄位資料。

   >[!TIP]
   >
   >從[主要]功能表存取Ideation space時，**匯出至Workfront Planning**&#x200B;會變暗，而且簡介未連線至Planning記錄。

   如此一來，便可使用其他資訊完成記錄或檔案的建立。 如果您從現有記錄開始，則摘要中的資訊會新增到記錄中。 如果您開始使用新記錄，則會使用簡介中的資訊建立記錄。

   如需有關使用摘要更新Planning記錄的詳細資訊，請參閱文章[從創意空間摘要建立Planning記錄](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md)中的「關於使用創意空間建立記錄的考量事項」一節。
1. （選擇性）按一下「共用&#x200B;**共用**」以與其他人共用創意力畫布。

   如需詳細資訊，請參閱[與他人共用創意力空間](/help/quicksilver/planning/ideation/share-the-ideation-space.md)。

## 設定創意力空間畫布

創意力空間有一些控制項，可設定您在畫面上看到的內容，並幫助您導覽畫布。

1. 按一下&#x200B;**設定**&#x200B;圖示![設定](assets/setting-icon.png)以控制AI從何處提取資訊，然後從下列&#x200B;**Source型別**&#x200B;中選擇：

   * **檔案** — 檔案已上傳至選取的空間
   * **網頁搜尋** — 外部網頁搜尋
   <!--
     **CJA** — Adobe Customer Journey Analytics
    -->
1. 按一下「**儲存**」。

1. 按一下&#x200B;**說明**&#x200B;圖示![說明圖示](assets/more-information-icon.png)左側的&#x200B;**縮放等級**&#x200B;下拉式功能表，以選取選項。

   從下列選項中選擇:

   * **縮放以符合**
   * **放大**
   * **縮小**
   * 縮放至&#x200B;**50**、**100**、**150**&#x200B;或&#x200B;**200%**
   * **顯示點格線**：開啟選取範圍以顯示點格線。
   * **產品導覽**：使用創意空間時，關閉選取範圍以選擇退出指導提示。

1. 按一下&#x200B;**說明**&#x200B;圖示![說明圖示](assets/more-information-icon.png)以檢閱您可用來瀏覽畫布或選取其他縮放值的鍵盤快速鍵：

| 動作 | 快速鍵 |
| --- | --- |
| 放大/縮小 | Ctrl/⌘ + / − |
| 縮放至100% / | Ctrl/⌘ 1 / 1 |
| 縮放至200% / | Ctrl/⌘ 2 / 2 |
| 縮放以符合 | Ctrl/⌘ 0 / 0 |
| 縮放以符合選取範圍 | Alt Ctrl 0 |
| 縮放至游標 | Ctrl/⌘捲動 |
| 平移 | 按住空格拖曳 |
| 顯示/隱藏點格線 | G |

<!--

    Once opened, the Ideation space agent goes through the following steps:

    1. **Data ingestion and synthesis**:  Pulls relevant information from connected sources. For example: 
    
        * Existing record types or the existing record type that you started from. 
        * Recent documents you might have uploaded in the ideation space. 
        * Web information that matches your prompt criteria.

            >[!TIP]
            >
            >The Web search setting must be turned on for AI to be able to look for information on the web.  
            >For information, see the section [Configure the Ideation space](#configure-the-ideation-space)in this article.
            >
    1. **Audience definition**: Identifies or recommends target audience parameters based on historical patterns
    1. **Strategy framing**: Structures the strategic narrative for the campaign
    1. **Messaging and concept ideation**: Generates initial message options and creative concept directions
    1. **Brief generation and planning handoff**: Produces a structured brief that feeds back into the Workfront Planning workspace

        When the Ideation agent finishes the process of collecting all the information, the following things occur: 
    
        * Five cards are created and are organized by relevant and like-information. 

            The cards are titled using various steps in the creation of the requested record, for easy recognition. 
    
            For example, they could be named:

            * Plan
            * Timeline
            * Segments
            * Mechanics  
            * Messaging 

        The cards titles are custom to each card in the ideation. 

        * The cards are placed inside the same frame indicating this is the result of one ideation. 

        * A brief is created and displays in a preview image in the lower-left corner of the Ideation space. <!
    
        The brief contains suggested fields that the system considers pertinent to the ideas you are exploring. 
-->






