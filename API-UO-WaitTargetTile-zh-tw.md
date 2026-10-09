# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

準備帶有可選圖塊圖形的座標目標。

## 完整語法

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## 參數

- `selector` — 僅在具有一個參數的形式：字串 "lasttile"，重複儲存的點。
- `type` — Graphic/type 磁磚、0..65535，而不是 serial。零表示沒有指定圖形的座標目標。以四個參數的形式出現；形式為 x/y/z 等於 0。
- `X` — 目前地圖上的世界座標X，0..65535。這不是螢幕像素或阿甘座標。
- `x` — 目前地圖上的世界座標X，0..65535。這不是螢幕像素或阿甘座標。
- `Y` — 目前地圖上的世界座標Y，0..65535。
- `y` — 目前地圖上的世界座標Y，0..65535。
- `Z` — 遊戲點的高度，對於網路target使用-128..127。這不是地板或設備層。
- `z` — 遊戲點的高度，對於網路target使用-128..127。這不是地板或設備層。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。
- 連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗 ClientRequest*/Info/container 不消耗它。
- CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。
- 發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitTargetTile

準備帶有可選圖塊圖形的座標目標。

報名表：
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。

測試片段C#：
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetTile`.

#### 2. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗 ClientRequest*/Info/container 不消耗它。

測試片段C#：
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetTile`.

#### 3. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。

測試片段C#：
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetTile`.

#### 4. LastTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `LastTile`.

#### 5. CancelNextTarget

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelNextTarget`.

#### 6. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetTile`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 無座標graphic

```vb
# 無座標graphic
#
# 準備帶有可選圖塊圖形的座標目標。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # x=1445，y=1690，z=0；缺少的 type 等於 0。
    # 這就是世界的重點。此指令不會移動角色或將物品放入口中。

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**參數與執行說明:**

- x=1445，y=1690，z=0；缺少的 type 等於 0。
- 這就是世界的重點。此指令不會移動角色或將物品放入口中。

### 明確標示 graphic 磁磚

```vb
# 明確標示 graphic 磁磚
#
# 準備帶有可選圖塊圖形的座標目標。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # type=0x0CCA - 範例圖形；使用所選圖塊的真實 type。 x/y/z－他的世界
    # 位置。
    # Graphic 和座標必須描述所需的地圖物件；伺服器檢查目標的有效性。

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**參數與執行說明:**

- type=0x0CCA - 範例圖形；使用所選圖塊的真實 type。 x/y/z是其世界位置。
- Graphic 和座標必須描述所需的地圖物件；伺服器檢查目標的有效性。

### 重複上次target的保存點

```vb
# 重複上次target的保存點
#
# 準備帶有可選圖塊圖形的座標目標。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # selector 只允許字串 lasttile 不區分大小寫。中的另一個字串或數字
    # 單參數形式會導致錯誤。
    # 使用 TargetManager 中圖塊的最後欄位。在第一個選擇之前它們可以為空：
    # 首先在遊戲中選擇所需的點數。三個或四個參數允許您明確設定它。

    UO.WaitTargetTile('lasttile')
END SUB
```

**參數與執行說明:**

- selector 只允許字串 lasttile 不區分大小寫。單參數形式的另一個字串或數字會導致錯誤。
- 使用 TargetManager 中圖塊的最後欄位。在第一次選擇之前，它們可以為零：首先在遊戲中選擇所需的點。三個或四個參數允許您明確設定它。

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
