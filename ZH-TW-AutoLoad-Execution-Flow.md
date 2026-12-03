# AutoLoad 與一般 C# 指令碼的啟動流程

Manager 與 Full Client 在各角色的工作階段執行 C# 指令碼。以下是選擇 AutoLoad、準備檔案與執行命令時使用的內部方法。接受要求表示可以開始處理，處理完成後才會回傳結果。

| 內部方法 | 用途 | 輸入 | 輸出 | 呼叫的方法 |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | 收集 AutoLoad 控制項的狀態。 | 角色設定檔及目前的 AutoLoad 動作。 | 檔案清單、選取路徑、狀態、訊息和動作編號。 | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | 選擇現有 AutoLoad 檔案並儲存設定檔變更。 | 檔名及是否允許選用預設檔案。 | 接受選擇時回傳 true，再次選取同一檔案亦然。 | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | 要求載入、重新載入或卸載。 | 動作、啟動標記及選用的完成回呼。 | 是否接受要求。完成回呼會收到結果與訊息。 | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | 讀取已儲存程式碼，或重複使用已驗證檔案版本的文字。 | 完整路徑與取消權杖。 | 原始碼文字，以及檔案系統支援時的版本標記。 | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | 尋找程序、驗證相依項目並準備啟動。 | 程式碼、路徑、工作階段資料及選用的程序名稱。 | 找到的程序，以及可取得時的可重複使用啟動快照。 | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | 讀取或編輯後更新一般指令碼的程序。 | 路徑、選用的編輯器文字和要求編號。 | 更新後的程序或讀取錯誤。 | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | 解析聊天命令。明確呼叫 `UO.Method(...)` 時會略過在所選 AutoLoad 檔案中搜尋。 | 命令文字及選用的啟動要求。 | 命令是否已接受或處理。 | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | 將準備工作與目前的 AutoLoad 選擇連結。 | 動作編號、工作階段權杖及選用的父層權杖。 | 與所提供權杖連結的取消來源。 | `CancellationTokenSource.CreateLinkedTokenSource` |

若已儲存檔案的識別資訊或變更時間不同，就會重新讀取檔案。相依項目會另外驗證。切換 AutoLoad 時會取消過時的準備工作，已執行的指令碼仍使用原本的程式碼。主動卸載或重新載入 AutoLoad 會停止所選檔案的程序。

[AutoLoad 啟動規則](ZH-TW-AutoLoad-and-Macros#autoload-launch-rules) · [引擎命令執行流程](ZH-TW-Runtime-Call-Flow)
