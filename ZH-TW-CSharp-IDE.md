[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

Monaco 編輯器在 Eclipse Theia shell 中運作。 Roslyn 提供編譯檢查、目前程式碼片段替換提示、懸停類型資訊、跳到定義、檔案結構和重載簽章。

## 建立、開啟和儲存

|格式|如何使用 |
| --- | --- |
| `.csx` | C#-當前遊戲場景。 `UO`、`Args`、`Cancellation`、`WaitAsync` 和 `Checkpoint` 可用。 |
| `.cs` |一個典型的完整 C# 程序，具有命名空間和類別：`ICSharpScript`、`Main` 或頂級運算符。 |
| `.csproj` |專案 SDK 與 `NuGet`、`ProjectReference` 和正常建置/運作。 |
| `.sln`、`.slnx` |工作區文字檔：開啟與儲存。它們不是要運行的獨立腳本。 |
| `.dll` | 具有可執行指令碼進入點的受控組件可作為成品執行。沒有進入點的程式庫使用 Reference/HintPath 或 #r 引用。Compile 後也要一起攜帶 .dll.csharp.json 與相依項目。 |
| `.cse` | 受保護指令碼：Run 不需要密碼；建立保護與透過 Decrypt 還原原始碼時需要密碼。 |
|其他文字格式 |使用原始副檔名建立、開啟和儲存，而無需強制將其重新命名為`.csx`。 |
|二進位格式 |可用檢視或相關應用程式。不要將二進位資料解碼或儲存為C#-文字。 |

## 使用腳本

- 建立所選格式的文件或開啟現有文件。
- `Validate` 顯示編譯錯誤。
- `Run` 在目前會話中執行受支援的腳本或專案。
- `Pause`/`Resume`控制目前執行； `Stop` 請求取消。
- `UO.`之後的工具提示顯示遊戲方法，在變數之後 - 其C#類型的成員。懸停時，可以看到有關類型和簽名的信息；轉到定義將打開相應的代碼位置。

## 透過原始碼行進行調試

對於`.csx`和常規`.cs`，可以在第一個可執行行、當前檔案和行處停止、斷點、`Pause`/`Continue`、轉到下一行（`Step`）和取消（`Stop`）。

暫停與停止會在原始碼檢查點生效。第三方程式庫的阻塞呼叫需要自行支援取消。`Step` 前進至下一個已插入觀察程式碼的原始碼行；任意的 `StepInto`／`StepOut` 仍需受控偵錯工具。

## 所選執行個體的變數快照

`Locals` 與 C# 原始碼欄位、常數顯示執行中的觀察程式碼在檢查點記錄的快照。請選取實際執行個體及其原始碼框架：即使其他腳本同時執行，數值也只屬於該執行個體。暫停時快照保持穩定；執行結束後保留最後擷取的數值。

預覽使用複製的資料，不會呼叫使用者自訂 getter、列舉器、`ToString` 或任意運算式。這些是原始碼框架，而非完整 CLR 堆疊。指標、`ref`、ref-like 與未擷取的數值會標示為無法使用。`Watch` 只讀取所選 C# 作用域內已擷取的識別名稱；不會計算 `count + 1` 等運算式或呼叫方法。

完整的 `inspection.csx` 範例：啟動 Debug，並在 `UO.Print` 設定中斷點。檢視 `count`、`state` 與 `limit`；在 `Watch` 輸入已擷取的名稱，例如 `count`。

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## 本次啟動嘗試的錯誤

已載入腳本的錯誤會在結束及編輯後保留，直到下一次啟動嘗試。新的嘗試只清除該擁有者檔案先前的錯誤，並顯示本次錯誤；成功執行後該清單為空。對專案而言，啟動的 `.csproj` 擁有診斷，即使錯誤位於其他原始碼檔案。卸載會清除該擁有者的錯誤；其他腳本的錯誤仍保留。舊執行或舊驗證延遲傳回的結果會被捨棄。從未啟動的文件仍使用編輯器的一般即時驗證。

編輯器檔案和自動運行集是分開管理的。若要在下次啟動管理器設定檔時執行，請將支援的腳本儲存在此設定檔的腳本集中。

[程式結構](ZH-TW-CSharp-Structure) · [說明書C#](ZH-TW-CSharp-Language-Manual) ​​· [完整參考C#](ZH-TW-CSharp-Complete-Reference) · [遊戲指令](ZH-TW-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
一般 `.cs` 或 `.csproj` 程式碼以 `Main` 或最上層陳述式為優先，即使組件也包含 `ICSharpScript`。若沒有可執行的進入點，必須提供一個公開、非抽象且有公開無參數建構函式的 `ICSharpScript` 類別。一般程式碼透過傳入的內容或 `CSharpScriptContext.Current` 存取遊戲 API，不會自動取得未宣告的全域 `UO` 變數。
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [C# 編譯與反編譯](ZH-TW-CSharp-Compile-and-Decompile)
- [受保護的 C# 腳本與密碼](ZH-TW-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client 和 Full_Client 都支援 C# 腳本及 AutoLoad，並與 Manager 共用遊戲工作階段。關閉並重新開啟遊戲視窗後，連線和執行中的腳本仍會保留。內建 C# Scripts IDE 位於 Full_Client。一般 Client 可透過 Manager 和 Macros 管理腳本，並在 Bad Newbie 中啟用或停用 C# 與 AutoLoad。


[Info / Hide / Mount / Global](ZH-TW-Information-and-Shared-Globals)

[指令模式與離線 IDE](ZH-TW-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

在 Manager 中，角色表格下方的「腳本」分頁可開啟偵錯。面板顯示實際執行的原生 UO 指令、參數、結果及錯誤；選取一列可查看參數。開啟面板即可開始觀察，不必重新啟動腳本。直接由 C# 處理的操作（包括 UO.Wait）可能不會列入。腳本輸出另行顯示。

<!-- CSHARP-ENTRY-SELECTION -->
## Main 與選取的檔案

在 .csx 中直接撰寫指令。執行清單中的 Main 代表主要執行。一般 .cs 支援最上層陳述式、static Main 或 ICSharpScript。Start、Pause、Stop 作用於選取的檔案與執行；已載入但尚未啟動的檔案無法暫停或停止。


<!-- CSHARP-COMPILER-SAFETY -->
## 有效的 C# 程式碼優先於變數檢視

C# 規則以使用者的原始程式碼為準。真正的編譯器錯誤保留原始檔案、行與欄位置；產生的檢視程式碼不得讓有效程式碼出現錯誤。

區域常數只會在宣告之後、目前範圍允許讀取時加入快照。無法取得的值會略過，之後的檢查點可能再顯示。欄位常數仍遵循一般 C# 規則。

若變數檢視與某種語法不相容，會在不讀取變數值的情況下重新編譯。能正確插入的執行控制檢查點仍會保留。最後的備援方式直接使用未經產生式轉換的原始 C#；此模式沒有 C# 區域變數或欄位的快照，也沒有供 `Pause`/`Step` 使用的原始碼檢查點。`UO.SetGlobal`/`UO.GetGlobal` 的共用儲存區不受區域變數檢視影響。

以下完整的 `.csx` 範例輸出 `5`。偵錯器不會在區域常數 `limit` 宣告之前讀取它。

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## 大型檔案與值檢視

`.cs` 與 `.csproj` 仍是一般完整的 C#。如果重複的變數快照會過度擴大產生的程式碼，只會省略可選的值擷取。此輕量模式保留執行檢查點、中斷點及 Pause/Step/Stop，不限制原始碼長度、語法或執行。區域變數與欄位可能無法顯示，也不會以先前執行的值代替。透過 `UO.SetGlobal`/`UO.GetGlobal` 使用的共用 UO 值獨立運作，仍可使用。

## 閱讀錯誤資訊

Problems、編輯器提示與詳細訊息保留真正的錯誤碼、原始訊息、檔案、行與欄。原因、可確定的預期項目及範例使用所選語言。只有具備相符的原始碼快照時才顯示語彙單元；目前編輯器中的行可能已與檢查時不同。範例用來說明錯誤類別，並非保證有效的自動修正。原生錯誤保留其來源；訊息提到 `CSxxxx` 並不會使它變成編譯器錯誤。

## 明確開啟的腳本

明確載入的子資料夾檔案，在重新整理目錄後仍保留可執行的 Main 入口。工作區索引本身不會載入或執行其他文件。重新整理目錄並非卸載命令。

## 兩項獨立的程序設定

這些 API 選項屬於腳本的執行內容。介面上的三個核取方塊有獨立的 [AutoLoad 啟動規則](ZH-TW-AutoLoad-and-Macros#autoload-launch-rules)。

管理器檢查新的程序啟動請求。true 會在其他程序執行、暫停或停止中時拒絕准入，不會結束已存在的執行。

同一檔案的受控程序使用可取消的准入佇列。等待不阻塞遊戲執行緒。一般直接呼叫 C# 方法仍保持原本語意。

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

GUI 的 C# IDE 核取方塊只控制編輯器，不控制引擎執行。Manager 中明確的工作階段模組權限為另一項控制。

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## 獨立的 C# 語言範例

本機 Client 與 Full_Client 原始碼專案在 `Project_Client/tests/CSharpLanguageSemantics/Scripts` 及 `Project_Full/tests/CSharpLanguageSemantics/Scripts` 中包含 22 個可閱讀的獨立程式。預期結果記於 `language-cases.json`。矩陣共有 88 種情況：原始碼或序列化的已編譯形式，各自搭配開啟及關閉觀察。這是具體語言範例，並不表示已驗證所有可能的程式或整個 .NET API。

<!-- CSHARP-CANCELLATION-CLEANUP -->
## CLR 取消處理常式

直接呼叫標準 CancellationToken.Register 或 UnsafeRegister 時，區塊與運算式 callback、方法群組及 delegate 變數都會保留 cleanup。其他一般指令碼流程仍遵守 Stop。

透過註冊器 delegate、dynamic、反射、第三方程式庫或運算式樹狀結構進行的間接註冊不會自動改寫。可依第二個完整範例，明確以 ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup 包裝 callback。這是 cleanup API，不是另一套語言語法。

Stop 之後，UO 遊戲指令仍受阻擋。CLR cleanup 可以完成資源釋放。CancelAsync 不會等待 async void callback 完成；其後續執行是獨立的 CLR 工作。

直接註冊；取消時會在程式旁建立 cleanup-direct.log。

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

間接呼叫註冊器時使用的明確包裝；cleanup-indirect.log 同樣儲存在程式旁。

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## 執行狀態與遊戲設定

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

GUI 的 C# IDE 核取方塊只控制編輯器，不控制引擎執行。Manager 中明確的工作階段模組權限為另一項控制。

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

[遊戲工作階段與重新連線](ZH-TW-Sessions-and-Reconnect) · [錯誤編號與解決方式](ZH-TW-Errors)
