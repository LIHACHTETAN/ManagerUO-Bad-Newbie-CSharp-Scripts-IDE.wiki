# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。

## 完整語法

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## 參數

- `id` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `amount` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制 MassMove 的不是堆疊數量。如果不存在，則等於 0。
- `timeout` — 可選的第三個參數：等待可觀察的 Picking 直到指定的毫秒數；預設0。負值等於 0。
- `fromX` — 只有四個Integer的形式：滑鼠在客戶端視窗的像素的初始X。
- `fromY` — 客戶端視窗像素中的初始滑鼠 Y。
- `toX` — 滑鼠的最終 X（以像素為單位）。
- `toY` — 滑鼠的最終 Y（以像素為單位）。

## 傳回值

使用 1..3 參數 Integer：1 - 用戶端接受提升請求（使用 timeout>0 也觀察到繁忙的遊標）；0 - 電梯被拒絕或逾時已到。有四個參數 Unit：無回傳值。這不是 ID 商品。

## 行為

- 對於遊戲傳輸，首選形式是 id[,amount[,timeout]] 和後續的 DropItem 或單一 MoveItem。
- fromX/fromY/toX/toY 表單使用 Windows 滑鼠事件：移動、按下、移動、釋放。它沒有伺服器確認，取決於視窗的實際內容/焦點。
- 繁忙的遊標並不等於成功傳輸到目的地。捕獲和釋放是單獨的操作。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Drag

將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。對於遊戲傳輸，首選形式是 id[,amount[,timeout]] 和後續的 DropItem 或單一 MoveItem。 fromX/fromY/toX/toY 表單使用 Windows 滑鼠事件：移動、按下、移動、釋放。它沒有伺服器確認，取決於視窗的實際內容/焦點。繁忙的遊標並不等於成功傳輸到目的地。捕獲和釋放是單獨的操作。

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Drag`.

#### 2. Drag

`Drag` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Drag`.

#### 3. Drag

`Drag` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`DragItem`、`Picking`、`Wait`。

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Drag`.

#### 4. Drag

`Drag` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Drag`。

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Drag`.

#### 5. DragItem

`DragItem` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DragItem`.

#### 6. Picking

`Picking` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Picking`.

#### 7. Wait

`Wait` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Wait`.

#### 8. Drag

`Drag` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Drag`.

外部指令的結果：使用 1..3 參數 Integer：1 - 客戶端接受提升請求（使用 timeout>0 也觀察到繁忙的遊標）；0 - 電梯被拒絕或超時到。有四個參數 Unit：無回傳值。這不是 ID 商品。


## 範例

### 拿起整堆並將其放入背包中

```vb
# 拿起整堆並將其放入背包中
#
# 將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。
#
# 使用 1..3 參數 Integer：1 - 用戶端接受提升請求（使用 timeout>0 也觀察到繁忙的遊標）；0 - 電梯被拒絕或逾時已到。有四個參數 Unit：無回傳值。這不是 ID
# 商品。

SUB Main()
    # loot - serial 通過 AddObject。 amount=0 表示整個堆疊；-1/-1 在口中設定自動位置。
    # DropItem 完成同一個 runtime 的擷取。一種表示請求已發送，而不是伺服器的確認。

    # loot - serial 通過 AddObject。 amount=0 表示整個堆疊；-1/-1 在口中設定自動位置。
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**參數與執行說明:**

- loot - serial 通過 AddObject。 amount=0 表示整個堆疊；-1/-1 在口中設定自動位置。
- DropItem 完成同一個 runtime 的擷取。一種表示請求已發送，而不是伺服器的確認。

### 以有限的等待時間加入堆疊

```vb
# 以有限的等待時間加入堆疊
#
# 將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。
#
# 使用 1..3 參數 Integer：1 - 用戶端接受提升請求（使用 timeout>0 也觀察到繁忙的遊標）；0 - 電梯被拒絕或逾時已到。有四個參數 Unit：無回傳值。這不是 ID
# 商品。

SUB Main()
    # amount=10 - 一堆最多十個單位； timeout=500 毫秒。
    # 44/55 - 背包內的座標，不是地圖。如果無法取得該物品，則不會呼叫 DropItem。

    # amount=10 - 一堆最多十個單位； timeout=500 毫秒。
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**參數與執行說明:**

- amount=10 - 一堆最多十個單位； timeout=500 毫秒。
- 44/55 - 背包內的座標，不是地圖。如果無法取得該物品，則不會呼叫 DropItem。

### 抓握前檢查被佔用的手

```vb
# 抓握前檢查被佔用的手
#
# 將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。
#
# 使用 1..3 參數 Integer：1 - 用戶端接受提升請求（使用 timeout>0 也觀察到繁忙的遊標）；0 - 電梯被拒絕或逾時已到。有四個參數 Unit：無回傳值。這不是 ID
# 商品。

SUB Main()
    # 一個參數 Drag 表示整個堆疊，timeout=0。
    # Picking 檢查客戶端的共享遊標。不要同時運行兩個獨立的遷移。

    # 一個參數 Drag 表示整個堆疊，timeout=0。
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 一個參數 Drag 表示整個堆疊，timeout=0。
- Picking 檢查客戶端的共享遊標。不要同時運行兩個獨立的遷移。

### 四個滑鼠座標

```vb
# 四個滑鼠座標
#
# 將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。
#
# 使用 1..3 參數 Integer：1 - 用戶端接受提升請求（使用 timeout>0 也觀察到繁忙的遊標）；0 - 電梯被拒絕或逾時已到。有四個參數 Unit：無回傳值。這不是 ID
# 商品。

SUB Main()
    # 這些是視窗像素：開始（100，120），結束（260，180）。沒有 serial、amount 或 timeout。
    # 僅當所需元素位於這些位置時才使用；對於項目，透過 serial 尋址更可靠。

    # 這些是視窗像素：開始（100，120），結束（260，180）。沒有 serial、amount 或 timeout。
    UO.Drag(100, 120, 260, 180)
END SUB
```

**參數與執行說明:**

- 這些是視窗像素：開始（100，120），結束（260，180）。沒有 serial、amount 或 timeout。
- 僅當所需元素位於這些位置時才使用；對於項目，透過 serial 尋址更可靠。

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
