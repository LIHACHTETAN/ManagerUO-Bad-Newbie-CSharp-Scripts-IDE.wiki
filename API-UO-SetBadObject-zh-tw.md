# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從下列路徑中排除並查詢由 graphic 和 hue 選擇的載入世界物件周圍的儲存格的路徑。

## 完整語法

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## 參數

- `ObjType` — Graphic/type 項目，0..65535。 0xFFFF 或 -1 允許任何類型。這不是特定實例的 serial。
- `Color` — Hue 項目，0..65535。 0xFFFF或-1允許任何顏色；0 剛好表示 hue 0。
- `Radius` — 單元格半徑，包括 0..255。 0 排除項目單元格。 R 不包括其周圍的正方形 max(abs(dx),abs(dy)) <= R，包括對角正方形。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 需要參數。不適當的範圍會導致腳本錯誤，而不是靜默數字截斷。
- 規則累積在目前runtime中。組合匹配規則：最大半徑應用於一項。 ClearBadObjectList 刪除了所有這些規則。
- 考慮載入 Container=0 的動態項目，包括用戶端可用的閘門。此篩選器不會選擇容器內的項目、NPC 和地圖靜態資料。對於字元使用 avoidMobiles，對於單一單元格 - SetBadLocation。
- 當您啟動 MoveXY/NewMoveXY/MoveXYZ/PMove 或 GetPathArray/GetPathArray3D 時，將會建立規則和專案位置的快照。世界和清單的進一步改變不會改變這個快照；新的發射會收到新的資料。
- 過濾器不會向伺服器發送任何內容，不會強制關閉的容器載入內容，也不會更改手動移動。規則X/Y對Z沒有單獨的限制。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

從下列路徑中排除並查詢由 graphic 和 hue 選擇的載入世界物件周圍的儲存格的路徑。

報名表：
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

需要參數。不適當的範圍會導致腳本錯誤，而不是靜默數字截斷。

測試片段C#：
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ResolveType

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

規則累積在目前runtime中。組合匹配規則：最大半徑應用於一項。 ClearBadObjectList 刪除了所有這些規則。

測試片段C#：
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ResolveType`.

#### 3. ResolveType

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

考慮到載入的動態項目為 Container=0，包括客戶端可存取的閘。此篩選器不會選擇容器內的項目、NPC 和地圖靜態資料。對於字符，使用 avoidMobiles，對於單一單元格 - SetBadLocation。

測試片段C#：
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ResolveType`.

#### 4. ResolveType

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

當您啟動 MoveXY/NewMoveXY/MoveXYZ/PMove 或 GetPathArray/GetPathArray3D 時，將會建立規則和專案位置的快照。世界和清單的進一步改變不會改變這個快照；新的發射會收到新的資料。

測試片段C#：
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ResolveType`.

#### 5. IsTargeting

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

過濾器不會向伺服器發送任何內容，不會強制關閉的容器載入內容，也不會更改手動移動。規則X/Y對Z沒有單獨的限制。

測試片段C#：
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsTargeting`.

#### 6. GetWaitTargetQueue

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

過濾器不會向伺服器發送任何內容，不會強制關閉的容器載入內容，也不會更改手動移動。規則X/Y對Z沒有單獨的限制。

測試片段C#：
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWaitTargetQueue`.

#### 7. CancelTarget

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

過濾器不會向伺服器發送任何內容，不會強制關閉的容器載入內容，也不會更改手動移動。規則X/Y對Z沒有單獨的限制。

測試片段C#：
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelTarget`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 繞過特定類型的對象

```vb
# 繞過特定類型的對象
#
# 從以下路徑中排除並查詢載入的世界物件周圍的單元格的路徑，
# 由graphic和hue選擇。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # ObjType=0x398C - 範例 graphic：替換為伺服器上的障礙物類型。 Color=0xFFFF
    # 選擇任何顏色； Radius=1 消除每個匹配項周圍的正方形 3×3。
    # NewMoveXY 向東走五個單元格，精確為 X/Y，步行，沒有 callback，且為 timeout=5000
    # 女士。 ok=1表示目標達成；0不確認旁路。

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**參數與執行說明:**

- ObjType=0x398C - 範例 graphic：替換為伺服器上的障礙物類型。 Color=0xFFFF 選擇任意顏色； Radius=1 消除每個匹配項周圍的正方形 3×3。
- NewMoveXY 向東走 5 個單元格，精確為 X/Y，步行，沒有 callback，且 timeout=5000 毫秒。 ok=1表示目標達成；0不確認旁路。

### 檢查路徑的顏色準確，無需移動

```vb
# 檢查路徑的顏色準確，無需移動
#
# 從以下路徑中排除並查詢載入的世界物件周圍的單元格的路徑，
# 由graphic和hue選擇。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # Color=0x0044 僅選取此 hue，Radius=0 僅排除此專案所佔用的儲存格。
    # ClearBadObjectList 刪除了先前的類型和顏色規則。
    # GetPathArray 傳回記錄 [x,y,z]，包括原點。空數組意味著
    # 在當前限制下缺乏完整路徑。角色仍留在原地。

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**參數與執行說明:**

- Color=0x0044 僅選取此 hue，Radius=0 僅排除此專案所佔用的儲存格。 ClearBadObjectList 刪除了先前的類型和顏色規則。
- GetPathArray 傳回記錄 [x,y,z]，包括原點。空數組意味著在給定當前約束的情況下沒有完整路徑。角色仍留在原地。

### 暫時排除世界上任何物體的細胞

```vb
# 暫時排除世界上任何物體的細胞
#
# 從以下路徑中排除並查詢載入的世界物件周圍的單元格的路徑，
# 由graphic和hue選擇。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # ObjType=-1 和 Color=-1 - 都是 wildcard。 Radius=0 排除所有加載項的儲存格
    # 世界，但不是NPC，也不是袋子裡的東西。
    # 清理適用於未來的請求。已經收到的path被儲存；這是一個座標數組，並且
    # 不活躍的路線。

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**參數與執行說明:**

- ObjType=-1 和 Color=-1 - 都是 wildcard。 Radius=0 排除所有加載的世界物品的單元格，但不排除 NPC 也不排除袋子中的內容。
- 清理適用於未來的請求。已經收到的path被儲存；這是座標數組，而不是活動路線。

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
