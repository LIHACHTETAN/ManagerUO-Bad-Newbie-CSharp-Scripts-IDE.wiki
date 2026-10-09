# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求緊急停止該客戶端的所有活動 Basic 腳本：單一流程、常規腳本、Autoload 和內建範例。取消掛起的過程，包括那些等待準備文件並重新啟動偵錯器的過程，以便它們在停止後不會運行。

## 完整語法

```text
UO.TerminateAll() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit：沒有結果。該命令請求取消所有當前運行，並將控制權傳回給呼叫程式碼（如果它本身尚未取消）。觸發取消檢查後，工作執行緒將被清理。

## 行為

- 確切的語法是 UO.TerminateAll()，名稱內沒有空格，也沒有參數。支援 UO.Terminate("all") 作為相容的替代條目。
- 停止運行過程、手動暫停和斷點過程、內建等待以及註冊的延遲運行。沒有工作時回電是安全的。
- 刪除本地景點和自動路線會考慮到它們的所有者。已停止腳本的剩餘路線在遊戲線程上被取消；用戶替換它的新路線將被保存。已發送的動議包不會被取消。
- 如果您從正在執行的 SUB 呼叫命令，則該 SUB 也會被取消：不應執行 TerminateAll() 之後的行。共享客戶端及其網路連線繼續運作。
- 用於同時啟動的複選框不會阻止該命令。若要防止緊急鍵依賴另一個 SUB 的啟動，請使用帶有文字 UO.TerminateAll() 的巨集操作 Basic Command。
- 該指令適用於該客戶端的Basic腳本。它不會關閉 Bad Newbie 中的各個 AutoLoot/AutoBuy/AutoSell 服務，也不會影響任何其他正在運行的用戶端。
- 取消不會回滾已傳送到伺服器的操作。不支援取消的第三方本機外掛程式碼無法與串流一起安全銷毀。允許命令執行後新的明確啟動；當啟用該複選框時，它們會等待空間釋放，因為嘗試會被跳過，而不是排隊直到清理完成。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TerminateAll

請求緊急停止該客戶端的所有活動 Basic 腳本：單一流程、常規腳本、Autoload 和內建範例。取消掛起的過程，包括那些等待準備文件並重新啟動偵錯器的過程，以便它們在停止後不會運行。

報名表：
```text
UO.TerminateAll() -> Unit
```

確切的語法是 UO.TerminateAll()，名稱內沒有空格，也沒有參數。支援 UO.Terminate("all") 作為相容的替代條目。

測試片段C#：
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TerminateAll`.

#### 2. Terminate

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

停止運行過程、手動暫停和斷點過程、內建等待以及註冊的延遲運行。沒有工作時回電是安全的。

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

Unit：沒有結果。該命令請求取消所有當前運行，並將控制權傳回給呼叫程式碼（如果它本身尚未取消）。觸發取消檢查後，工作執行緒將被清理。


## 範例

### 分配通用緊急鑰匙

```text
UO.TerminateAll()
```

**參數與執行說明:**

- 沒有參數。使用操作 Basic Command 將行貼到巨集中，指派方便的鍵盤快速鍵並儲存。
- 點擊它會將取消直接發送到所有腳本。不會建立額外的 SUB，因此停用並發過程不會幹擾停止。
- 聊天中可以使用相同的指令：,terminateall，帶有標準前綴逗號。

### 停止所有腳本檢查工作腳本內部

```vb
# 停止所有腳本檢查工作腳本內部
#
# 請求緊急停止該客戶端的所有活動 Basic 腳本：個人
# 程式、常規腳本、Autoload 和內建範例。取消待發布的項目
# 例程，包括那些等待準備文件並重新啟動偵錯器的例程，這樣它們就不會
# 停止後開始。
#
# Unit：沒有結果。該命令請求取消所有目前運行並返回控制權
# 到呼叫程式碼，除非它本身已被取消。工作執行緒在之後被清理
# 觸發他們的取消檢查。

SUB Main()
    # TerminateAll沒有參數。條件 UO.Dead() 在下一個之前檢查角色的死亡
    # 迭代。
    # 當條件滿足時，目前的Main和Basic的剩餘運作都被取消。留言Print
    # 位於停止之前，因為在此之後該過程的程式碼停止。
    # WAIT(250) 指定本範例中檢查之間的暫停 250 毫秒。停止命令不是
    # 更改正常腳本暫停的持續時間。

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # 這是對您的工作進行一次安全迭代的地方。
        WAIT(250)
    NEXT
END SUB
```

**參數與執行說明:**

- TerminateAll沒有參數。 UO.Dead() 條件在下一次迭代之前檢查角色的死亡。
- 當條件滿足時，目前的Main和Basic的剩餘運作都被取消。訊息 Print 位於停止之前，因為此過程的程式碼在其之後停止。
- WAIT(250) 指定本範例中檢查之間的暫停 250 毫秒。 stop 指令不會更改正常腳本暫停的長度。

### 與all相容形狀

```vb
# 與all相容形狀
#
# 請求緊急停止該客戶端的所有活動 Basic 腳本：個人
# 程式、常規腳本、Autoload 和內建範例。取消待發布的項目
# 例程，包括那些等待準備文件並重新啟動偵錯器的例程，這樣它們就不會
# 停止後開始。
#
# Unit：沒有結果。該命令請求取消所有目前運行並返回控制權
# 到呼叫程式碼，除非它本身已被取消。工作執行緒在之後被清理
# 觸發他們的取消檢查。

# 此替代表示法使用 UO.Terminate 和一個參數 subrutineName="all"。
# 這相當於 UO.TerminateAll()。
# 字串all是一個特殊值，不是需要宣告的過程的名稱。取消
# 和EmergencyStop。
# 對於緊急遊戲鍵，請使用第一個範例中的單行命令：separate
# 過程 EmergencyStop 本身受到並行運行的禁止。

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**參數與執行說明:**

- 此替代表示法使用 UO.Terminate 和一個參數 subrutineName="all"。這相當於 UO.TerminateAll()。
- 字串all是一個特殊值，不是需要宣告的過程的名稱。 EmergencyStop也被取消。
- 對於緊急遊戲鍵，請使用第一個範例中的單行命令：單獨的過程 EmergencyStop 本身受到並行運行的禁止。

### 如果所需物件不可用，則停止常規操作

```vb
# 如果所需物件不可用，則停止常規操作
#
# 請求緊急停止該客戶端的所有活動 Basic 腳本：個人
# 程式、常規腳本、Autoload 和內建範例。取消待發布的項目
# 例程，包括那些等待準備文件並重新啟動偵錯器的例程，這樣它們就不會
# 停止後開始。
#
# Unit：沒有結果。該命令請求取消所有目前運行並返回控制權
# 到呼叫程式碼，除非它本身已被取消。工作執行緒在之後被清理
# 觸發他們的取消檢查。

# GetSerial 保存所需物件的 serial，這裡是它自己的背包。 Exists=0
# 意味著該物件目前對於客戶端來說是未知的。
# 只有當違反所選條件時，才會不帶參數呼叫 TerminateAll。這項政策
# 停止所有程序，而不僅僅是使用這個背包。
# 首先，顯示停止原因。一旦提出取消請求，則當前流程也終止；
# 不能指望下一步行動。

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**參數與執行說明:**

- GetSerial 保存所需物件的 serial，這裡是它自己的背包。 Exists=0 表示該物件目前對於客戶端來說是未知的。
- 只有當違反所選條件時，才會不帶參數呼叫 TerminateAll。該政策停止了所有程序，而不僅僅是對特定背包的操作。
- 首先，顯示停止原因。一旦提出取消請求，則當前流程也終止；不能指望下一步。

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
