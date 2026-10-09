# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

為選定的伺服器口令發送 ButtonID。

## 完整語法

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## 參數

- `triggerId` — Integer 或數字字串 - 伺服器 ButtonID。 0通常表示關閉/失敗，但具體操作由伺服器決定。樹中不需要可見的 ButtonID。
- `gumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。僅以兩個參數形式使用（gumpIndex、triggerId）。
- `serial` — 在 3/4 參數的形式中 - 數字 32 位元 serial。 0或-1停用serial濾波器；其餘數字（包括最高有效位元的負數）將被精確比較。
- `gumpId` — 在 3/4 參數的形式中 - 數字 32 位元 GumpID。 0 或 -1 停用 GumpID 濾波器。允許使用 Hex 字串；此處不允許使用名稱 AddObject。
- `timeout` — 可選的第四個參數，Integer 毫秒，用於等待匹配的 ID 對。預設情況下，0 是一次立即嘗試；負數僅限於 0。重測間隔 20 ms。

## 傳回值

Integer - 1，如果找到即時伺服器 Gump 並呼叫回應；如果逾時之前沒有找到窗口，則為 0。不回傳選取的ID，也不等待伺服器確認結果。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 一個參數選擇此腳本之前選擇的 Gump；如果關閉/未選擇 - 目前清單的最後一個元素。兩個參數指定嚴格索引。三/四 - 一對帶濾波器的 ID。
- 選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SendGumpSelect

為選定的伺服器口令發送 ButtonID。

報名表：
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SendGumpSelect`.

#### 2. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

一個參數選擇此腳本之前選擇的 Gump；如果關閉/未選擇 - 目前清單的最後一個元素。兩個參數指定嚴格索引。三/四 - 一對帶濾波器的 ID。

測試片段C#：
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SendGumpSelect`.

#### 3. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SendGumpSelect`.

#### 4. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SendGumpSelect`.

#### 5. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SendGumpSelect`.

#### 6. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SendGumpSelect`.

#### 7. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SendGumpSelect`.

#### 8. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SendGumpSelect`.

#### 9. SendGumpSelect

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要 NumGumpButton。

測試片段C#：
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SendGumpSelect`.

Integer - 1，如果找到即時伺服器 Gump 並呼叫回應；如果逾時之前沒有找到窗口，則為 0。不回傳選取的ID，也不等待伺服器確認結果。


## 範例

### 回覆選定的視窗

```vb
# 回覆選定的視窗
#
# 為選定的伺服器口令發送 ButtonID。
#
# Integer - 1，如果找到實時伺服器 Gump 並調用回應；0 如果沒有找到窗口
# 在等待期滿之前。不回傳選取的ID，也不等待伺服器確認結果。

SUB Main()
    # SelectGump選擇類型/serial 0x12345678或報告缺席；100 - ButtonID。
    # 如果不再有選定的窗口，則單一參數形式將使用最後一個可用的窗口。對於
    # 為了嚴格識別，請使用兩個 ID 的形式。

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**參數與執行說明:**

- SelectGump選擇類型/serial 0x12345678或報告缺席；100 - ButtonID。
- 如果不再有選定的窗口，則單一參數形式將使用最後一個可用的窗口。為了嚴格識別，請使用包含兩個 ID 的表格。

### 回覆清單中的第一項

```vb
# 回覆清單中的第一項
#
# 為選定的伺服器口令發送 ButtonID。
#
# Integer - 1，如果找到實時伺服器 Gump 並調用回應；0 如果沒有找到窗口
# 在等待期滿之前。不回傳選取的ID，也不等待伺服器確認結果。

SUB Main()
    # 0 - 索引，100 - ButtonID。這不是 serial=0 也不是 GumpID=100。

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**參數與執行說明:**

- 0 - 索引，100 - ButtonID。這不是 serial=0 也不是 GumpID=100。

### 具體回覆照片上的窗戶

```vb
# 具體回覆照片上的窗戶
#
# 為選定的伺服器口令發送 ButtonID。
#
# Integer - 1，如果找到實時伺服器 Gump 並調用回應；0 如果沒有找到窗口
# 在等待期滿之前。不回傳選取的ID，也不等待伺服器確認結果。

SUB Main()
    # info[0] - serial、info[1] - GumpID、100 - ButtonID。更改索引不會重定向響應
    # 給另一個類型/所有者。
    # Serial/GumpID 值為 0/-1 時為無限濾波；相同的對不是
    # 區分重新打開的實例。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**參數與執行說明:**

- info[0] - serial、info[1] - GumpID、100 - ButtonID。更改索引不會將回應重新導向到不同的類型/所有者。
- Serial/GumpID 值為 0/-1 時為無限過濾器；相同的對不能區分重新開啟的實例。

### 期待具體類型

```vb
# 期待具體類型
#
# 為選定的伺服器口令發送 ButtonID。
#
# Integer - 1，如果找到實時伺服器 Gump 並調用回應；0 如果沒有找到窗口
# 在等待期滿之前。不回傳選取的ID，也不等待伺服器確認結果。

SUB Main()
    # 0 停用 serial 濾波器；0x87654321 — 精確的 ID，具有最高有效位元；100 – 按鈕；2000—
    # 最長等待時間（以毫秒為單位）不用作無條件 wildcard。

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**參數與執行說明:**

- 0 停用濾波器 serial；0x87654321 - 精確的 ID，具有最高有效位元；100——按鈕；2000 — 最長等待時間（以毫秒為單位）。不用作無條件 wildcard。

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
