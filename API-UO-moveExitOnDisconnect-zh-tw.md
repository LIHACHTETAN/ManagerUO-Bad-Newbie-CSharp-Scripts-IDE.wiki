# UO.moveExitOnDisconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

連線中斷時停止/拒絕移動。

## 完整語法

```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

## 參數

- `value` — 可選的新值。 0 關閉，非零變成 1。停用驗證可防止您在沒有連線的情況下在伺服器上移動。

## 傳回值

Integer 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

## 行為

- 此設定儲存在狀態runtime中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

連線中斷時停止/拒絕移動。

報名表：
```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

此設定儲存在狀態runtime中，並在啟動時由對應命令使用；變更不會自動覆蓋已建置的路徑。

測試片段C#：
```csharp
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。


## 範例

### 讀取設定

```vb
# 讀取設定
#
# 連線中斷時停止/拒絕移動。
#
# Integer 是目前儲存的值。不帶參數僅讀取；帶參數返回
# 應用規則後的價值更高。這是一種設置，而不是運動的結果。

SUB Main()
    # 沒有爭論，狀態就不會改變。
    # value 是該設定的數值。

    VAR value = UO.moveExitOnDisconnect()
    UO.Print(STR(value))
END SUB
```

**參數與執行說明:**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

### 設定顯式值

```vb
# 設定顯式值
#
# 連線中斷時停止/拒絕移動。
#
# Integer 是目前儲存的值。不帶參數僅讀取；帶參數返回
# 應用規則後的價值更高。這是一種設置，而不是運動的結果。

SUB Main()
    # value=1。 0關閉，非零變成1。禁用檢查會阻止您繼續前進
    # 伺服器沒有連接。
    # applied 顯示的是保存的價值，而不是目標的成功實現。

    VAR applied = UO.moveExitOnDisconnect(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**參數與執行說明:**

- value=1。 0關閉，非零變成1。停用驗證可防止您在沒有連線的情況下在伺服器上移動。
- applied 顯示的是保存的價值，而不是目標的成功實現。

### 應用於腳本的一個部分

```vb
# 應用於腳本的一個部分
#
# 連線中斷時停止/拒絕移動。
#
# Integer 是目前儲存的值。不帶參數僅讀取；帶參數返回
# 應用規則後的價值更高。這是一種設置，而不是運動的結果。

SUB Main()
    # previous 儲存原始設定； NewMoveXY 僅限於 3000 毫秒。
    # 最後一條指令恢復正常運動返回後的設定。

    VAR previous = UO.moveExitOnDisconnect()
    UO.moveExitOnDisconnect(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveExitOnDisconnect(previous)
    UO.Print(STR(ok))
END SUB
```

**參數與執行說明:**

- previous 儲存原始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令恢復正常運動返回後的設定。

---

[ru](API-UO-moveExitOnDisconnect) · [en](API-UO-moveExitOnDisconnect-en) · [uk](API-UO-moveExitOnDisconnect-uk) · [de](API-UO-moveExitOnDisconnect-de) · [fr](API-UO-moveExitOnDisconnect-fr) · [it](API-UO-moveExitOnDisconnect-it) · [es](API-UO-moveExitOnDisconnect-es) · [zh-tw](API-UO-moveExitOnDisconnect-zh-tw) · [ja](API-UO-moveExitOnDisconnect-ja) · [ko](API-UO-moveExitOnDisconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
