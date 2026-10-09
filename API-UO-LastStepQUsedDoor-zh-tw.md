# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用最後一個指令 StepQ 讀取或手動更改開門嘗試的標記。

## 完整語法

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## 參數

- `value` — 可選整數。這個數字與參數一起儲存；如果沒有參數，則執行讀取。

## 傳回值

Integer — 已儲存標記。通常的 StepQ 將其重設為 0，並且當啟用 moveOpenDoor 時，如果偵測到嘗試，則寫入 TryOpenDoorForStep 的結果：1，否則寫入 0。手動表格允許其他數字。這不是 serial 門或對其打開的確認。

## 行為

- 檢查不會從伺服器讀取門狀態。回退呼叫 OpenDoor 不會更改零標記。
- 如果 StepQ 由於連接/耐用性而提前失敗，則尚未執行重置，因此可能會保留先前的值。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

使用最後一個指令 StepQ 讀取或手動變更嘗試開門的標記。

報名表：
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

檢查不會從伺服器讀取門狀態。備份呼叫 OpenDoor 不會更改零標記。

測試片段C#：
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer — 已儲存標記。通常的 StepQ 將其重設為 0，並且當啟用 moveOpenDoor 時，如果偵測到嘗試，則寫入 TryOpenDoorForStep 的結果：1，否則寫入 0。手動表格允許其他數字。這不是 serial 門或對其打開的確認。


## 範例

### 讀取標記

```vb
# 讀取標記
#
# 使用最後一個指令 StepQ 讀取或手動更改開門嘗試的標記。
#
# Integer — 已儲存標記。常用的StepQ將其重設為0，而當moveOpenDoor開啟時
# 如果偵測到嘗試，則寫入結果 TryOpenDoorForStep：1，否則寫入 0。手冊形式
# 允許其他號碼。這不是 serial 門或對其打開的確認。

SUB Main()
    # 如果沒有參數，則讀取儲存的數字。
    # 請勿將其用作 UseObject 的 ID。

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**參數與執行說明:**

- 如果沒有參數，則讀取儲存的數字。
- 請勿將其用作 UseObject 的 ID。

### 嘗試執行某個步驟之前重置

```vb
# 嘗試執行某個步驟之前重置
#
# 使用最後一個指令 StepQ 讀取或手動更改開門嘗試的標記。
#
# Integer — 已儲存標記。常用的StepQ將其重設為0，而當moveOpenDoor開啟時
# 如果偵測到嘗試，則寫入結果 TryOpenDoorForStep：1，否則寫入 0。手冊形式
# 允許其他號碼。這不是 serial 門或對其打開的確認。

SUB Main()
    # value=0 清除之前的標記。 direction=2 - E; run=FALSE。
    # 結果StepQ和門標記有不同的意義。

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**參數與執行說明:**

- value=0 清除之前的標記。 direction=2 - E; run=FALSE。
- 結果StepQ和門標記有不同的意義。

### 儲存和恢復標記

```vb
# 儲存和恢復標記
#
# 使用最後一個指令 StepQ 讀取或手動更改開門嘗試的標記。
#
# Integer — 已儲存標記。常用的StepQ將其重設為0，而當moveOpenDoor開啟時
# 如果偵測到嘗試，則寫入結果 TryOpenDoorForStep：1，否則寫入 0。手冊形式
# 允許其他號碼。這不是 serial 門或對其打開的確認。

SUB Main()
    # previous — 儲存的值。
    # 手動恢復不會對門執行任何操作。

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**參數與執行說明:**

- previous — 儲存的值。
- 手動恢復不會對門執行任何操作。

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
