# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將自訂靜態條目新增至本機腳本狀態。數值graphic用於與pathfinder進行本地檢查障礙物；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留 legacy 值，且不會為 pathfinder 新增靜態。

## 完整語法

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## 參數

- `StaticItem` — 數字 graphic 或 legacy 文字值。
- `WorldNum` — 用於記錄或本地靜態的映射索引。
- `graphic` — ID 靜態從 `0` 到 `65535`。
- `z` — 高度。當加入到pathfinder時，該值被限制在signed byte範圍內。
- `hue` — hue;新增時，限制在`0`到`65535`的範圍內。
- `map` — 地圖索引；對於管理器處理，範圍僅限於 `0`–`255`。
- `x` — 世界X用戶統計；Integer。管理器接受目前載入的地圖內的座標。
- `y` — 世界Y用戶統計；Integer。管理器接受目前載入的地圖內的座標。

## 傳回值

積極的 ID 創建了條目。對於六參數形式，負`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID 可以傳遞給 `UO.UserStaticExists`、`UO.RemoveUserStatic` 或用於檢查/刪除 legacy 條目。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。

## 行為

- - `UO.AddUserStatic('tree', 0)` - 由於`tree`不是數字，因此將一對原始值儲存為runtime狀態中的legacy記錄；pathfinder不使用它。
- 使用數位 graphic 的兩個參數呼叫將此 graphic 的靜態加入到角色的目前座標，以及角色的 `z` 和 hue `0`。
- 六參數呼叫新增具有給定 graphic、座標、高度、hue 和地圖的靜態資料。 Pathfinding 僅在活動卡上並根據客戶端 tiledata 中的 graphic 標誌考慮它。

這些條目是腳本用戶端本地的：它們不會創建遊戲物件、發出網路請求或更改 shard 的資料。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將自訂靜態條目新增至本機腳本狀態。數值graphic用於pathfinder進行局部障礙物檢查；該物件不是在伺服器上建立的。使用未編號文字的二參數呼叫會保留 legacy 值，且不會為 pathfinder 新增靜態。此階段呼叫`GetX`、`GetY`、`GetZ`。 `NextUserStaticId`、`UserStatics` 的狀態被讀取或改變。錯誤分支拋出NativeSubrutineException：程式碼中給出了條件。 - `UO.AddUserStatic('tree', 0)` - 由於`tree`不是數字，因此將這對原始值儲存為runtime狀態中的legacy記錄；pathfinder沒有使用它。
- 使用數位 graphic 的兩個參數呼叫將此 graphic 的靜態加入到角色的目前座標，以及角色的 `z` 和 hue `0`。
- 六參數呼叫新增具有給定 graphic、座標、高度、hue 和地圖的靜態資料。 Pathfinding 僅在活動卡上並根據客戶端 tiledata 中的 graphic 標誌考慮它。

這些條目是腳本用戶端本地的：它們不會創建遊戲物件、發出網路請求或更改 shard 的資料。

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 3. AddUserStatic

`AddUserStatic` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`AddUserStatic`。 `NextUserStaticId`、`UserStatics` 的狀態被讀取或改變。

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `AddUserStatic`.

#### 4. AddUserStatic

`AddUserStatic` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `AddUserStatic`.

#### 5. GetX

`GetX` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 6. GetY

`GetY` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 7. GetZ

`GetZ` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

#### 8. AddUserStatic

`AddUserStatic` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`AddUserStatic`。

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AddUserStatic`.

外部指令的結果：所建立記錄的正ID。對於六參數形式，負`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID 可以傳遞給 `UO.UserStaticExists`、`UO.RemoveUserStatic` 或用於檢查/刪除 legacy 條目。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。


## 範例

### 將此對儲存為 legacy-data；文字 StaticItem 不會對 pathfinder 造成障礙。

```vb
# 將此對儲存為 legacy-data；文字 StaticItem 不會對 pathfinder 造成障礙。
#
# 將自訂靜態條目新增至本機腳本狀態。數值graphic用於與pathfinder進行本地檢查障礙物；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留 legacy 值，且不會為
# pathfinder 新增靜態。
#
# 積極的 ID 創建了條目。對於六參數形式，負`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID 可以傳遞給
# `UO.UserStaticExists`、`UO.RemoveUserStatic` 或用於檢查/刪除 legacy 條目。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。

SUB Main()
    # 將此對儲存為 legacy-data；文字 StaticItem 不會對 pathfinder 造成障礙。

    # 將此對儲存為 legacy-data；文字 StaticItem 不會對 pathfinder 造成障礙。
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**參數與執行說明:**

- 將此對儲存為 legacy-data；文字 StaticItem 不會對 pathfinder 造成障礙。

### 數位 graphic 將會加入到目前地圖上的角色位置。

```vb
# 數位 graphic 將會加入到目前地圖上的角色位置。
#
# 將自訂靜態條目新增至本機腳本狀態。數值graphic用於與pathfinder進行本地檢查障礙物；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留 legacy 值，且不會為
# pathfinder 新增靜態。
#
# 積極的 ID 創建了條目。對於六參數形式，負`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID 可以傳遞給
# `UO.UserStaticExists`、`UO.RemoveUserStatic` 或用於檢查/刪除 legacy 條目。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。

SUB Main()
    # 數位 graphic 將會加入到目前地圖上的角色位置。

    # 數位 graphic 將會加入到目前地圖上的角色位置。
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**參數與執行說明:**

- 數位 graphic 將會加入到目前地圖上的角色位置。

### 明確新增本機 static graphic 到指定位置和指定對映。

```vb
# 明確新增本機 static graphic 到指定位置和指定對映。
#
# 將自訂靜態條目新增至本機腳本狀態。數值graphic用於與pathfinder進行本地檢查障礙物；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留 legacy 值，且不會為
# pathfinder 新增靜態。
#
# 積極的 ID 創建了條目。對於六參數形式，負`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID 可以傳遞給
# `UO.UserStaticExists`、`UO.RemoveUserStatic` 或用於檢查/刪除 legacy 條目。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。

SUB Main()
    # 明確新增本機 static graphic 到指定位置和指定對映。

    # 明確新增本機 static graphic 到指定位置和指定對映。
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**參數與執行說明:**

- 明確新增本機 static graphic 到指定位置和指定對映。

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
