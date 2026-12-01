---
product-area: documents
navigation-topic: approvals
title: 更新Workfront Fusion案例以進行統一檢閱和核准
description: 當您的組織採用Workfront雲端儲存空間並統一檢閱和核準時，清查、分類和修正以舊版Workfront校訂為基礎的Adobe Fusion案例。
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---
# 更新Workfront Fusion案例以進行統一檢閱和核准

當您的組織移至Adobe雲端儲存空間時，有些Workfront Fusion案例需要更新，才能使用使用Adobe雲端儲存空間的專案。 使用Workfront Proof、建立專案或使用檔案的情境最有可能受到影響。 僅適用於舊版Workfront儲存空間上專案的情境，照原樣持續運作。

Fusion移轉評估技能會透過Adobe Workfront Fusion MCP伺服器讀取您的案例，並告訴您哪些案例需要變更，以及下一步要做什麼。 您可在受支援的AI代理平台（例如Claude、ChatGPT或Copilot）中使用它。

在您的Workfront管理員為您的案例使用之專案開啟群組的Adobe雲端儲存空間之前，先執行評估。 這樣您就有時間先更新受影響的情境。

如需貴組織移至Adobe雲端儲存空間時哪些變更的摘要，請參閱[在Adobe雲端儲存空間上移至Workfront](/help/quicksilver/review-and-approve-work/workfront-storage.md)。

## 先決條件

您必須先完成下列步驟，才能使用此技能：

* 使用Adobe Workfront Fusion MCP伺服器將Fusion連線至您的AI代理平台。 如需詳細資訊，請參閱Workfront Fusion檔案中的[設定Adobe Workfront Fusion MCP伺服器](https://experienceleague.adobe.com/zh-hant/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)。
* 擁有使用中的Adobe Workfront Fusion授權，並存取您要檢閱的Fusion組織。
* 擁有Fusion使用者角色和團隊角色，可授予您要檢閱之情境的存取權。
* 存取支援技能的MCP相容AI代理平台，例如Claude、ChatGPT或Copilot。

>[!IMPORTANT]
>
>此技能只會讀取您的情境。 它不會建立、執行、更新或刪除這些專案。


## 安裝技能

在您的AI代理平台中安裝一次該技能，然後開始新的對話以使用它。

* **Claude**：在[自訂] > [技能]中上傳技能檔。 如需詳細資訊，請參閱Claude檔案中的[在Claude中使用技能](https://support.claude.com/en/articles/12512180-use-skills)。
* **ChatGPT**：在「外掛程式>技能」中上傳技能。 如需詳細資訊，請參閱ChatGPT檔案中的[&#x200B; ChatGPT技能](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)。
* **Copilot**：將技能加入您的Copilot代理程式或工作區。 如需詳細資訊，請參閱下列文章：
  * 在Microsoft Copilot Studio檔案中[新增現有技能至您的代理程式](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)
  * 在GitHub Copilot檔案中新增GitHub Copilot的代理程式技能[&#128279;](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)

若要確認已安裝技能，請要求代理程式列出其可用的技能。

## 您可以用技能做什麼

安裝技能後，請要求代理程式以自然語言檢閱您的案例。 您可以運用技能：

* **檢閱單一案例。** 瞭解案例是否受到影響、原因以及如何加以修正。 我們建議從一個案例開始。
* **檢閱您的所有案例。** 取得摘要，以根據情境需要的關注度來分組情境，以便您規劃工作。
* **尋找使用Workfront Proof的案例。** 這些情況最可能需要重建。
* **清除後續步驟。** 對於每個受影響的情境，該技能說明了是更新、重建還是使用核准範本等原生功能來取代。
* **在建立新案例時檢查新案例。** 請檢閱您未來建立的情境，以確保其能與Adobe雲端儲存空間搭配使用，並整合檢閱和核准。

### 提示範例

* *使用Fusion移轉評估技能來檢閱使用中的案例，並告知哪些案例需要變更，然後再移至Adobe雲端儲存空間。*
* *我的哪些案例使用Workfront Proof？*
* *此情境需要什麼才能使用Adobe雲端儲存空間專案？*

如果您可以存取多個Fusion組織，則可以在對話期間切換組織。 要求代理程式列出您的組織，然後要求它切換到您要檢閱的組織。 例如： _切換至行銷作業組織_。

當您重建情境時，我們建議使用Adobe Workfront統一檢閱和核准聯結器。 如需詳細資訊，請參閱Workfront Fusion檔案中的[Adobe Workfront統一檢閱和核准模組](https://experienceleague.adobe.com/zh-hant/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules)。

>[!NOTE]
>
>有時技能無法決定情境的後續步驟。 發生此情況時，請聯絡Workfront客戶支援。 告訴他們您已使用Fusion移轉評估技能，並包含該技能對該情境的發現。

## 下載技能

[下載Fusion移轉評估技能](assets/fusion-acs-ura-migration.zip)

## 相關文章

* [設定Adobe Workfront Fusion MCP伺服器](https://experienceleague.adobe.com/zh-hant/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [在Adobe雲端儲存空間上移至Workfront](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [統一檢閱和核准總覽](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [開始使用統一檢閱和核准](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
