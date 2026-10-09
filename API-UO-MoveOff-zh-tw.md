# UO.MoveOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

停用相容的 PMove 關鍵步驟。

## 完整語法

```text
UO.MoveOff() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 變更 runtime 狀態下的 MoveEnabled 標誌。這不是通用字元鎖定：NewMoveXY、MoveXYZ、Step 和滑鼠不受此標誌控制。
- MoveOff 不會停止已經運行的 Pathfinder；它需要 MoverStop。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. MoveOff

停用相容的 PMove 關鍵步驟。

報名表：
```text
UO.MoveOff() -> Unit
```

變更 runtime 狀態下的 MoveEnabled 標誌。這不是通用字元鎖定：NewMoveXY、MoveXYZ、Step 和滑鼠不受此標誌控制。

測試片段C#：
```csharp
public void MoveOff() => bridge.EnableMove(false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveOff`.

#### 2. EnableMove

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

MoveOff 不會停止已經運行的 Pathfinder；它需要MoverStop。

測試片段C#：
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `EnableMove`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 更改關鍵步驟的分辨率

```vb
# 更改關鍵步驟的分辨率
#
# 停用相容的 PMove 關鍵步驟。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # 沒有爭論。
    # PMove標誌被改變，沒有回傳值。

    UO.MoveOff()
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- PMove標誌被改變，沒有回傳值。

### 明確允許以下 PMove

```vb
# 明確允許以下 PMove
#
# 停用相容的 PMove 關鍵步驟。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # MoveOn包含PMove之前的關鍵步驟；MoveOff正常完成後關機。
    # 這些是順序命令；禁用標誌並不意味著所有程式都緊急停止。

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**參數與執行說明:**

- MoveOn包含PMove之前的關鍵步驟；MoveOff正常完成後關機。
- 這些是順序命令；禁用標誌並不意味著所有程式都緊急停止。

### 單獨關閉步驟並刪除自動路線

```vb
# 單獨關閉步驟並刪除自動路線
#
# 停用相容的 PMove 關鍵步驟。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # 兩隊控制著不同的運動機制。
    # Move()讀取自動路線；不要認為這是 MoveEnabled 的測試。

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**參數與執行說明:**

- 兩隊控制著不同的運動機制。
- Move()讀取自動路線；不要認為這是 MoveEnabled 的測試。

---

[ru](API-UO-MoveOff) · [en](API-UO-MoveOff-en) · [uk](API-UO-MoveOff-uk) · [de](API-UO-MoveOff-de) · [fr](API-UO-MoveOff-fr) · [it](API-UO-MoveOff-it) · [es](API-UO-MoveOff-es) · [zh-tw](API-UO-MoveOff-zh-tw) · [ja](API-UO-MoveOff-ja) · [ko](API-UO-MoveOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
