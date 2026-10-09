# UO.NumGumpRadiobutton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

依索引設定伺服器 Gump 中單選按鈕的狀態。

## 完整語法

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

## 參數

- `GumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。
- `RadiobuttonID` — Integer 與 Gump 描述中的元素的 ID 完全相同。這不是元件的序號；而是元件的序號。缺少的 ID 不會被索引取代。
- `Value` — Integer - 1 啟用/選擇，0 停用。也可以辨識非零數字值 true 和 checked。建議使用0、1。

## 傳回值

Integer (Boolean) — 1，如果找到所需元素且其最終值與指定的值相符；0 如果索引無效，則沒有 ID/元素類型，或欄位不接受精確值。重新設定已經設定的值也成功。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 更改本地狀態。發送欄位和選取的單選按鈕，然後傳送按鈕回應。
- 選擇單選按鈕會取消選擇同一組中相鄰的單選按鈕；常規複選框是獨立的。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

依索引設定伺服器 Gump 中單選按鈕的狀態。

報名表：
```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

更改本地狀態。發送欄位和選取的單選按鈕，然後傳送按鈕回應。

測試片段C#：
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇單選按鈕會取消選擇同一組中相鄰的單選按鈕；常規複選框是獨立的。

測試片段C#：
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TrySetGumpValue`.

Integer (Boolean) — 1，如果找到所需元素且其最終值與指定的值相符；0 如果索引無效，則沒有 ID/元素類型，或欄位不接受精確值。重新設定已經設定的值也成功。


## 範例

### 設定值並檢查結果

```vb
# 設定值並檢查結果
#
# 依索引設定伺服器 Gump 中單選按鈕的狀態。
#
# Integer (Boolean) — 1，如果找到所需元素並且其最終值匹配
# 給予； 0 如果索引無效，沒有 ID/元素類型，或如果欄位不存在
# 取精確值。重新設定已經設定的值也成功。

SUB Main()
    # 0 — 視窗索引； 33 - 精確 RadiobuttonID； 1 - 新值。將 33 ID 從您的
    # 岡巴。

    VAR ok = UO.NumGumpRadiobutton(0, 33, 1)
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**參數與執行說明:**

- 0 — 視窗索引； 33 - 精確 RadiobuttonID； 1 - 新值。將 33 替換為阿甘中的 ID。

### 清晰的價值

```vb
# 清晰的價值
#
# 依索引設定伺服器 Gump 中單選按鈕的狀態。
#
# Integer (Boolean) — 1，如果找到所需元素並且其最終值匹配
# 給予； 0 如果索引無效，沒有 ID/元素類型，或如果欄位不存在
# 取精確值。重新設定已經設定的值也成功。

SUB Main()
    # 0 清除該欄位或取消選取它。傳回更改成功，而不是欄位的新值。

    VAR ok = UO.NumGumpRadiobutton(0, 33, 0)
    UO.Print(STR(ok))
END SUB
```

**參數與執行說明:**

- 0 清除該欄位或取消選取它。傳回更改成功，而不是欄位的新值。

### 回答前先填寫

```vb
# 回答前先填寫
#
# 依索引設定伺服器 Gump 中單選按鈕的狀態。
#
# Integer (Boolean) — 1，如果找到所需元素並且其最終值匹配
# 給予； 0 如果索引無效，沒有 ID/元素類型，或如果欄位不存在
# 取精確值。重新設定已經設定的值也成功。

SUB Main()
    # 100 - 伺服器確認ButtonID的範例；它需要替換你的視窗的ID。 0 中
    # SendGumpSelect(0,100) — 視窗索引。
    # 答案可以關閉阿甘並改變索引。 sent表示本地發送，不是
    # 伺服器確認的操作結果。

    IF UO.NumGumpRadiobutton(0, 33, 1) THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**參數與執行說明:**

- 100 - 伺服器確認ButtonID的範例；它需要替換你的視窗的ID。 0 到 SendGumpSelect(0,100) - 視窗索引。
- 答案可以關閉阿甘並改變索引。 sent表示本地發送，操作結果未經伺服器確認。

---

[ru](API-UO-NumGumpRadiobutton) · [en](API-UO-NumGumpRadiobutton-en) · [uk](API-UO-NumGumpRadiobutton-uk) · [de](API-UO-NumGumpRadiobutton-de) · [fr](API-UO-NumGumpRadiobutton-fr) · [it](API-UO-NumGumpRadiobutton-it) · [es](API-UO-NumGumpRadiobutton-es) · [zh-tw](API-UO-NumGumpRadiobutton-zh-tw) · [ja](API-UO-NumGumpRadiobutton-ja) · [ko](API-UO-NumGumpRadiobutton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
