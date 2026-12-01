---
title: 2027年第一季度檔案增強功能
description: 2027年第一季度檔案增強功能
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: a80733494dbf95ddb5a43b70dd02f2ea6a10038d
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# 2027年第一季度檔案增強功能

本頁說明了2027年第一季度版本對預覽環境所做的「檔案」增強功能。 如上所述，這些增強功能將於生產環境中提供。

如需2027年第一季發行週期目前可用的所有變更清單，請參閱[2027年第一季發行概觀](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)。

## 評估Adobe雲端儲存空間的Workfront Fusion案例，並進行統一檢閱和核准

>[!NOTE]
>
>這是自助式移轉評估工具。 此版本尚未發行Workfront功能，不會變更Workfront或您的案例。


您現在可以使用Fusion移轉評估技能，在移到支援Workfront雲端儲存空間以及統一檢閱和核准的Workfront版本之前，找出哪些Adobe Fusion案例需要更新。

此技能會在受支援的AI代理平台（例如Claude、ChatGPT或Copilot）中執行，並透過Adobe Workfront Fusion MCP伺服器讀取您的情境。 針對每個受影響的案例，說明需要變更的專案及後續動作。

重要：此技能是移轉工具，不會變更Workfront或您的案例。

如需詳細資訊，請參閱[更新Workfront Fusion的整合稽核與核准案例](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/fusion-remediation-for-unified-approvals.md)。

## Adobe Cloud Drive v1.2.0中的新功能

>[!NOTE]
>
>預覽： 2026年11月25日
>生產快速發行： 2026年11月25日
>適用於所有人的生產： 2026年11月25日
>[!BADGE 同時發行]{type=Neutral}
>[!BADGE 工作流程Ultimate]{type=Informative}

Adobe Cloud Drive v1.2.0推出可上傳檔案、管理同步處理及使用雲端內容的新方式：

* **上傳至雲端（直接上傳）：**&#x200B;在Finder或檔案總管中的檔案上按一下滑鼠右鍵，直接上傳至Adobe雲端儲存空間中的專案，無需先將檔案複製到Adobe雲端磁碟機資料夾。 在同步活動的「直接上傳」區段中監視進度。
* **暫停並繼續同步處理：**&#x200B;在慢速或按流量計費的連線上暫停Adobe雲端磁碟機，然後在您準備就緒後繼續。
* **版本記錄：**&#x200B;瀏覽檔案的雲端儲存版本、編輯版本名稱和說明，並還原成較舊的版本。
* **管理本機存放裝置：**&#x200B;監視本機磁碟使用量、設定存放裝置限制，以及檢視此裝置上標示為[一律執行]的檔案。
* **同步活動：**&#x200B;檢閱最近的上傳、下載和變更，並識別無法同步的專案。
* **在Workfront中開啟：**&#x200B;直接從Finder、檔案總管或同步活動開啟專案的Workfront位置。

如需詳細資訊，請參閱[使用Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md)和[疑難排解Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/troubleshoot-adobe-cloud-drive.md)。

<!--

## Delegate unified document approvals

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now delegate your unified document approvals to another user, who can approve, reject, or mark reviews complete on your behalf during the delegation period. Delegated decisions show both names in the approval workflow, so it's clear who made each decision.

Legacy document and proof approvals remain unsupported.

For more information, see [Delegate approval request](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

-->

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

<!--

## Turn the Approved with changes decision on or off

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

If your organization uses Adobe cloud storage, System Administrators can now turn the "Approved with changes" decision on or off for document approvals. When it's on, reviewers see three decisions (Approved, Approved with changes, and Needs Work) in both the Workfront approval interface and the Frame.io viewer. When it's off, reviewers see only Approved and Needs Work.

The setting lives on the Approval Settings page in Setup, and a live preview on that page shows exactly which decisions reviewers currently see.

For more information, see [Configure the Approved with changes decision](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/configure-approved-with-changes.md).

-->

## 設定統一的稽核和核准電子郵件通知


>[!NOTE]
>
>預覽： 2026年11月5日
>生產快速發行： 2026年11月12日
>適用於所有人的生產： 2027年1月21日

您現在可以設定統一的稽核和核准電子郵件通知。 Workfront一律會傳送這些電子郵件，但您目前無法設定。 現在有18個通知已分組為統一核准，預設為作用中。 Workfront管理員可以在「設定」中為每個人啟用或停用這些設定，使用者可以在他們的設定檔中管理這些設定。

在此更新中，這些通知的電子郵件主旨行略有變更。 主旨列現在會導向結果，例如「您需要在{Document}上核准」。 有關核准整體結果的通知以「最終決定」開頭，因此您可以將其與個別核准者的決定區分開來。

如需詳細資訊，請參閱[設定系統中每個人的事件通知](/help/quicksilver/administration-and-setup/manage-workfront/emails/configure-event-notifications-for-everyone-in-the-system.md)。
