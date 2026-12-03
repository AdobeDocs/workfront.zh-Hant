---
title: 新增計算欄位至表單
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: 您可以將自訂表單附加至物件時，新增使用現有資料產生新資料的計算自訂欄位。
author: Lisa
feature: System Setup and Administration, Custom Forms
role: Admin
exl-id: 407aae49-4bc3-4364-a794-7e170a57a6d3
TQID: 'https://experienceleague.adobe.com/MkpKnVckztNvRWKb2rSDUzt8fnJMWIGKG4sYUmuefig'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '2841'
ht-degree: 1%
---
# 新增計算欄位至表單

{{preview-fast-release-general}}

<!-- Audited: 5/2025 -->

您可以將自訂表單附加至物件時，新增使用現有資料產生新資料的計算自訂欄位。

計算自訂欄位可包含：

* 單一內建欄位的簡單參考。

  >[!INFO]
  >
  >**範例：**&#x200B;若要計算專案和工作產生的收入，您可以建立包含內建欄位「實際收入」的計算自訂欄位。 當有人將自訂表單附加到專案或任務時，專案或任務的收入會顯示在欄位中。

* 參考一或多個欄位的運算式。 這些可以是自訂欄位、其他計算自訂欄位和內建欄位。

  >[!INFO]
  >
  >**範例：**&#x200B;若要計算專案和工作所產生的利潤，您可以建立名為Profit的計算自訂欄位，其中包含從收入中扣除成本的數學運算式。
  >
  >若要這麼做，您可以使用數學運算式SUB （減）搭配內建的Workfront欄位「實際成本」和「實際收入」。
  >
  >在以下步驟中，您可以看到如何建立如以下範例的運算式。

>[!NOTE]
>
>直接欄位的變更會自動觸發計算欄位值的更新。 （直接欄位是Workfront API Explorer中可用的欄位，或是附加到物件的自訂表單中的自訂欄位。） 對參考或公式的變更需要手動重新計算欄位值。

<span class="preview">若要在多個自訂表單中重複使用運算式，您可以在計算中參考公式常數。 如需詳細資訊，請參閱[建立並使用公式常數](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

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

如需詳細資訊，請參閱Workfront檔案中的[存取需求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 在自訂表單中重複使用現有的計算自訂欄位

您可以在屬於不同物件的自訂表單上使用相同的計算自訂欄位。 例如，您可以使用您在任務自訂表單上為專案自訂表單建立的利潤計算欄位。

使用現有的計算自訂欄位時，計算未轉移到新表單。 您必須在新自訂表單的相同欄位上再次新增計算。

您也可以在新表單上為相同欄位進行不同的計算。 保持計算自訂欄位的名稱相同，可確保命名慣例中的連貫性和一致性。

>[!IMPORTANT]
>
>變更計算運算式可能會導致物件上的欄位值過時。 為確保您一律檢視這些欄位中的最新計算，請執行下列任一項作業：
>
>* 在儲存您已在附加的自訂表單中編輯資料的物件後，按一下物件首頁面上的&#x200B;**更多**&#x200B;圖示![更多](assets/more-icon.png)，然後&#x200B;**重新計算自訂運算式**。
>* 大量編輯物件時，Select **重新計算自訂運算式**&#x200B;選項。
>* 在自訂表單上編輯計算的自訂欄位時，Select更新先前的計算選項。

若要重複使用現有的計算自訂欄位：

{{step-1-to-setup}}

1. 在左側面板中，按一下&#x200B;**自訂Forms**，然後按&#x200B;**Forms**。

1. 按一下&#x200B;**新增自訂表格**。

1. 在&#x200B;**新增自訂表單**&#x200B;對話方塊中，選取您要附加自訂表單的物件型別，然後按一下&#x200B;**繼續**。
1. 在熒幕左上方，按一下&#x200B;**欄位程式庫**。

   ![欄位程式庫](assets/field-library.png)

1. 使用搜尋方塊或展開&#x200B;**計算**&#x200B;區段以找出所需的計算欄位，然後拖曳您要顯示在自訂表單中的欄位。

1. （視條件而定）按一下&#x200B;**檢查衝突**&#x200B;以檢閱所有可能受此計算欄位公式影響的物件。

   如果將包含相同計算欄位的兩個或更多表單附加至物件，則所有表單上的公式必須相同。 如果變更可能導致衝突，則不允許編輯公式。

1. （可選）重複上一步驟以新增任何其他欄位。

   >[!NOTE]
   >
   >您最多可以在單一自訂表單中新增500個欄位和Widget。 不過，根據表單的複雜性，當表單上存在超過100個時，可能會發生效能降低。
   >
   >
   >複雜表單的範例包括含有階層式引數的表單、計算的自訂資料欄位，以及單一欄位中的多個值選項。

1. 若要儲存您的變更，請按一下[套用] **&#x200B;**，然後移至其他區段以繼續建立您的表單。

   或

   按一下&#x200B;**儲存並關閉**。

## 新增計算欄位

>[!IMPORTANT]
>
>在建立新的計算自訂欄位之前，請識別要包含的現有欄位，以便確定Workfront中存在計算所需的資料。

{{step-1-to-setup}}

1. 在左側面板中，按一下&#x200B;**自訂Forms**，然後按&#x200B;**Forms**。

1. 按一下&#x200B;**新增自訂表格**。

1. 在&#x200B;**新增自訂表單**&#x200B;對話方塊中，選取您要附加自訂表單的物件型別，然後按一下&#x200B;**繼續**。

1. 在畫面左側，找到&#x200B;**已計算**，並將其拖曳至畫布上的區段。

   ![將欄位拖曳到節](assets/drag-field-to-section.png)

1. 在畫面的右側，設定您新增之自訂欄位型別的可用選項：

   <table style="table-layout:auto"> 
    <col> 
    </col> 
    <col> 
    </col> 
    <tbody> 
     <tr> 
      <td role="rowheader">標籤</td> 
      <td>輸入欄位的標籤。 這是使用者使用自訂表單時會看到的內容。 Workfront在報表中參考自動填入的欄位<b>API名稱</b>。</td> 
     </tr> 
     <tr> 
      <td role="rowheader" id="instructions">指示</td> 
      <td> 依預設，您為欄位建立的公式會儲存在此處。 您可以新增文字，以提供有關欄位及其公式的其他資訊。 此功能有兩個優點： 
       <ul> 
      <li><p>提醒您公式是什麼及其運作方式。 如果您打算在多個表單上使用此計算自訂欄位，這會特別實用。</p> </li> 
      <li> <p>當使用者將游標停留在欄位上時，即可看到工具提示。 您可以在此處新增任何您希望他們在工具提示中看到的文字。</p> <p>如果您不希望他們在工具提示中看到公式（這可能會導致他們困惑），您可以隱藏它。</li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">格式</td> 
      <td> <p>您希望儲存並顯示欄位結果的格式。</p> <p>如果欄位將用於數學計算，請一律使用<strong>數字</strong>或<strong>貨幣</strong>格式。 當您選取<strong>數字</strong>或<strong>貨幣</strong>時，系統會自動截斷以0開頭的數字。</p> 
      <p><b>重要</b>：在選擇格式之前，請考慮新欄位的正確格式。 儲存自訂表單後無法編輯格式欄位。 選擇錯誤的格式可能會影響未來的計算，以及報告和清單分組中的彙總值。</p>
      <p><strong>注意</strong>：使用<strong>貨幣</strong>格式的計算欄位不應該包含引號。 （例如，使用800.00而非「800.00」。） 使用引號可能會由於貨幣型別的語言格式細微差別而造成非預期的後果。</p></td>
     </tr>
     <tr>
      <td>加入最愛</td>
      <td><span class="preview">Select此選項可讓欄位在清單和報表中建立篩選器、檢視和群組時，顯示為建議欄位，並在表單設計器的欄位資料庫頂端顯示。</span></td>
     </tr>
     <tr>
      <td>作用中</td>
      <td><p>此選項預設為開啟。<p><p>將欄位設為「非使用中」時，該欄位會從報表、篩選器和檢視中排除，並且無法再用於自訂表單欄位程式庫。</p></td>
     </tr>
     <tr>
      <td>自動許可</td>
      <td><p>開啟此選項可允許財務許可權自動來自公式中使用的欄位。 許可權定義會顯示在下方的「財務許可權型別」欄位中。</p><p>公式中所有欄位都需要存取權。 例如，如果計算欄位使用兩個欄位，一個具有計費許可權，一個具有成本許可權，使用者必須擁有檢視兩者的許可權才能檢視計算值。</p></td>
     </tr>
     <tr>
      <td>財務權限類型</td>
      <td><p>當自動許可權欄位關閉時，您可以選取使用者在檢視或編輯此自訂欄位之前必須擁有的財務許可權型別。 計算欄位允許任何格式。 公式中使用的欄位會決定此欄位是否有效。 如果許可權欄位為空，則公式中的欄位不支援財務許可權。</p>
      <ul>
      <li><p><strong>不需要許可權：</strong>所有使用者都可以看到此欄位</p></li>
      <li><p><strong>一般：</strong>使用者必須具有編輯或檢視一般財務的許可權</p></li>
      <li><p><strong>帳單：</strong>使用者必須擁有編輯或檢視收費率的許可權</p></li>
      <li><p><strong>成本：</strong>使用者必須擁有編輯或檢視成本費率的許可權</p></li>
      </ul>
      <p>如需詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/restrict-access-to-financial-data.md">限制存取自訂欄位中的財務資料</a>。</p>
      </td>
     </tr>
    </tbody> 
   </table>

1. 在&#x200B;**計算**&#x200B;方塊中，開始建立計算：
   1. 按一下&#x200B;**最大化**&#x200B;以開啟計算編輯器並建置您的計算。
      計算通常以運算式開始，後面接著括弧，其中包含當自訂表單附加至物件時要參考的欄位。

      每個欄位都必須以大括弧括住。 當您開始輸入欄位名稱時，系統會提供建議，您可以選取一個來將其插入計算。

      +++ **展開以檢視計算自訂欄位中所需的語法**

      每個欄位都必須使用以下說明的語法，並在每個欄位名稱兩側加上大括弧。 當您開始輸入欄位名稱時，系統會提供建議，您可以選取一個來將其插入計算。 如果您在計算中輸入的資料不正確，警告訊息會警告您。 除非編輯計算以包含有效欄位和有效的計算運算式，否則無法儲存表單。

      >[!NOTE]
      >
      >目前，只有在您開始輸入要在自訂表單將附加到的物件上參考的欄位名稱時，系統才會提出建議。 不建議使用父物件中的欄位。

      **以大括弧括住欄位名稱**

      * 如果您希望計算參照內建欄位，欄位名稱必須用大括弧括住。

        例如︰`{actualRevenue}`

        欄位名稱會區分大小寫，且在計算中必須如期顯示於Workfront系統中。

        導覽至[Workfront API Explorer](https://developer.adobe.com/workfront/api-explorer/)，以識別可在計算中使用的欄位名稱。

      * 如果您希望計算參照自訂欄位，欄位名稱必須用大括弧括住，並在括弧內以`DE:`括住。

        例如︰`{DE:Profit}`

        系統列出您在輸入`DE:`時可以選擇的所有自訂欄位。

        * 如果您希望運算式參考在自訂表單附加至物件時，會從&#x200B;*parent*&#x200B;物件提取資料的欄位，則必須在欄位名稱前面加上父物件的物件型別，且必須用大括弧括住。

        例如，如果自訂表單設定為與任務搭配使用，而您想要欄位在表單附加至任務時計算父系物件的實際收入，則您需要將`Project`表示為該欄位的物件型別：

        `{project}.{actualRevenue}`

        或者，如果是自訂欄位：

        `{project}.{DE:profit}`

        **以句點分隔專案**

        當您在計算的自訂欄位中參考相關物件時，必須使用句點分隔物件名稱和屬性。

        例如，在任務型別自訂表單中，若要在計算的自訂欄位中顯示Portfolio擁有者的名稱，您可以輸入下列內容：

        `{project}.{porfolio}.{owner}`

        這會決定下列專案：從自訂表單（任務）的物件中，您可以存取與任務（專案）相關的下一個物件。 從那裡，您可以存取專案的下一個相關物件（投資組合），然後參照為投資組合物件（所有者）定義的欄位

        **參照自訂欄位的名稱語法**

        當您在計算的自訂欄位中參考另一個自訂欄位時，您需要輸入顯示在Workfront使用者介面中的欄位名稱。

        例如，若要參照在標示為Executive supporter的自訂欄位中選取的選項，您可以輸入以下內容：

        `{DE:Executive sponsor}`

        >[!NOTE]
        >
        >內部查閱欄位的語法與其他型別的欄位語法有些不同，因為您需要在結尾新增`:name`。
        >
        >例如，若要在名為「高階主管支援人」的自訂內部查詢欄位中參照選取的選項，您可以輸入：
        >
        >`{DE:Executive sponsor}.{name}`
        >
        >對於使用預先輸入欄位的相同範例，您應輸入：
        >
        >`{DE:Executive sponsor:name}`


        **多物件自訂表單中的已計算自訂欄位**

        在多物件自訂表單中，選取的物件型別必須與表單的計算自訂欄位中參考的至少一個欄位相容。 與物件不相容的欄位會在表單上顯示N/A。

        為確保計算欄位顯示所有物件型別的正確結果，您必須使用`$$OBJCODE`來定義每個物件型別的計算。

        >[!INFO]
        >
        >**範例：**
        >
        >在設定為處理專案、任務和問題的自訂表單中，您可以使用以下公式來顯示物件型別：
        >
        >`IF($$OBJCODE="PROJ","This is a project",IF($$OBJCODE="TASK","This is a task","This is an issue"))`
        >
        >在專案上，欄位將顯示「這是專案」，在任務上將顯示「這是任務」，並且在問題上將顯示「這是問題」。


        >[!INFO]
        >
        >**範例：**&#x200B;雖然專案中沒有「指派至：名稱」欄位，但有一個內建的「擁有者」欄位（除非有人手動變更此欄位，否則會自動填入建立專案者的名稱）。
        >
        >因此，在自訂負責欄位中，當自訂表單附加到專案時，您可以使用如下所示`$$OBJCODE`來參考「所有者」欄位，而當表單附加到任務時，使用「指派至：名稱」欄位：
        >
        >`IF($$OBJCODE="PROJ",{owner}.{name},{assignedTo}.{name})`

        如需`$$OBJCODE,`等變數的詳細資訊，請參閱[萬用字元篩選變數概觀](/help/quicksilver/reports-and-dashboards/reports/reporting-elements/understand-wildcard-filter-variables.md)。

        **已計算自訂欄位的自動更新**

        當發生下列情況時，會自動重新計算物件上的已計算自訂欄位：

        * 物件上的某些專案會變更，例如每日時間表計算。
        * 有人編輯物件上計算自訂欄位參考的另一個欄位。
        * 計算的運算式是空的，而欄位包含一個值 — 這會將值設定為null。

          >[!NOTE]
          >
          ><div>在附加到物件的自訂表單中，計算自訂欄位中的日期和時間陳述式會由世界協調時間(UTC)計算和儲存，而不是由針對您的組織執行個體和您的使用者設定檔設定的時區設定計算和儲存。 自訂表單中的計算是根據每位使用者的個別時區產生。</div>

        +++

   1. 按一下大型文字方塊，然後按一下&#x200B;**運算式**&#x200B;和&#x200B;**欄位**，這些欄位可用來新增至您的計算。

      展開&#x200B;**欄位**&#x200B;下的物件名稱，檢視該物件可用的所有欄位。 清單限製為200個專案。 如果您知道欄位名稱，則可以搜尋它。

      您也可以開始在大型文字方塊中輸入運算式或欄位，然後在顯示時選取該運算式或欄位。 每個專案在欄位中顯示為「F」，在運算式中顯示為「E」。

      <span class="preview">若要插入可重複使用的運算式，請在&#x200B;**公式常數**&#x200B;區段中選取公式常數。 如需詳細資訊，請參閱[建立並使用公式常數](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

      如果您鍵入左括弧，則會自動新增右括弧。

      +++ **展開以檢視有用的提示**

      >[!TIP]
      >
      >您可以執行下列任一項作業，以取得計算的協助：
      > 
      >* 將滑鼠指標暫留在計算中的運算式上，即可檢視說明和如何使用的範例。 <!--and a **Learn More** link to more information in the article [Overview of calculated data expressions](/help/quicksilver/reports-and-dashboards/reports/calc-cstm-data-reports/calculated-data-expressions.md).-->
      >  ![運算式說明文字](assets/hover-expression-help-text.png)
      >* 使用顏色編碼來識別您新增的元件。 運算式會以藍色顯示，而欄位則會以綠色顯示。
      >  欄位運算式的![色彩](assets/colors-fields-expressions.png)
      >* 尋找計算錯誤（以紅色加底線）。 您可以將滑鼠停留在醒目提示的錯誤上，以顯示其原因的簡短說明。
      >  ![錯誤說明](assets/error-help.png)
      >* 在計算下方的區域中，預覽現有Workfront物件的結果。
      >  ![預覽計算](assets/preview-calc.png)
      >* 使用左邊顯示的行號在長計算中參考運算式。

      +++

   1. 當您完成計算自訂欄位的計算時，請按一下&#x200B;**最小化**。

   1. （可選）使用下列任一選項來進一步設定您的計算自訂欄位：

      <table style="table-layout:auto">
   <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">新增邏輯</td> 
      <td>您可以新增顯示邏輯，以根據使用者在填寫表單時於前置的多重選擇欄位（下拉式清單、核取方塊或選項按鈕）中進行的至少一個選擇，決定是否要顯示計算欄位。 如需詳細資訊，請參閱<a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md">新增邏輯規則至自訂表單和欄位</a>。 <p>唯有在表單的計算自訂欄位前面至少有一個核取方塊、選項按鈕或下拉欄位時，才能使用此選項。 </p> <p>跳過邏輯和其他邏輯型別不適用於已計算的自訂欄位。</p> <p><b>注意：</b>顯示邏輯隱藏的自訂欄位會保留其值，而且仍包含在CONCAT等運算式中。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">更新先前的計算</td> 
      <td>當您編輯現有的計算自訂欄位時，可以選取此選項，以在儲存自訂表單時觸發計算中的更新。 當您儲存自訂表單時，只會發生一次。 執行此操作後，選項會回到其停用狀態。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">在指示中顯示公式</td> 
      <td>如果您希望填寫自訂表單的使用者將游標停留在欄位上時檢視欄位公式，請將此選項保持啟用。 如需詳細資訊，請參閱此表格前面關於<a href="#instructions" class="MCXref xref">指示</a>的資訊。</td> 
     </tr> 
    </tbody> 
   </table>

1. 若要儲存您的變更，請按一下[套用] **&#x200B;**，然後移至其他區段以繼續建立您的表單。

   或

   按一下&#x200B;**儲存並關閉**。
