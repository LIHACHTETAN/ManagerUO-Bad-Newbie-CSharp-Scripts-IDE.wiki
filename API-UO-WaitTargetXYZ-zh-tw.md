# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

為下一個伺服器瞄準準備座標目標 graphic=0。

## 完整語法

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## 參數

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

#### 1. ExecuteClientApiCompatibility

為下一個伺服器瞄準準備座標目標 graphic=0。

報名表：
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。

測試片段C#：
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗 ClientRequest*/Info/container 不消耗它。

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

#### 3. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。

測試片段C#：
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetTile`.

#### 4. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetTile`.

#### 5. LastTile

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

#### 6. CancelNextTarget

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelNextTarget`.

#### 7. WaitTargetTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetTile`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 指定世界上的一個點

```vb
# 指定世界上的一個點
#
# 為下一個伺服器瞄準準備座標目標 graphic=0。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # X=1445，Y=1690，Z=0。 Graphic 等於 0。
    # 當伺服器座標視線出現時，將發送回應。

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**參數與執行說明:**

- X=1445，Y=1690，Z=0。 Graphic 等於 0。
- 當伺服器座標視線出現時，將發送回應。

### 使用字元下的點

```vb
# 使用字元下的點
#
# 為下一個伺服器瞄準準備座標目標 graphic=0。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # X/Y/Z 是從您自己的角色中讀取的。
    # 這是一個座標目標，而不是角色的 serial 上的 object target。對於後者你需要
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**參數與執行說明:**

- X/Y/Z 是從您自己的角色中讀取的。
- 這是一個座標目標，而不是角色的 serial 上的 object target。對於後者，您需要 WaitTargetSelf。

### 為工具準備一個點

```vb
# 為工具準備一個點
#
# 為下一個伺服器瞄準準備座標目標 graphic=0。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 將座標替換為提取點。 UseType正在背包中尋找一個任意顏色的鏟子type=0x0F39。
    # 如果沒有合適的工具，請先透過 CancelWaitTarget 移除準備工作
    # 繼續進行另一個動作。

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**參數與執行說明:**

- 將座標替換為提取點。 UseType正在背包中尋找一個任意顏色的鏟子type=0x0F39。
- 如果沒有合適的工具，請透過 CancelWaitTarget 移除準備工作，然後再進行另一個操作。

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
