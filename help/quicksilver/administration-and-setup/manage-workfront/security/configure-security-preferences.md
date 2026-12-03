---
user-type: administrator
product-area: system-administration;user-management;setup
navigation-topic: security
title: 設定系統偏好設定
description: 身為Adobe Workfront管理員，您可以設定Workfront系統的偏好設定，包括安全性偏好設定。
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: f92ceed7-b191-425b-9fff-1b0947f32db8
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/46D3BBajFk39FP-dMDk0SuSSGM5nYPKas11Bs159R9Y'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 79d16240fafd23700fc6dcfb297aad66747ad7cc
workflow-type: tm+mt
source-wordcount: '1642'
ht-degree: 7%
---
# 設定系統偏好設定

<!--
DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.</p>
-->

<!--Audited: 05/2024-->

{{preview-fast-release-general}}

{{important-admin-console-onboard}}

身為Adobe Workfront管理員，您可以設定Workfront系統的偏好設定，包括：

* 從行動應用程式和其他整合式應用程式存取Workfront
* 將Workfront內嵌至iframe的規則

您在系統偏好設定中進行的變更會影響系統中所有使用者，以及他們在Workfront中的體驗。

我們建議您在Workfront實作期間設定系統偏好設定，之後只需偶爾重新造訪一次。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 封裝</td> 
   <td><p>任何</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront授權</td> 
   <td><p>標準</p><p>規劃</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">存取層級設定</td> 
   <td> <p>您必須是Workfront管理員。</p> </p> </td> 
  </tr> 
 </tbody> 
</table>

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 設定您的系統偏好設定

{{step-1-to-setup}}

1. 在左側面板中，按一下&#x200B;**系統** > **偏好設定**。

1. Select下列任一欄位來建立組織的設定：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
         <td role="rowheader"> <p>啟用快速發佈程序</p> </td> 
         <td>可讓您為貴組織啟用每月Workfront發行，而非每季發行。</p><p>如需快速發行程式的詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md" class="MCXref xref">為您的組織啟用或停用快速發行</a>。</p></td> 
        </tr> 
        <tr> 
         <td role="rowheader"> <p>允許在iframe中內嵌Workfront</p> </td> 
         <td>可讓您將Workfront內嵌於iframe中。<p>此選項預設為停用。</p><p><b>重要</b>：在iframe中顯示Web應用程式，會使應用程式容易發生點選劫持安全性弱點。</p></td> 
        </tr> 
        <tr> 
         <td role="rowheader">Office 365 增益集允許 SAML 2.0 驗證</td> 
         <td> <p>當Workfront與SAML 2.0單一登入解決方案整合時，可讓您僅將Workfront內嵌在Office 365增益集適用的iframe中。 </p> <p>此選項預設為啟用。</p> <p><b>注意</b>：如果您啟用上述選項<strong>允許在iframe中內嵌Workfront</strong>，則選項<strong>允許Office 365增益集中的SAML 2.0驗證</strong>已啟用且變暗。</p> </td> 
        </tr> 
        <tr> 
         <td role="rowheader">啟用在建立外部頁面URL時使用工作階段資訊</td> 
         <td> <p>允許使用者在將外部頁面新增到儀表板時使用網站的工作階段ID資訊。</p> <p>此選項不安全，預設為關閉。 建議改用OAuth進行整合。</p> <p>如需將外部頁面新增至控制面板的詳細資訊，請參閱<a href="../../../reports-and-dashboards/dashboards/creating-and-managing-dashboards/embed-external-web-page-dashboard.md" class="MCXref xref">將外部網頁內嵌於控制面板</a>。</p> </td> 
        </tr> 
        <tr> 
         <td role="rowheader">讓人們使用Workfront的行動應用程式</td> 
         <td> <p>允許使用者存取行動應用程式（適用於iPad和行動電話應用程式的Workfront檢視）</p> <p>此選項預設為啟用。 </p> <p>如需Workfront檢視的相關資訊，請參閱<a href="../../../workfront-basics/mobile-apps/using-workfront-view/use-workfront-view.md" class="MCXref xref">使用Adobe Workfront檢視</a>。 如需行動應用程式的詳細資訊，請參閱<a href="../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/use-the-mobile-app.md" class="MCXref xref">使用Adobe Workfront行動應用程式：文章索引</a>。</p> </td> 
        </tr> 
        <tr> 
      <td role="rowheader"> <p>透過使用電子郵件地址與沒有Workfront帳戶的人共同作業</p> </td> 
      <td>可讓Workfront使用者透過包含電子郵件地址而非姓名來與沒有Workfront帳戶的人共用特定專案。 使用者可使用其電子郵件地址與外部使用者共用下列專案：
       <ul>
        <li>文件<br></li>
        <li>檔案請求<br></li>
        <li>檔案核准</li>
        <li>行事曆</li>
       </ul><p>此選項預設為啟用。</p> <p><b>重要</b>：如果停用此選項，您的Workfront執行個體將無法使用外部使用者存取層級。 如需詳細資訊，請參閱<a href="../../../administration-and-setup/add-users/access-levels-and-object-permissions/default-access-levels-in-workfront.md" class="MCXref xref">內建存取層級</a>。</p> </td> 
     </tr> 
     <!--
     <tr> 
      <td role="rowheader">Require external users to register with a password</td> 
      <td> <p>Requires external users to register before they are able to view items in Workfront. By default, this option is disabled. When you enable this option, people without a Workfront account who are included in certain updates by their email address, will be prompted to create an account before they can view the item they are included on. This creates an External User account for them.</p> <p>This option is disabled by default.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Automatically log users out after</td> 
      <td> Lets you specify when a user is logged out of Workfront, after a period of inactivity. By default, users are logged out after 8 hours of inactivity. <p>This option also affects Workfront customers who are using a single sign-on solution.</p> <p>This setting is not available to organizations that have been migrated to Adobe IMS.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Automatically log mobile users out after </td> 
      <td>Lets you specify when a user is logged out of the Workfront application, after a period of inactivity. By default, users are logged out after 7 days of inactivity. <p>This option also affects Workfront customers who are using a single sign-on solution.</p> <p>This setting is not available to organizations that have been migrated to Adobe IMS.</p></td> 
     </tr>
     -->
     <tr> 
      <td role="rowheader">說明 URL</td> 
      <td>可讓您定義主要功能表說明圖示要前往的內部自訂說明網站。 如需詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/customize-workfront/brand-workfront/configure-custom-help-url.md">設定自訂說明URL</a>。</p></td> 
     </tr>
    <tr> 
      <td role="rowheader">停用存取層級內的自動升級</td> 
      <td>您可以停用投稿人存取層級的自動升級程式。 核取此設定時，超過核准決策限制的貢獻者授權使用者必須由管理員手動升級至新授權。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">啟用「優先順序」工作清單 </td> 
      <td>可讓您選擇為使用者啟用或停用優先順序工作清單體驗。 使用者仍可在Workfront中看到優先順序圖示，但無法存取該功能。 如需有關優先順序的詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/set-up-workfront/workfront-testing-environments/wf-preview-sandbox-environment.md">開始使用優先順序</a>。</td> 
     </tr>
     <tr>
      <td>大量編輯時務必強制填入必要欄位</td>
      <td><p>可讓您選擇當大量編輯物件時，是否強制使用者在必填欄位中輸入資訊。</p> <p>選取此選項時，必要欄位必須先有值，才能以大量編輯模式儲存。 如果必要欄位缺少至少一個大量選取物件的值，則不允許儲存。</p> <p>未選取此選項時，必填欄位僅在使用者修改欄位時強制。 如果欄位未修改，則會視為選用且未驗證。</p></td>
     </tr>
     <tr>
      <td><span class="preview">在大量編輯中啟用進階顯示邏輯</span></td>
      <td><span class="preview"><p>可讓您選擇在大量編輯物件時是否套用進階顯示邏輯。 (請注意，選項僅適用於進階顯示邏輯。 您的組織必須在工作流程Prime或更高版本的套件上，才能存取此邏輯型別。)</p> <p>選取此選項時，會在大量編輯物件期間評估並套用進階顯示邏輯。 欄位的可見度和行為會根據設定的規則和條件動態控制。</p> <p>如果未選取此選項，則邏輯不會套用至大量選取物件上的欄位。</p></span></td>
     </tr>
     <tr>
      <td role="rowheader">在 Admin Console 中建立之使用者的存取層級</td>
      <td>可讓您選擇預設存取層級，以自動指派給透過Adobe Admin Console在Workfront中建立的使用者。 如果您未設定預設值，這些使用者會繼續收到「貢獻者」或「請求者」存取層級。 「系統管理員」和「外部使用者」存取層級不提供為預設值，而且此設定不適用於將Workfront Planning作為獨立產品的組織。<p><b>注意</b>：您不能在存取層級設定為預設時將其刪除。 若要刪除預設存取層級，請先選取不同的預設存取層級。</p></td>
     </tr>
     <tr> 
      <td role="rowheader">儲存偏好設定 </td> 
      <td>您可以在此區段中啟用Adobe雲端偏好設定。 可讓您選擇為整個組織或特定群組啟用或停用Adobe雲端儲存空間。 
      <p>更新下列資訊：</p>
      <ul><li><b>預設</b>：選擇舊版Workfront儲存空間或Adobe雲端儲存空間</li>
      <li><b>允許使用者選取儲存提供者</b>：這允許使用者在建立Workfront物件時，在兩種儲存型別之間進行選擇。</li>
      <li><b>套用至</b>：選擇預設設定是套用至整個組織或特定群組</li>
      <li><b>要轉換為Adobe雲端儲存空間的Select產品組合</b>：您要從Select舊版儲存空間自動轉換為Workfront雲端儲存空間的Adobe產品組合。 當您儲存系統偏好設定時，投資組合會轉換。</li></ul>     
    如需Adobe雲端儲存空間的詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-esm.md">為您的組織啟用Adobe雲端儲存空間</a>。</td></tr>
    <tr> 
      <td role="rowheader">選取要轉換為 Adobe 雲端儲存空間的專案組合 </td> 
      <td>可讓您將現有的舊版Workfront儲存產品組合轉換為Adobe雲端儲存空間。 如需詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/convert-portfolios-to-acs.md">將舊版產品組合轉換為Adobe雲端儲存空間</a>。</td> 
     </tr>
     <tr> 
      <td role="rowheader">啟用 AI </td> 
      <td>透過開啟AI偏好設定區域中的設定，您可以啟用AI，包括AI助理。 <p><b>注意</b>：您的組織必須符合特定要求才能啟用AI。 如需AI的詳細資訊，包括需求，請參閱<a href="/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md">AI助理概述</a>。</p></td> 
     </tr>
    <tr> 
      <td role="rowheader">AI 表單填寫 </td> 
      <td>允許人員使用以AI填寫表單來自動填寫請求表單。 如需詳細資訊，請參閱<a href="/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md">使用AI支援的表單填入功能，使用提示或檔案填入請求</a>。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">請求表單中的智慧型自動完成 </td> 
      <td>可讓您選擇啟用根據先前的請求資料自動完成請求表單的功能。 如需表單自動完成的詳細資訊，請參閱<a href="/help/quicksilver/manage-work/requests/create-requests/autofill-suggestions-from-previous.md">從先前的資料自動填入要求</a>。</td> 
     </tr>
     <tr> 
      <td role="rowheader">選擇加入 AI Beta 版 </td> 
      <td>可讓您選擇啟用Beta中目前的AI功能。 如果啟用此選項，您可以接著選取要啟用哪些AI Beta功能。 如需每個AI Beta功能的詳細資訊，請按一下該功能旁的資訊圖示
    <tr> 
      <td role="rowheader">規劃設計工具</td> 
      <td>這僅適用於已購買Workfront Planning套件的客戶。 開啟此設定可讓您的使用者使用Planning Designer來建立和編輯工作區。 如需詳細資訊，請參閱<a href="/help/quicksilver/planning/general/planning-ai-designer.md">開始使用Adobe Workfront Planning Designer</a>。</td> 
     </tr>
     <tr> 
      <td role="rowheader">唯讀 MCP 工具</td> 
      <td>可讓Workfront MCP伺服器對Workfront資料執行讀取動作，例如尋找或列出專案、任務或其他專案。 此選項預設為啟用。<p>如需Workfront MCP伺服器的詳細資訊，請參閱<a href="/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md">設定Adobe Workfront MCP伺服器</a>。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">編寫 MCP 工具</td> 
      <td>可讓Workfront MCP伺服器對Workfront資料執行建立、更新和刪除動作。 此選項預設為停用。<p>如需Workfront MCP伺服器的詳細資訊，請參閱<a href="/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md">設定Adobe Workfront MCP伺服器</a>。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">已授權的重新導向 URL</td> 
      <td>控制哪些回呼（重新導向） URL可以完成貴組織MCP代理程式的登入，該代理程式會透過自訂AI代理程式平台連線。<p>如需為MCP伺服器新增重新導向URL的說明，請參閱本文中的<a href="#add-or-remove-an-authorized-redirect-url">新增或移除授權的重新導向URL</a>。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">測試環境</td> 
      <td>可讓您存取Workfront測試環境。 如需詳細資訊，請參閱<a href="/help/quicksilver/workfront-basics/priorities/get-started-with-priorities.md">Adobe Workfront預覽沙箱環境</a>。</p></td> 
    </tbody> 
   </table>

1. 按一下「**儲存**」。

   您在此處儲存的變更會影響Workfront中所有使用者的體驗，以及任何以外部使用者身分與系統互動的使用者體驗。

## 新增或移除授權的重新導向URL

授權的重新導向URL可讓您連線自訂AI代理平台，該平台的OAuth回呼URL是您的組織所獨有的，例如包含連線或租使用者ID的URL。

如需關於何時可能需要授權重新導向URL的詳細資訊，請參閱[設定Adobe Workfront MCP伺服器](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md)中的[使用OAuth連線](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md#connect-with-oauth)。

+++ 展開以檢視管理MCP授權重新導向URL的逐步指示。

新增URL：

1. 如果您尚未在[系統偏好設定]頁面上，請按一下Workfront左上角的&#x200B;**主功能表**&#x200B;圖示，按一下&#x200B;**設定**，然後在左面板中，按一下&#x200B;**系統** > **偏好設定**。
1. 在&#x200B;**MCP偏好設定**&#x200B;區域中，**授權的重新導向URL**&#x200B;旁邊，按一下&#x200B;**管理URL**。
1. 輸入&#x200B;**標籤**&#x200B;以識別整合。
1. 輸入回呼&#x200B;**URL**。
1. 按一下&#x200B;**新增**。
1. 按一下「**儲存**」。
1. 若要移除URL，請開啟&#x200B;**管理URL**，移除專案，然後按一下[儲存]。**&#x200B;** 當相關的整合遭到淘汰或妥協時，可能有必要進行此作業。

>[!IMPORTANT]
>
>回呼URL必須完全相符，包括任何URL引數。 Workfront不支援自訂回呼URL的萬用字元或首碼相符。

+++

