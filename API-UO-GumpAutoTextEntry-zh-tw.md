# UO.GumpAutoTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在第一個符合的伺服器 Gump 控制項設定一次數值；若控制項尚未出現，則保留待執行操作。

## 完整語法

```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

## 參數

- `TextEntryID` — Integer — 對應控制項種類的精確 ID。不是索引、GumpID 或視窗 serial。0 是一般 ID，不會改選第一個控制項。
- `Value` — String — 輸入欄文字；空字串會清空欄位。欄位本身的長度與字元限制仍然有效。

## 傳回值

Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

## 行為

- 先按目前介面順序檢查既有視窗，再檢查收到或重建的伺服器版面。第一個種類與 ID 相符的控制項會消耗這次操作。要指定視窗，請使用帶索引的 NumGump*。
- 待填欄位會在自動按鈕回應之前套用。同一腳本重複指定相同種類及 ID，會替換尚未執行的值。用戶端最多保留 1024 個待填欄位；超過會產生腳本錯誤。
- 程序正常結束後仍保留待執行操作。取消擁有者或以名稱呼叫 Terminate 會移除其操作；TerminateAll 會全部移除，包括已結束程序留下的操作。切換世界也會清空佇列。不會儲存在設定檔。
- 欄位限制可能截短或拒絕文字，但找到控制項仍會消耗這次操作。此命令不傳送按鈕回應，也不等待伺服器。請用 GetGumpInfo/NumGumpTextEntry 檢查文字。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。

報名表：
```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

首先檢查當前介面順序中的現有窗口，然後檢查新的或更新的伺服器佈局。在類型和 ID 的第一場比賽中觸發一次。對於特定窗口，請使用帶有索引的 NumGump*。

測試片段C#：
```csharp
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. QueueGumpControl

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

所有待處理欄位都會在自動按鈕回應之前套用。在一個腳本中重複相同類型和 ID 會取代尚未執行的值。限制 - 1024 待處理的客戶端欄位；超過會導致腳本錯誤。

測試片段C#：
```csharp
private void QueueGumpControl(string kind, int id, string value)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);
            else bridge.SetGumpValue(-1, kind, id, value);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `QueueGumpControl`.

#### 3. SetGumpValue

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp
public void SetGumpValue(int gumpId, string identifier, int key, string state)
        {
            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)
                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetGumpValue`.

Unit - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。


## 範例

### 填入已開啟的控制項

```vb
# 填入已開啟的控制項
#
# 在第一個符合的伺服器 Gump 控制項設定一次數值；若控制項尚未出現，則保留待執行操作。
#
# Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

SUB Main()
    # 33 是範例控制項 ID，請替換成 InfoGump 顯示的實際 ID。第二個參數是設定值。控制項不存在時，操作會等待。

    UO.GumpAutoTextEntry(33, '500')
END SUB
```

**參數與執行說明:**

- 33 是範例控制項 ID，請替換成 InfoGump 顯示的實際 ID。第二個參數是設定值。控制項不存在時，操作會等待。

### 開啟前準備輸入

```vb
# 開啟前準備輸入
#
# 在第一個符合的伺服器 Gump 控制項設定一次數值；若控制項尚未出現，則保留待執行操作。
#
# Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

SUB Main()
    # 33 是控制項 ID，100 是範例確認 ButtonID，0x40001234 是開啟表單物件的 serial。三者都需替換。即使視窗稍後才到達，也會先填入再回應。

    UO.GumpAutoTextEntry(33, '500')
    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**參數與執行說明:**

- 33 是控制項 ID，100 是範例確認 ButtonID，0x40001234 是開啟表單物件的 serial。三者都需替換。即使視窗稍後才到達，也會先填入再回應。

### 替換等待中的值

```vb
# 替換等待中的值
#
# 在第一個符合的伺服器 Gump 控制項設定一次數值；若控制項尚未出現，則保留待執行操作。
#
# Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

SUB Main()
    # 兩次呼叫皆使用 ID 33。控制項尚未到達時，最後一個值有效。若已開啟，兩次變更會依呼叫順序立即執行。

    UO.GumpAutoTextEntry(33, '500')
    UO.GumpAutoTextEntry(33, '')
END SUB
```

**參數與執行說明:**

- 兩次呼叫皆使用 ID 33。控制項尚未到達時，最後一個值有效。若已開啟，兩次變更會依呼叫順序立即執行。

---

[ru](API-UO-GumpAutoTextEntry) · [en](API-UO-GumpAutoTextEntry-en) · [uk](API-UO-GumpAutoTextEntry-uk) · [de](API-UO-GumpAutoTextEntry-de) · [fr](API-UO-GumpAutoTextEntry-fr) · [it](API-UO-GumpAutoTextEntry-it) · [es](API-UO-GumpAutoTextEntry-es) · [zh-tw](API-UO-GumpAutoTextEntry-zh-tw) · [ja](API-UO-GumpAutoTextEntry-ja) · [ko](API-UO-GumpAutoTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
