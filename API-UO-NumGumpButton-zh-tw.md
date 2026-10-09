# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過嚴格的視窗索引和精確的 ButtonID 啟動現有的伺服器 Gump 按鈕。

## 完整語法

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## 參數

- `GumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。
- `Value` — Integer - ButtonID 來自常規按鈕的描述。不是線路號碼，不是 graphic 按鈕，不是 GumpID。

## 傳回值

Integer (Boolean) - 1，如果找到視窗和按鈕並執行本機操作；如果沒有視窗/按鈕，則為 0。更改頁面也會返回 1。這不是伺服器處理的確認。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 按鈕SwitchPage本地切換頁面。 Activate按鈕引起阿甘回應；車窗通常是關閉的。與 SendGumpSelect 不同，此指令需要控制樹中現有 ButtonID。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

透過嚴格的視窗索引和精確的 ButtonID 啟動現有的伺服器 Gump 按鈕。

報名表：
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

按鈕SwitchPage本地切換頁面。 Activate按鈕引起阿甘回應；車窗通常是關閉的。與 SendGumpSelect 不同，此指令需要控制樹中現有 ButtonID。

測試片段C#：
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ActivateGumpButton`.

Integer (Boolean) - 1，如果找到視窗和按鈕並執行本機操作；如果沒有視窗/按鈕，則為 0。更改頁面也會返回 1。這不是伺服器處理的確認。


## 範例

### 按下一個熟悉的按鈕

```vb
# 按下一個熟悉的按鈕
#
# 透過嚴格的視窗索引和精確的 ButtonID 啟動現有的伺服器 Gump 按鈕。
#
# Integer (Boolean) - 1，如果找到視窗和按鈕並執行本機操作; 0 如果沒有
# 視窗/按鈕。更改頁面也會返回 1。這不是伺服器處理的確認。

SUB Main()
    # 0 是視窗索引，77 是來自檢查器的 ButtonID 的範例。對於您的表格，您需要其真實的 ID。

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**參數與執行說明:**

- 0 是視窗索引，77 是來自檢查器的 ButtonID 的範例。對於您的表格，您需要其真實的 ID。

### 首先檢查視窗類型

```vb
# 首先檢查視窗類型
#
# 透過嚴格的視窗索引和精確的 ButtonID 啟動現有的伺服器 Gump 按鈕。
#
# Integer (Boolean) - 1，如果找到視窗和按鈕並執行本機操作; 0 如果沒有
# 視窗/按鈕。更改頁面也會返回 1。這不是伺服器處理的確認。

SUB Main()
    # 0x12345678 - 預期為 GumpID，100 - ButtonID。這兩個數字屬於不同的空間
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**參數與執行說明:**

- 0x12345678 - 預期為 GumpID，100 - ButtonID。這兩個數字屬於不同的空間ID。

### 更改按鈕前的複選框

```vb
# 更改按鈕前的複選框
#
# 透過嚴格的視窗索引和精確的 ButtonID 啟動現有的伺服器 Gump 按鈕。
#
# Integer (Boolean) - 1，如果找到視窗和按鈕並執行本機操作; 0 如果沒有
# 視窗/按鈕。更改頁面也會返回 1。這不是伺服器處理的確認。

SUB Main()
    # 33 - ID 複選框，1 - 啟用，100 - ID 按鈕。標誌狀態將僅包含在回應中
    # 按鈕 Activate。

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**參數與執行說明:**

- 33 - ID 複選框，1 - 啟用，100 - ID 按鈕。複選框狀態將包含在僅 Activate 按鈕的回應中。

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
