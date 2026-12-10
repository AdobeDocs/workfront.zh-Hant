---
title: 使用由AI支援的表單填寫功能，使用提示或檔案填寫請求
content-type: reference
description: 您可以使用AI輸入提示或提供檔案來自動填寫請求欄位。
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 2%
---
# 使用由AI支援的表單填寫功能，使用提示或檔案填寫請求

>[!IMPORTANT]
>
>若要使用此功能，您的組織必須符合使用Workfront AI Assistant的需求。 如需詳細資訊，請參閱[&#x200B; AI助理的必要條件](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant)。
>
>從2026年9月開始，AI Assistant即將轉換成CX Enterprise Coworker，這是一個讓使用者輕鬆完成工作的對話式介面。
>
>保健、金融或其他具有敏感資料產業的組織目前無法提供同事。
>
>如果上述組織在CX Enterprise Coworker推出前已接受AI合約，便可使用AI助理。
>
>AI助理在2027年4月15日後將不再可用。
>
>如需同事的資訊，請參閱[Workfront中的CX Enterprise Coworker概觀](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。

AI表單填寫可協助您根據輸入的提示自動填寫請求欄位。 它也可以根據您新增到提示的以下資訊填寫欄位：

* 電子郵件
* 已上傳的檔案
* 專案、任務或問題的連結。

您可以在提交請求之前核准或拒絕這些建議。

在Workfront請求區域中建立請求時，可針對Workfront和Workfront Planning請求使用此功能。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront或Workflow套件</td> 
   <td> <p>任何 </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td> <p>投稿人或以上</p>
   <p>要求或更高版本</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>編輯問題的存取權</p>  </td> 
  </tr> 
   <td role="rowheader">物件許可權</td> 
   <td><p>將請求新增至請求佇列的存取權</p> <p>檢視現有請求或更高的許可權</p> <p>如需設定要求佇列的資訊，請參閱<a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">建立要求佇列</a>。 </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先決條件

若要使用AI支援的表單填寫功能來使用提示或檔案填寫請求，必須套用下列的&#x200B;**所有**：

* 您的組織必須有Select、Prime、Ultimate Workfront或Workflow套件
* 下列設定必須在2026年9月CX Coworker推出前啟用。 下列設定已不再提供使用。 如果您要為貴組織啟用這些功能，請聯絡您的Workfront客戶代表：
  * 您的Workfront管理員必須已簽署貴組織的Adobe Gen AI合約

    如需簽署合約的詳細資訊，請參閱[簽署Adobe Gen AI合約](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md)。
  * 您的Workfront管理員必須在您組織的系統設定中啟用AI助理

    如需有關在系統設定中啟用AI助理的詳細資訊，請參閱[啟用或停用AI助理](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md)。

## 使用由AI提供支援的表單填寫時的注意事項

使用由AI提供支援的表單填寫時，請考慮下列事項

* AI表單填寫不會覆寫您已填寫的任何欄位。
* 使用者不會收到他們無法存取的資料建議。
* 不支援依賴計算資料的欄位。 例如，如果欄位A是計算欄位，而欄位B的選項衍生自欄位A，則表單填寫無法自動填寫欄位B。

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## 為您的組織啟用由AI支援的表單填寫

>[!NOTE]
>
>由AI支援的表單填寫功能會在組織層級啟用，並且無法針對特定使用者或存取層級啟用或停用。

如需詳細資訊，請參閱[設定系統偏好設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)。

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## 從文字提示取得建議

AI表單填寫可根據文字（例如電子郵件）建議欄位值。 您貼入文字區塊，Workfront會處理文字，以根據文字建議欄位值。

例如，如果電子郵件包含「這在6月1日到期」，並且請求表單有到期日期的欄位，則AI表單填寫將建議該欄位值在6月1日。

填寫表單時，Workfront也會檢查先前是否有類似內容的請求。 例如，如果提示指出請求是針對特定使用者端，Workfront可以根據先前的請求，自動尋找並輸入該使用者端的帳單地址。

您可以貼上文字以套用至整個表單或表單的單一區段。

若要根據貼上的文字提示使用建議：

1. 開始建立請求。

   如需指示，請參閱[建立及提交要求](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)。

1. 若要將文字提示套用至整個表單，請按一下表單名稱下方的AI圖示![AI圖示](assets/request-prompt-icon.png)。

   或

   若要套用單一區段的文字提示，請按一下區段名稱旁的AI圖示![AI圖示](assets/request-prompt-icon.png)。

1. 將文字貼到提示方塊中。
1. 按一下&#x200B;**填寫表單**。

   Workfront會產生表單的建議。
1. 對於每個欄位建議，請為該欄位選取&#x200B;**接受**&#x200B;或&#x200B;**拒絕**。

   ![接受或拒絕建議](assets/accept-reject-suggestion.png)

   或

   Select **全部接受**&#x200B;或頁面頂端的&#x200B;**全部拒絕**&#x200B;以接受或拒絕所有建議。

   >[!NOTE]
   >
   >當您提交請求時，任何未稽核的建議都會自動被接受。
1. 按一下&#x200B;**提交**&#x200B;以提交要求。

### 文字提示範例

這些範例顯示AI可參考其他專案的各種方式的提示。

#### 參考過去的客戶行銷活動

>[!BEGINSHADEBOX]

建立類似的行銷活動要求，就像我們（客戶公司）在第二季上市時所做的那樣，但這次是針對他們的汽車部門。 保留相同的傳遞集和受眾設定檔。

>[!ENDSHADEBOX]

#### 在現有專案上建置

>[!BEGINSHADEBOX]

使用我們去年春天在（專案名稱）專案啟動中所使用的相同設定。 我想要進行以相同執行對象為目標的數位廣告行銷活動，但包含本季的更新日期。

>[!ENDSHADEBOX]

#### 重複使用過去交付專案的樣式

>[!BEGINSHADEBOX]

準備與我們去年執行的（客戶公司）夏季促銷活動類似的請求。 專注於社群媒體資產，保持西班牙語為主要語言，並將預算調整為75,000美元。

>[!ENDSHADEBOX]

#### 展開舊版行銷活動型別

>[!BEGINSHADEBOX]

請參考Q1的（行銷活動名稱）網路研討會系列行銷活動。 我想要相同的註冊工作流程和資產，但這次主題是「財務規劃的人工智慧」，對象是年輕的專業人士。

>[!ENDSHADEBOX]

#### 重複不同產品的請求

>[!BEGINSHADEBOX]

設定行銷活動請求，就像我們處理的（客戶公司）品牌重塑專案一樣，但取代為（新客戶公司）作為客戶。 讓所有交付專案與企業品牌保持一致。

>[!ENDSHADEBOX]

#### 含隱含參照的敘述風格

>[!BEGINSHADEBOX]

我們正在策劃一場類似於去年所推出的假日社交廣告的促銷活動。 預算應約為5萬，目標是創造銷售機會，交付成果應包含Instagram和TikTok資產。

>[!ENDSHADEBOX]


## 根據您上傳的檔案取得建議

由AI支援的表單填寫可使用提示填寫請求，或根據您上傳的檔案建議欄位值。

此型別的建議也會檢查先前是否有類似內容的請求。 例如，如果提示指出請求是針對特定使用者端，Workfront可以根據先前的請求，自動尋找並輸入該使用者端的帳單地址。

### 檔案上傳護欄

#### 支援的檔案類型

支援的檔案型別如下：

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### 支援的檔案大小

每個檔案的大小最多可達100 MB

#### 檔案數

您最多可上傳50個檔案（頁面、幻燈片或工作表）。

>[!IMPORTANT]
>
>檔案會轉換為一系列影像，每個影像都視為個別檔案。
>
>例如，您可以上傳一個含有50張幻燈片的PowerPoint，或是5個各有10頁的Word檔案。

#### 支援的欄位型別

Workfront欄位型別會影響指定欄位是否可自動填入。

<table>
<tr>
<td><b>支援的</b><br>由AI支援的表單填寫可以填寫</td>
<td><b>不支援</b> <br>由AI支援的表單填寫未填寫</td>
</tr>
<tr>
<td>
<ul>
<li>單行文字</li>
<li>文字區域或段落</li>
<li>日期欄位</li>
<li>核取方塊</li>
<li>選項按鈕</li>
<li>單一和多重Select下拉式清單</li>
<li>外部查詢</li>
<li>內部查詢</li>
<li>參考</li>
<li>Workfront Planning內嵌欄位</li>
</ul>
</td>
<td><li>自動提示</li>
</ul>
</td>
</tr>
</table>

#### 其他最佳實務

將檔案上傳至AI表單填寫時，請考量下列事項：

* AI表單填入目前已針對拉丁字母最佳化。
* 我們建議使用8點或更大的文字大小。
* AI Form Fill可能難以處理檔案中的影像，例如旋轉或扭曲的影像、圖形、計數或利用影像中物件的空間原因。
* 一如既往，我們建議在提交請求前先檢查結果的準確性。

### 上傳檔案以自動填寫請求

您可以上傳要套用至整個表單或表單單一區段的檔案。

1. 開始建立請求。

   如需指示，請參閱[建立及提交要求](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)。

1. 若要將檔案套用至整個表單，請按一下表單名稱下方的AI圖示![AI圖示](assets/request-prompt-icon.png)。

   或

   若要將檔案套用至單一區段，請按一下區段名稱旁的AI圖示![AI圖示](assets/request-prompt-icon.png)。

1. 按一下&#x200B;**上傳檔案**，然後從檔案管理員中選取檔案。

   或

   將檔案從您的檔案管理員拖曳至&#x200B;**上傳檔案以自動填寫請求表單**&#x200B;方塊。
1. 按一下&#x200B;**填寫表單**&#x200B;或&#x200B;**填寫區段**。

   Workfront會產生表單的建議。
1. 對於每個欄位建議，請為該欄位選取&#x200B;**接受**&#x200B;或&#x200B;**拒絕**。

   ![接受或拒絕建議](assets/accept-reject-suggestion.png)

   或

   Select **全部接受**&#x200B;或頁面頂端的&#x200B;**全部拒絕**&#x200B;以接受或拒絕所有建議。

   >[!NOTE]
   >
   >當您提交請求時，任何未稽核的建議都會自動被接受。
1. 按一下&#x200B;**提交**&#x200B;以提交要求。

### 新增另一個物件的連結以自動填寫請求

您可以將現有專案、任務或問題的連結新增至提示，以套用至整個表單或表單的單一區段。

1. 前往您想要將其資訊納入新請求的專案、任務或問題，並將物件的連結從瀏覽器地址行複製到剪貼簿。

   專案、任務或問題必須與您的請求位於相同的Workfront例項。

1. 開始建立請求。

   如需指示，請參閱[建立及提交要求](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)。

1. 若要將連結物件的資訊套用至整個表單，請按一下表單名稱下方的&#x200B;**AI圖示** ![AI圖示](assets/request-prompt-icon.png)。

   或

   若要套用單一區段連結物件的資訊，請按一下區段名稱旁的&#x200B;**AI圖示** ![AI圖示](assets/request-prompt-icon.png)。

1. 開始新增提示，然後將您從專案、任務或問題複製的連結貼到提示視窗中。
1. （視條件而定）按一下&#x200B;**套用至表單**&#x200B;或&#x200B;**套用至區段**。
1. 按一下&#x200B;**填寫表單**&#x200B;或&#x200B;**填寫區段**。

   Workfront會產生表單的建議。
1. 針對每個欄位建議，按一下該欄位的&#x200B;**接受建議**&#x200B;或&#x200B;**拒絕建議**&#x200B;圖示。

   ![接受或拒絕建議](assets/accept-reject-suggestion.png)

   或

   Select **全部接受**&#x200B;或頁面頂端的&#x200B;**全部拒絕**&#x200B;以接受或拒絕所有建議。

   >[!NOTE]
   >
   >當您提交請求時，任何未稽核的建議都會自動被接受。
1. 按一下&#x200B;**提交**&#x200B;以提交要求。

## 疑難排解

如果您沒有收到預期的建議，可能是因為下列其中一個原因：

* 您必須在系統中擁有至少一個月的請求資料，然後才能建議來自先前請求的欄位值。
* 您在上傳要從中提取建議的檔案時，可能未依循檔案上傳護欄。 如需詳細資訊，請參閱本文中的[檔案上傳護欄](#document-upload-guardrails)。
* AI表單填寫可填入外部查詢欄位值。 但是，如果外部查詢欄位對公式欄位具有相依性，則AI無法準確擷取欄位選項，並且不會填入該欄位值。


