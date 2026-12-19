---
title: 使用CX Enterprise Coworker從Airtable移轉至Workfront Planning
description: 您可以使用Adobe CX Enterprise Coworker將Airtable基底移動到Adobe Workfront Planning中。 同事會讀取您的基礎、建議其結構如何對應至Planning、建立相符的工作區以及將您的資料載入其中。 您可在進行變更前，先檢閱並核准每個變更。
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# 使用CX Enterprise Coworker從Airtable移轉至Workfront Planning

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## 概觀

您可以使用Adobe CX Enterprise Coworker適用的Airtable移轉外掛程式，將Airtable基底移轉至Adobe Workfront Planning。 同事會讀取您的基礎、建議其結構如何對應至Planning、建立相符的工作區以及將您的資料載入其中。 您可在進行變更前，先檢閱並核准每個變更。

Co-worker會將Airtable內容轉換為Planning，如下所示：

* **基底：**&#x200B;成為Planning工作區。
* **資料表：**&#x200B;成為記錄型別。
* **欄位：**&#x200B;成為相符記錄型別上的欄位。 單選欄位會保留其原始選項。 日期成為日期欄位，預算成為貨幣欄位，預估時數成為數字欄位，而長文字欄位（例如「目標」會保留長文字）。
* **記錄：**&#x200B;已載入相符的記錄型別。
* **連結的記錄：**&#x200B;成為Planning連線。 Airtable會將每個連結儲存在兩個表格上，因此Co-worker會建立每個關聯性一次，並略過重複的反向欄位。

Co-worker會依此順序載入資料：工作區、記錄型別和欄位、記錄，然後是連線。 完成時，它會比較每個表格的記錄計數，並抽查記錄。

同事對您的Airtable基底具有唯讀存取權。 它不會變更或刪除Airtable中的任何專案。

本文中的範例移轉了包含四個表格（團隊、管道、行銷活動和交付專案）和33筆記錄的春季產品上市基底。

### 存取權要求

* Workfront管理員必須完成本文的一次性設定。
* 您需要一個Airtable帳戶，該帳戶可以存取您要移轉的基礎，並可以建立個人存取權杖。
* 您需要許可權才能在Workfront Planning中建立工作區。

### 限制

* Airtable是唯一支援的來源。 預計不久將會從monday.com進行移轉。
* Co-worker不會針對Airtable執行個別的逐筆記錄比較。 移轉完成後請檢閱資料。
* 如果同事無法從Airtable設定決定貨幣代碼，貨幣欄位會使用USD。

## 完成一次性設定

請在首次移轉前完成這兩個步驟。 您不需要在後續的移轉中重複這些步驟。

### 允許寫入工具

管理員會為每個Workfront執行個體完成此步驟一次。 如果沒有撰寫工具，同事可以讀取Workfront，但無法建立任何內容。

1. 在Workfront中，移至&#x200B;**設定** > **系統** > **偏好設定**。
2. 在&#x200B;**同事與MCP偏好設定**&#x200B;區段中，開啟&#x200B;**寫入MCP工具**。
3. 選取&#x200B;**「儲存」**。

### 安裝Airtable移轉外掛程式

每位使用者都會安裝外掛程式一次。 或者，管理員也可以為整個組織安裝一次。

1. 在Workfront中，開啟應用程式切換器，然後選取&#x200B;**同事**。
2. 移至&#x200B;**自訂** > **外掛程式**。
3. 搜尋&#x200B;**Airtable**。
4. 安裝&#x200B;**可空運移轉**&#x200B;外掛程式。 安裝後，其卡片會顯示&#x200B;**移除**&#x200B;按鈕。
5. （選擇性）若要為整個組織安裝外掛程式，管理員會選取頁面頂端的&#x200B;**組織**&#x200B;索引標籤，並在此安裝，而非&#x200B;**使用者**&#x200B;索引標籤。

## 移轉您的Airtable基底

### 步驟1：開始移轉

1. 在Workfront Planning中，移至&#x200B;**工作區**&#x200B;頁面並選取&#x200B;**建立工作區**。
2. Select **移轉資料**。
3. 在&#x200B;**從其他工具**&#x200B;移轉資料對話方塊中，選取&#x200B;**Airtable**，然後選取&#x200B;**開始**。

Co-worker會在頁面旁的面板中開啟。

### 步驟2：連線Airtable

同事需要個人存取權杖，以唯讀方式存取您的基底。

1. 在&#x200B;**連線Airtable**&#x200B;對話方塊中，選取&#x200B;**在Airtable中建立權杖**。 Airtable產生器中心會在新標籤中開啟。
2. 在Builder中心，選取&#x200B;**建立Token**。
3. 在&#x200B;**名稱**&#x200B;欄位中，輸入權杖的名稱，例如`Workfront Planning read access`。
4. 在&#x200B;**存取**&#x200B;下，選取&#x200B;**新增基底**，並僅新增您要移轉的基底。
5. 在&#x200B;**領域**&#x200B;下，選取&#x200B;**新增領域**&#x200B;並新增這兩個領域：
   * `data.records:read`以讀取您的記錄
   * `schema.bases:read`以讀取基底的結構
6. Select **建立Token**&#x200B;並複製Token。
7. 返回Workfront，將權杖貼到&#x200B;**個人存取權杖**&#x200B;欄位，然後選取&#x200B;**連線並啟動**。

同事會將權杖儲存在您的同事密碼中，並開始讀取您的基底。

### 步驟3：複查計畫

「同事」會列出您的「可空載」基準、盤點表格與記錄盤點，然後提出計畫。 在此範例中，它找到所有四個表格和33筆記錄。

Co-worker在變更任何專案之前，會總結將您的基礎對應至Planning的方式，並詢問資料載入位置。

1. 檢閱建議的表格、欄位和連結對應。
2. 在&#x200B;**Workspace**&#x200B;問題中，選取下列其中一個選項：
   * **新工作區：**&#x200B;會建立以您的基底命名的工作區，並使用如圖所示的對應。
   * **現有工作區：**&#x200B;會將資料載入您命名的工作區。
   * **變更對應：**&#x200B;可讓您先說明對映的變更。
3. Select **提交**。

您也可以輸入澄清問題，或告訴同事在訊息方塊中執行不同的動作。

### 步驟4：核准變更

在您提交答案後，同事會建置工作區。 它會對每種新型別的變更要求一次許可權，例如建立記錄型別和建立記錄。

1. 當&#x200B;**同事需要您的許可權來執行下列作業**&#x200B;卡片出現時，請檢閱作業。
2. Select會勾選核取記號以核准，或選取X以拒絕。
3. 對出現的每個卡片重複此步驟，直到「同事」完成為止。

如果步驟失敗，Co-worker會重試該步驟。 在此範例中，日期欄位的格式失敗，Co-worker連同連線欄位一起重試。

## 驗證結果

移轉完成時，同事會報告移動的專案。 摘要包含一個表格，比較每個Airtable表格的記錄數與Planning中建立的記錄數，並附註欄位和連結的對應方式。

1. 在摘要中，選取&#x200B;**開啟工作區**。
2. 開啟每個記錄型別，並確認記錄、欄位值和連線是否正確無誤。 例如，在「行銷活動」記錄型別中，檢查狀態、預算、目標、啟動日期、擁有者、管道和交付專案。
3. 比較這些計數與您的Airtable基底。 在範例中，團隊有6筆記錄、「管道7」、「行銷活動5」和「交付專案15」，而且所有記錄均已建立。

您的Airtable基礎現在已準備好在Workfront中進行規劃。
