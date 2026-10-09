# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

依序登記一次性的按鈕回應。腳本立即繼續，缺少視窗不會使腳本停住 30 秒。

## 完整語法

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## 參數

- `triggerId` — Integer ButtonID 或數字 String。單一字串可用 | 或逗號分隔順序。2..16 個參數的形式也接受陣列及巢狀序列。登記前會解析所有 ID。空序列、用戶端等待按鈕超過 256 個，或巢狀深度超過 32 層，都會報錯且不會部分登記。
- `Value` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger1` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger2` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger3` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger4` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger5` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger6` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger7` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger8` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger9` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger10` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger11` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger12` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger13` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger14` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger15` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。
- `trigger16` — 序列元素：Integer ButtonID、數字 String、以 |/逗號分隔的字串，或上述元素的 Array。由左至右依 triggerId 的限制與規則處理。Value 是單一 Any 參數名稱，也接受陣列。

## 傳回值

Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

## 行為

- 必須有符合 ButtonID 的實際 Activate 按鈕；會略過換頁按鈕及不符的視窗。後面的 ID 不會越過第一個等待 ID。每次收到版面時，每個視窗最多回應一次。重建版面可以沿用同一視窗物件。
- 同一腳本再次呼叫 WaitGump 會延長其等待序列。搜尋不以 GumpID 篩選；精確選取請用 NumGumpButton 或 SendGumpSelect。ButtonID=0 也需要實際 ID 0 的 Activate 按鈕，不是通用關閉指令。
- 程序正常結束後仍保留待執行操作。取消擁有者或以名稱呼叫 Terminate 會移除其操作；TerminateAll 會全部移除，包括已結束程序留下的操作。切換世界也會清空佇列。不會儲存在設定檔。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitGump

註冊對按鈕的一系列一次性回應。腳本立即繼續運行；沒有視窗不會導致 30 秒的延遲。

報名表：
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

使用所需的 ButtonID 搜尋真實按鈕 Activate；沒有所需按鈕的用於切換頁面和視窗的按鈕將被跳過。後續的 ID 不會繞過第一個等待。對於一次加價交付 - 一個視窗中不超過一個回應。更新的標記可以使用相同的視窗物件。

測試片段C#：
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitGump`.

#### 2. WaitGump

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

同一腳本的下一個 WaitGump 完成其待處理序列。搜尋不限於GumpID：為了精確選擇，請使用NumGumpButton或SendGumpSelect。 ButtonID=0 僅適用於現有按鈕 Activate 和 ID 0；這不是一個通用的閉包。

測試片段C#：
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitGump`.

#### 3. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 4. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 5. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 6. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 7. CompactWaitGump

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CompactWaitGump`.

#### 8. WaitGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正常完成過程可節省等待時間。用他的名字取消所有者或Terminate，消除他的期望；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

測試片段C#：
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitGumpSelect`.

Unit - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。


## 範例

### 單次回應

```vb
# 單次回應
#
# 依序登記一次性的按鈕回應。腳本立即繼續，缺少視窗不會使腳本停住 30 秒。
#
# Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

SUB Main()
    # 100 是回應的 ButtonID。WaitGump 在 UseObject 前登記；腳本繼續不表示伺服器已確認回應。

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**參數與執行說明:**

- 100 是回應的 ButtonID。WaitGump 在 UseObject 前登記；腳本繼續不表示伺服器已確認回應。

### 多個步驟

```vb
# 多個步驟
#
# 依序登記一次性的按鈕回應。腳本立即繼續，缺少視窗不會使腳本停住 30 秒。
#
# Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

SUB Main()
    # 7、22、1 是連續表單的 ButtonID，依此順序檢查。參數數量不是延遲時間；呼叫會登記整段序列。

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**參數與執行說明:**

- 7、22、1 是連續表單的 ButtonID，依此順序檢查。參數數量不是延遲時間；呼叫會登記整段序列。

### 取消等待

```vb
# 取消等待
#
# 依序登記一次性的按鈕回應。腳本立即繼續，缺少視窗不會使腳本停住 30 秒。
#
# Unit — 不傳回值：不是成功狀態、新值或伺服器確認。

SUB Main()
    # 7|22|1 字串指定相同序列。之後的 TerminateAll 會清除所有待執行 Gump 操作並停止所有程序；作用範圍是全域。

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**參數與執行說明:**

- 7|22|1 字串指定相同序列。之後的 TerminateAll 會清除所有待執行 Gump 操作並停止所有程序；作用範圍是全域。

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
