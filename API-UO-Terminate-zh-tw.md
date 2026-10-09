# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求緊急停止程序 Basic。如果不帶參數，則選擇最後一個正在運行的尚未停止的過程。使用名稱停止所有使用該名稱的運作； harvest.sc::Main 形式的精確鍵從檔案中選擇特定流程。為了一般停止所有腳本，提供了單獨的 UO.TerminateAll()。

## 完整語法

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## 參數

- `subrutineName` — 可選字串：正在運行的過程的名稱，例如Harvest；或目錄中的確切密鑰，例如 harvest.sc::Main。大小寫並不重要。 "all" 表示停止所有人，相當於 UO.TerminateAll()。空字串與無參數一樣，選擇最後運行的過程。未知的非空名稱不會阻止任何事情。

## 傳回值

Unit：此指令不傳回數字，也不等待工作執行緒完成。她立即​​要求取消。執行在下一次取消檢查時停止；暫停、斷點和內建等待會中斷。取消之前已分派的伺服器操作不會回滾。

## 行為

- UO.Terminate() 會依照運作順序選擇流程，而不是依照名稱、編輯器行、上次操作時間或顯示順序。暫停的過程也被視為正在運行。
- 選擇單獨運行。對嵌套 SUB/FUNCTION 的正常呼叫在同一運行中工作；當停止時，它的整個呼叫鏈都會終止。該指令不會終止 Windows 用戶端或進程。
- 屬於本次運行的本地目標被清除，剩餘的自動路徑被取消。運動取消是在遊戲線程上進行的；如果該路線已被其他跑步或用戶替​​換，則前所有者不會停止該路線。發送到伺服器的步驟不會被撤回。
- 如果您建立新的 SUB StopLast() 並從中呼叫 UO.Terminate()，則 StopLast 本身可能是最後一次執行。對於遊戲熱鍵，請使用巨集操作「Basic Command」和文字 UO.Terminate()：直接處理此類調用，無需執行其他過程。
- 若要綁定，請開啟設定→宏，建立宏，選擇操作 Basic Command，輸入指令，指派鍵盤快速鍵並儲存。對於具體過程，請輸入 UO.Terminate("Harvest")。
- 當啟用一次同時啟動的設定時，該命令仍然可用。取消的過程僅在其工作線程被清除後才釋放空間；在此之前，新的發布會被跳過。
- 按名稱停止也會取消對應的掛起啟動。已完成的程序不會改變。客戶端報告狀態中沒有合適的啟動。對不支援取消的第三方本機插件的卡住呼叫無法透過強制終止執行緒來安全地中斷。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Terminate

請求緊急停止程序 Basic。如果不帶參數，則選擇最後一個正在運行的尚未停止的過程。使用名稱停止所有使用該名稱的運作； harvest.sc::Main 形式的精確鍵從檔案中選擇特定流程。為了一般停止所有腳本，提供了單獨的 UO.TerminateAll()。

報名表：
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate() 會依照運作順序選擇流程，而不是依照名稱、編輯器行、上次操作時間或顯示順序。暫停的過程也被視為正在運行。

測試片段C#：
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Terminate`.

#### 2. Terminate

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇單獨運行。對嵌套 SUB/FUNCTION 的正常呼叫在同一運行中工作；當停止時，它的整個呼叫鏈都會終止。該指令不會終止 Windows 用戶端或進程。

測試片段C#：
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Terminate`.

#### 3. Terminate

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

屬於本次運行的本地目標被清除，剩餘的自動路徑被取消。運動取消是在遊戲線程上進行的；如果該路線已被其他跑步或用戶替​​換，則前所有者不會停止該路線。發送到伺服器的步驟不會被撤回。

測試片段C#：
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Terminate`.

Unit：此指令不傳回數字，也不等待工作執行緒完成。她立即​​要求取消。執行在下一次取消檢查時停止；暫停、斷點和內建等待會中斷。取消之前已分派的伺服器操作不會回滾。


## 範例

### 最後運行程序的熱鍵

```text
UO.Terminate()
```

**參數與執行說明:**

- 沒有參數：使用空括號。將此行貼上到巨集操作 Basic Command 中，然後指派一個鍵。
- 若先啟動Harvest，再啟動Heal，第一次按下將取消Heal。下次按可以取消Harvest。再次按下不會恢復停止的運轉。
- 此範例是巨集的命令文字。如果需要停止先前執行的腳本，請勿將其包裝在單獨的 SUB StopLast() 中。

### 按名停止收穫，留下其他程序

```vb
# 按名停止收穫，留下其他程序
#
# 請求緊急停止程序 Basic。不帶參數，選擇最後一個運行的
# 尚未停止的程序。使用名稱停止所有使用該名稱的運作；
# harvest.sc::Main 形式的精確鍵從檔案中選擇特定流程。完全停止
# 所有腳本都有一個單獨的 UO.TerminateAll()。
#
# Unit：此指令不傳回數字，也不等待工作執行緒完成。她立即
# 要求取消。執行在下次取消檢查時停止；停頓、點
# 停止並且內建等待被中斷。取消之前已提交的伺服器操作不會
# 回滾。

# 唯一的參數subrutineName接收值procedureName，即字串Harvest。
# 所有同時運行的名為 Harvest 的程式都會收到取消，包括來自不同的程式
# 文件。具有不同名稱的流程（例如 Heal）將繼續運作。
# Print 表示取消請求已傳送，而不是確認所有執行緒已完成。這個
# 服務 SUB 必須能夠啟動；啟用並行禁止時
# 程式中，直接在指令巨集中使用相同的UO.Terminate("Harvest")。

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**參數與執行說明:**

- 唯一的參數subrutineName接收值procedureName，即字串Harvest。
- 所有同時執行的名為 Harvest 的程式都會收到取消，包括來自不同檔案的取消。具有不同名稱的過程（例如 Heal）將繼續運作。
- Print 表示取消請求已傳送，而不是確認所有執行緒已完成。此實用程式 SUB 必須能夠啟動；當禁止並行程式有效時，直接在命令巨集中使用相同的UO.Terminate("Harvest")。

### 僅從特定檔案中選擇 Main

```vb
# 僅從特定檔案中選擇 Main
#
# 請求緊急停止程序 Basic。不帶參數，選擇最後一個運行的
# 尚未停止的程序。使用名稱停止所有使用該名稱的運作；
# harvest.sc::Main 形式的精確鍵從檔案中選擇特定流程。完全停止
# 所有腳本都有一個單獨的 UO.TerminateAll()。
#
# Unit：此指令不傳回數字，也不等待工作執行緒完成。她立即
# 要求取消。執行在下次取消檢查時停止；停頓、點
# 停止並且內建等待被中斷。取消之前已提交的伺服器操作不會
# 回滾。

# 參數subrutineName取得完整金鑰harvest.sc::Main：相對於Autoload的檔名，
# 兩個冒號和流程名稱。
# 將範例密鑰替換為您的流程的確切密鑰。對於第二個同名廣告
# 該目錄可能包含後綴#2。
# 該鍵與 heal.sc::Main 不匹配：另一個檔案仍在運行。如果沒有找到鑰匙，
# 沒有選擇隨機過程。

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**參數與執行說明:**

- subrutineName 參數接收完整金鑰 harvest.sc::Main：相對於 Autoload 的檔案名稱、兩個冒號和流程名稱。
- 將範例密鑰替換為您的流程的確切密鑰。對於同名的第二個廣告，該目錄可能包含後綴#2。
- 該鍵與 heal.sc::Main 不匹配：另一個檔案仍在運行。如果未找到密鑰，則不選擇隨機過程。

### 透過 Exec 相容控制台形式

```vb
# 透過 Exec 相容控制台形式
#
# 請求緊急停止程序 Basic。不帶參數，選擇最後一個運行的
# 尚未停止的程序。使用名稱停止所有使用該名稱的運作；
# harvest.sc::Main 形式的精確鍵從檔案中選擇特定流程。完全停止
# 所有腳本都有一個單獨的 UO.TerminateAll()。
#
# Unit：此指令不傳回數字，也不等待工作執行緒完成。她立即
# 要求取消。執行在下次取消檢查時停止；停頓、點
# 停止並且內建等待被中斷。取消之前已提交的伺服器操作不會
# 回滾。

# UO.Exec 接收一個字串參數 command。 terminate 行裡面是一個指令，而 Harvest
# — 它唯一帶有過程名稱的參數。
# 這與 UO.Terminate("Harvest") 相同的停止請求。在遊戲中與標準聊天
# 前綴是，terminate Harvest。
# 不要添加檔案名稱而不是沒有 ::; 的過程名稱。分隔符號。用於精確選擇
# 使用前面範例的形式。

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**參數與執行說明:**

- UO.Exec 接收一個字串參數 command。 terminate 行內是一個指令，Harvest 是其唯一帶有過程名稱的參數。
- 這與 UO.Terminate("Harvest") 相同的停止請求。在遊戲聊天中，標準前綴是，terminate Harvest。
- 不要添加檔案名稱而不是沒有 ::; 的過程名稱。分隔符號。為了精確選擇，請使用上一個範例的形式。

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
