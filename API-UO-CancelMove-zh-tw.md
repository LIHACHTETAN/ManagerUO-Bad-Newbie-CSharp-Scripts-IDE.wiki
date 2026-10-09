# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

停用允許腳本透過 MoveOff 進一步移動。

## 完整語法

```text
UO.CancelMove() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 呼叫 MoveOff，這會將 runtime/manager 置於狀態 MoveEnabled=false。要再次啟用移動，需要 MoveOn。該指令不會回滾已傳送的步驟。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

停用允許腳本透過 MoveOff 進一步移動。呼叫 MoveOff，這會將 runtime/manager 置於狀態 MoveEnabled=false。要再次啟用移動，需要 MoveOn。該指令不會回滾已傳送的步驟。

```csharp
case "cancelmove": MoveOff(); break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. MoveOff

`MoveOff` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`EnableMove`。

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveOff`.

#### 3. EnableMove

`EnableMove` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `MoveEnabled` 的狀態被讀取或改變。

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `EnableMove`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 拒絕移動

```vb
# 拒絕移動
#
# 停用允許腳本透過 MoveOff 進一步移動。
#
# Unit - 沒有回傳值。

SUB Main()
    # 以下運動命令遵循關閉的解析度。

    # 以下運動命令遵循關閉的解析度。
    UO.CancelMove()
END SUB
```

**參數與執行說明:**

- 以下運動命令遵循關閉的解析度。

### 再次允許移動

```vb
# 再次允許移動
#
# 停用允許腳本透過 MoveOff 進一步移動。
#
# Unit - 沒有回傳值。

SUB Main()
    # MoveOn明顯恢復解析度。

    # MoveOn明顯恢復解析度。
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**參數與執行說明:**

- MoveOn明顯恢復解析度。

### 無連接時保護停止

```vb
# 無連接時保護停止
#
# 停用允許腳本透過 MoveOff 進一步移動。
#
# Unit - 沒有回傳值。

SUB Main()
    # 連線中斷作為禁止後續步驟的條件。

    # 連線中斷作為禁止後續步驟的條件。
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**參數與執行說明:**

- 連線中斷作為禁止後續步驟的條件。

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
