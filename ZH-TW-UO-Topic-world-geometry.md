[Українська](UO-Topic-world-geometry) · [Русский](RU-UO-Topic-world-geometry) · [English](EN-UO-Topic-world-geometry) · [Deutsch](DE-UO-Topic-world-geometry) · [Français](FR-UO-Topic-world-geometry) · [Italiano](IT-UO-Topic-world-geometry) · [Español](ES-UO-Topic-world-geometry) · [繁體中文](ZH-TW-UO-Topic-world-geometry) · [日本語](JA-UO-Topic-world-geometry) · [한국어](KO-UO-Topic-world-geometry)

# 世界與幾何

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

座標、距離、視線、越野能力和地圖資料。取得路線在Movement中單獨描述。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| X / Y / Z | [UO.GetX](ZH-TW-UO-Topic-world-geometry#uo-getx) · [UO.GetY](ZH-TW-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](ZH-TW-UO-Topic-world-geometry#uo-getz) |
| Distance | [UO.GetDistance](ZH-TW-UO-Topic-world-geometry#uo-getdistance) · [UO.Dist](ZH-TW-UO-Topic-world-geometry#uo-dist) |
| LOS | [UO.CheckLOS](ZH-TW-UO-Topic-world-geometry#uo-checklos) · [UO.LOSOptions](ZH-TW-UO-Topic-world-geometry#uo-losoptions) |
| World Number | [UO.WorldNum](ZH-TW-UO-Topic-world-geometry-Part-2#uo-worldnum) |
| World Cells | [UO.GetWorldCell](ZH-TW-UO-Topic-world-geometry#uo-getworldcell) · [UO.GetWorldTilesArray](ZH-TW-UO-Topic-world-geometry#uo-getworldtilesarray) |
| Passability | [UO.IsWorldCellPassable](ZH-TW-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.GetNextStepZ](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz) |
| Surface Z | [UO.GetSurfaceZ](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez) |
| Map Cells | [UO.GetMapCell](ZH-TW-UO-Topic-world-geometry#uo-getmapcell) |
| Land Tiles | [UO.GetLandTileAt](ZH-TW-UO-Topic-world-geometry#uo-getlandtileat) · [UO.GetLandTileData](ZH-TW-UO-Topic-world-geometry#uo-getlandtiledata) · [UO.GetLandTilesArray](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarray) · [UO.GetLandTilesArrayEx](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarrayex) |
| Static Tiles | [UO.GetStaticTileAt](ZH-TW-UO-Topic-world-geometry#uo-getstatictileat) · [UO.GetStaticTileData](ZH-TW-UO-Topic-world-geometry#uo-getstatictiledata) · [UO.GetStaticTiles](ZH-TW-UO-Topic-world-geometry#uo-getstatictiles) · [UO.GetStaticTilesArray](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarray) · [UO.GetStaticTilesArrayEx](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarrayex) |
| Tile Flags | [UO.GetTileFlags](ZH-TW-UO-Topic-world-geometry#uo-gettileflags) · [UO.ConvertIntegerToFlags](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags) |
| Tile Height | [UO.GetTileHeight](ZH-TW-UO-Topic-world-geometry#uo-gettileheight) |
| Tile Layer | [UO.GetTileLayer](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer) |
| Tile Name | [UO.GetTileName](ZH-TW-UO-Topic-world-geometry#uo-gettilename) |
| Water Tiles | [UO.IsWaterTile](ZH-TW-UO-Topic-world-geometry#uo-iswatertile) |
| Tree Tiles | [UO.IsTreeTile](ZH-TW-UO-Topic-world-geometry#uo-istreetile) |
| Mine Tiles | [UO.IsMineTile](ZH-TW-UO-Topic-world-geometry#uo-isminetile) |

<a id="все-команды-темы"></a>
## 所有主題命令

### X / Y / Z

[UO.X](ZH-TW-UO-Topic-world-geometry-Part-2#uo-x) · [UO.Y](ZH-TW-UO-Topic-world-geometry-Part-2#uo-y) · [UO.Z](ZH-TW-UO-Topic-world-geometry-Part-2#uo-z) · [UO.GetX](ZH-TW-UO-Topic-world-geometry#uo-getx) · [UO.GetY](ZH-TW-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](ZH-TW-UO-Topic-world-geometry#uo-getz)

### 距離

[UO.Dist](ZH-TW-UO-Topic-world-geometry#uo-dist) · [UO.GetDistance](ZH-TW-UO-Topic-world-geometry#uo-getdistance)

### LOS

[UO.CheckLOS](ZH-TW-UO-Topic-world-geometry#uo-checklos) · [UO.LOSOptions](ZH-TW-UO-Topic-world-geometry#uo-losoptions)

### 世界號碼

[UO.WorldNum](ZH-TW-UO-Topic-world-geometry-Part-2#uo-worldnum) · [UO.GetWorldNum](ZH-TW-UO-Topic-world-geometry#uo-getworldnum)

### 世界細胞/透過性

[UO.GetWorldCell](ZH-TW-UO-Topic-world-geometry#uo-getworldcell) · [UO.GetMapCell](ZH-TW-UO-Topic-world-geometry#uo-getmapcell) · [UO.IsWorldCellPassable](ZH-TW-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.GetSurfaceZ](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez) · [UO.GetNextStepZ](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz) · [UO.GetWorldTilesArray](ZH-TW-UO-Topic-world-geometry#uo-getworldtilesarray)

### 地磚

[UO.GetLandscapeTile](ZH-TW-UO-Topic-world-geometry#uo-getlandscapetile) · [UO.GetLandTileAt](ZH-TW-UO-Topic-world-geometry#uo-getlandtileat) · [UO.GetLandTileData](ZH-TW-UO-Topic-world-geometry#uo-getlandtiledata) · [UO.GetLandTilesArray](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarray) · [UO.GetLandTilesArrayEx](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarrayex)

### 靜態磁磚

[UO.GetStaticArt](ZH-TW-UO-Topic-world-geometry#uo-getstaticart) · [UO.GetStaticTileAt](ZH-TW-UO-Topic-world-geometry#uo-getstatictileat) · [UO.GetStaticTileData](ZH-TW-UO-Topic-world-geometry#uo-getstatictiledata) · [UO.GetStaticTiles](ZH-TW-UO-Topic-world-geometry#uo-getstatictiles) · [UO.GetStaticTilesArray](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarray) · [UO.GetStaticTilesArrayEx](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [UO.ReadStaticsXY](ZH-TW-UO-Topic-world-geometry#uo-readstaticsxy) · [UO.PrivateGetTile](ZH-TW-UO-Topic-world-geometry#uo-privategettile) · [UO.GetTileXYM](ZH-TW-UO-Topic-world-geometry#uo-gettilexym) · [UO.GetLayerCount](ZH-TW-UO-Topic-world-geometry#uo-getlayercount)

### 磁磚屬性

[UO.GetTileFlags](ZH-TW-UO-Topic-world-geometry#uo-gettileflags) · [UO.GetTileHeight](ZH-TW-UO-Topic-world-geometry#uo-gettileheight) · [UO.GetTileLayer](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer) · [UO.GetTileName](ZH-TW-UO-Topic-world-geometry#uo-gettilename) · [UO.IsWaterTile](ZH-TW-UO-Topic-world-geometry#uo-iswatertile) · [UO.IsTreeTile](ZH-TW-UO-Topic-world-geometry#uo-istreetile) · [UO.IsMineTile](ZH-TW-UO-Topic-world-geometry#uo-isminetile) · [UO.ConvertIntegerToFlags](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags)

### 客戶統計

[UO.AddUserStatic](ZH-TW-UO-Topic-world-geometry#uo-adduserstatic) · [UO.ClearUserStatics](ZH-TW-UO-Topic-world-geometry#uo-clearuserstatics) · [UO.GetUserStatic](ZH-TW-UO-Topic-world-geometry#uo-getuserstatic) · [UO.GetUserStatics](ZH-TW-UO-Topic-world-geometry#uo-getuserstatics) · [UO.RemoveUserStatic](ZH-TW-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [UO.UserStaticExists](ZH-TW-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetDistance

[參數、結果及所有場景](ZH-TW-UO-Topic-world-geometry#uo-getdistance)

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.IsWorldCellPassable

[參數、結果及所有場景](ZH-TW-UO-Topic-world-geometry#uo-isworldcellpassable)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## 參考章節

[1](ZH-TW-UO-Topic-world-geometry) · [2](ZH-TW-UO-Topic-world-geometry-Part-2)

## 完整指令說明

---

<a name="uo-adduserstatic"></a>
## UO.AddUserStatic

[Українська](UO-Topic-world-geometry#uo-adduserstatic) · [Русский](RU-UO-Topic-world-geometry#uo-adduserstatic) · [English](EN-UO-Topic-world-geometry#uo-adduserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uo-adduserstatic) · [Français](FR-UO-Topic-world-geometry#uo-adduserstatic) · [Italiano](IT-UO-Topic-world-geometry#uo-adduserstatic) · [Español](ES-UO-Topic-world-geometry#uo-adduserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-adduserstatic) · [日本語](JA-UO-Topic-world-geometry#uo-adduserstatic) · [한국어](KO-UO-Topic-world-geometry#uo-adduserstatic)

<a name="uo-adduserstatic-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

將自訂靜態條目新增至本機腳本狀態。數字graphic用於探路器進行局部障礙物檢查；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留舊值，並且不會在路徑查找器中新增靜態。

<a name="uo-adduserstatic-參數"></a>
### 參數

- `StaticItem` — 數字 graphic 或舊文字值。
- `WorldNum` - 用於記錄或本地靜態的卡片的索引。
- `graphic` — ID 從 `0` 到 `65535` 靜態。
- `z`——高度。当添加到探路器时，该值被限制在带符号byte的范围内。
- `hue` - hue；添加時，限制在`0`到`65535`的範圍內。
- `map` — 地圖索引；對於管理器處理，範圍僅限於`0`–`255`。
- `x` — 世界 X 用戶統計數據； int。管理器接受目前載入的地圖內的座標。
- `y` — 世界 Y 用戶統計數據； int。管理器接受目前載入的地圖內的座標。

<a name="uo-adduserstatic-傳回值"></a>
### 傳回值

已建立條目的正ID。對於六參數形式，負的`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID可以傳遞給`UO.UserStaticExists`、`UO.RemoveUserStatic`或用於檢查/刪除舊記錄。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。

<a name="uo-adduserstatic-行為"></a>
### 行為

- - `UO.AddUserStatic('tree', 0)` - 由於`tree`不是數字，因此在運行時狀態中保存一對原始值作為遺留記錄；探路者不使用它。
- 使用數字 graphic 的兩個參數呼叫會將 graphic 的靜態加到角色的目前座標，以及角色的 `z` 和 hue `0`。
- 六參數呼叫增加一個帶有給定 graphic、座標、海拔、hue 和地圖的靜態資料。尋路僅在活動地圖上並根據客戶端圖塊資料中的graphic標誌考慮它。

這些條目是腳本用戶端本地的：它們不會建立遊戲物件、發出網路請求或修改分片資料。

<a name="uo-adduserstatic-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-adduserstatic-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-adduserstatic-1將這對儲存為遺留資料文字staticitem不會對探路者造成障礙---直接腳本"></a>
#### 1。將這對儲存為遺留資料；文字StaticItem不會對探路者造成障礙。 - 直接腳本

**參數與執行流程：**

- 將這對儲存為遺留資料；文字StaticItem不會對探路者造成障礙。

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="uo-adduserstatic-2數字graphic將會加入到角色在目前地圖上的位置---腳本功能"></a>
#### 2。數字graphic將會加入到角色在目前地圖上的位置。 - 腳本功能

**參數與執行流程：**

- 數字graphic將會加入到角色在目前地圖上的位置。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="uo-adduserstatic-3明確新增本地靜態graphic到指定位置和指定地圖---腳本類"></a>
#### 3。明確新增本地靜態graphic到指定位置和指定地圖。 - 腳本類

**參數與執行流程：**

- 明確新增本地靜態graphic到指定位置和指定地圖。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

---

<a name="uo-checklos"></a>
## UO.CheckLOS

[Українська](UO-Topic-world-geometry#uo-checklos) · [Русский](RU-UO-Topic-world-geometry#uo-checklos) · [English](EN-UO-Topic-world-geometry#uo-checklos) · [Deutsch](DE-UO-Topic-world-geometry#uo-checklos) · [Français](FR-UO-Topic-world-geometry#uo-checklos) · [Italiano](IT-UO-Topic-world-geometry#uo-checklos) · [Español](ES-UO-Topic-world-geometry#uo-checklos) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-checklos) · [日本語](JA-UO-Topic-world-geometry#uo-checklos) · [한국어](KO-UO-Topic-world-geometry#uo-checklos)

<a name="uo-checklos-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。

<a name="uo-checklos-參數"></a>
### 參數

- `Xfrom` — 來源 X：0..65535。
- `Yfrom` — 來源 Y：0..65535。
- `Zfrom` — 初始Z、int。
- `Xto` - 結束 X：0..65535。
- `Yto` - 結束 Y：0..65535。
- `Zto` — 最終Z、int。
- `WorldNum` — 0..255。非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.

<a name="uo-checklos-傳回值"></a>
### 傳回值

int 1 — 局部光線已到達 X/Y，最終高度與 Zto 的差異不超過 20； 0—無效座標、障礙物或檢查限制。

<a name="uo-checklos-行為"></a>
### 行為

- 光束使用 Bresenham 演算法傳播，最大步長為 4096。在每個單元格上，都會考慮BadLocations、CheckWorldStep 和返回的高度。
- 當LosOptions != 0 另外使用CheckLosCell時；位 0x100 檢查對角線兩側的正方形。本機幾何檢查不會驗證特定於伺服器的LOS規則，並且不會移動任何內容。
- 次要byte（值＆0xFF）選擇演算法1..4；CheckLosCell中次byte的其他值使用3演算法。演算法1/2阻擋牆壁和不可通行，3另外NoShoot，4僅使用0x200啟用NoShoot，僅使用0x400P18⟧。位元0x100也檢查每個對角波束步長的兩側單元是否有任何選定的演算法。 value=0 禁用額外的 CheckLosCell/對角線檢查，但 BadLocations 和 CheckWorldStep 保留。例如4+0x100+0x200+0x400選擇具有三個標誌的自訂； setter 保留原始的int，而不是標準化演算法。
- 非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.
- CheckLosCell 繞過一個單元格的載入陸地/靜態/多/項目。具有ABS的不可逾越的土地塊(rayZ-land.Z)<=20。靜態/多/項目標誌僅適用於圖塊範圍。Z-2 .. tile.Z+max(1,Height)+2;在檢查 Wall/Impassable/ 之前跳過允許的自訂窗口NoShoot。光束 X/Y 使用 Bresenham，最大 4096 步驟； Z 從表面獲取 CheckWorldStep，不插值到Zto，最終的高度公差為 20.

<a name="uo-checklos-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-checklos-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-checklos-1目前儲存格上的行---直接腳本"></a>
#### 1。目前儲存格上的行 - 直接腳本

**參數與執行流程：**

- 相同的點在可接受的 X/Y/地圖範圍內通過。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="uo-checklos-2檢查相鄰單元格---腳本函數"></a>
#### 2。檢查相鄰單元格 - 腳本函數

**參數與執行流程：**

- 從本地地圖讀取相鄰單元格的高度和滲透率。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="uo-checklos-3座標無效腳本類"></a>
#### 3。座標無效－腳本類

**參數與執行流程：**

- 負 X 被拒絕，結果為 0，而不透過映射。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

---

<a name="uo-clearuserstatics"></a>
## UO.ClearUserStatics

[Українська](UO-Topic-world-geometry#uo-clearuserstatics) · [Русский](RU-UO-Topic-world-geometry#uo-clearuserstatics) · [English](EN-UO-Topic-world-geometry#uo-clearuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uo-clearuserstatics) · [Français](FR-UO-Topic-world-geometry#uo-clearuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uo-clearuserstatics) · [Español](ES-UO-Topic-world-geometry#uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-clearuserstatics) · [日本語](JA-UO-Topic-world-geometry#uo-clearuserstatics) · [한국어](KO-UO-Topic-world-geometry#uo-clearuserstatics)

<a name="uo-clearuserstatics-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearUserStatics();
```

刪除所有使用者靜態運行時條目和本機靜態管理器物件。

<a name="uo-clearuserstatics-參數"></a>
### 參數

沒有參數。

<a name="uo-clearuserstatics-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-clearuserstatics-行為"></a>
### 行為

- State.UserStatics和管理器物件被清除。上傳的地圖檔案和真實伺服器項目不會被刪除。

<a name="uo-clearuserstatics-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearuserstatics-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有使用者靜態運行時條目和本機靜態管理器物件。

```csharp
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 在目前儲存格上新增本機靜態，然後刪除所有自訂靜態。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="uo-clearuserstatics-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

---

<a name="uo-convertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Українська](UO-Topic-world-geometry#uo-convertintegertoflags) · [Русский](RU-UO-Topic-world-geometry#uo-convertintegertoflags) · [English](EN-UO-Topic-world-geometry#uo-convertintegertoflags) · [Deutsch](DE-UO-Topic-world-geometry#uo-convertintegertoflags) · [Français](FR-UO-Topic-world-geometry#uo-convertintegertoflags) · [Italiano](IT-UO-Topic-world-geometry#uo-convertintegertoflags) · [Español](ES-UO-Topic-world-geometry#uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags) · [日本語](JA-UO-Topic-world-geometry#uo-convertintegertoflags) · [한국어](KO-UO-Topic-world-geometry#uo-convertintegertoflags)

<a name="uo-convertintegertoflags-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

將圖塊標誌的數字遮罩解析為枚舉名稱TileFlag的陣列。

<a name="uo-convertintegertoflags-參數"></a>
### 參數

- `Group` - int：僅1或2啟用轉換；任何其他值都會導致空數組。
- `Value` — Arg 轉換為有符號 32 位元 int 的掩碼，然後橋通往 ulong。對於高 64 位元標誌，此形式不保留完整遮罩。

<a name="uo-convertintegertoflags-傳回值"></a>
### 傳回值

名為非零 TileFlag 的字串數組，其位元完全存在於遮罩中。遮罩 0 產生一個空數組。

<a name="uo-convertintegertoflags-行為"></a>
### 行為

- 組1和2使用相同的Enum.GetValues<TileFlag>而不是不同的目錄。這是局部掩模變換；不請求tiledata。
- API註冊使用object？ ，但Arg(1)調度程序發送int。當轉換為 ulong 時，負 int 符號擴展。 GetTileFlags 也只傳回已簽署的 int 的低 32 位元：此相容對不提供完整的 64 位元tiledata 合約。

<a name="uo-convertintegertoflags-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-convertintegertoflags-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-convertintegertoflags-1空遮罩---直接腳本"></a>
#### 1。空遮罩 - 直接腳本

**參數與執行流程：**

- 掩碼0中不存在非零標誌。

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-2低位元遮罩---腳本函數"></a>
#### 2。低位元遮罩 - 腳本函數

**參數與執行流程：**

- 此陣列包含所選遮罩的真實姓名TileFlag。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-3无效组---脚本类"></a>
#### 3。无效组 - 脚本类

**參數與執行流程：**

- 此指令不接受群組0，並傳回空數組。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-dist"></a>
## UO.Dist

[Українська](UO-Topic-world-geometry#uo-dist) · [Русский](RU-UO-Topic-world-geometry#uo-dist) · [English](EN-UO-Topic-world-geometry#uo-dist) · [Deutsch](DE-UO-Topic-world-geometry#uo-dist) · [Français](FR-UO-Topic-world-geometry#uo-dist) · [Italiano](IT-UO-Topic-world-geometry#uo-dist) · [Español](ES-UO-Topic-world-geometry#uo-dist) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-dist) · [日本語](JA-UO-Topic-world-geometry#uo-dist) · [한국어](KO-UO-Topic-world-geometry#uo-dist)

<a name="uo-dist-c-簽章"></a>
### C# 簽章

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

計算兩個世界點之間的像元距離：X 和 Y 之間的最大絕對差。

<a name="uo-dist-參數"></a>
### 參數

- `Xfrom` — 起點的 X 座標。
- `Yfrom` — 起點的 Y 座標。
- `Xto` — X 分配座標。
- `Yto` — Y 分配座標。

<a name="uo-dist-傳回值"></a>
### 傳回值

int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。

<a name="uo-dist-行為"></a>
### 行為

- 僅計算座標：沒有批次，沒有等待，沒有地圖加載，沒有障礙物檢查，沒有Z，也沒有世界地圖。團隊不尋找可行的路線，也不保證目標的實現。這些點必須屬於同一座標系；避開障礙物可以延長道路。
- 所有四個參數都是必需的。發送記錄範圍 0..65535 內的世界座標 int。 object？簽名中的 表示通用適配器，而不是該商品的ID。這些指令沒有預設值、箱子內的座標、第五個Z和一個物件的重載。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

<a name="uo-dist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-dist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="uo-dist-1直接計算-直接腳本"></a>
#### 1。直接計算-直接腳本

**參數與執行流程：**

- 由(100,100)到(103,104)：絕對差為3和4，最大為4。主要回報int4。
- int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

```csharp
return UO.Dist(100,100,103,104);
```

<a name="uo-dist-2正確檢查結果是腳本的功能"></a>
#### 2。正確檢查結果是腳本的功能

**參數與執行流程：**

- 由(100,100)到(101,99)的距離是1。距離<=2的單獨比較給出true=1。 Main回傳「1:1」：第一個單位是距離，第二個單位是比較的邏輯結果。
- int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="uo-dist-3完整腳本解析-腳本類"></a>
#### 3。完整腳本解析-腳本類

**參數與執行流程：**

- UO.Dist 回傳4。 RebuildTileDistance透過Abs計算差異，比較並傳回較大的值，4也是如此。主要返回“4:4”。該助手在範例中完整顯示，並且不是另一個引擎命令。
- int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getdistance"></a>
## UO.GetDistance

[Українська](UO-Topic-world-geometry#uo-getdistance) · [Русский](RU-UO-Topic-world-geometry#uo-getdistance) · [English](EN-UO-Topic-world-geometry#uo-getdistance) · [Deutsch](DE-UO-Topic-world-geometry#uo-getdistance) · [Français](FR-UO-Topic-world-geometry#uo-getdistance) · [Italiano](IT-UO-Topic-world-geometry#uo-getdistance) · [Español](ES-UO-Topic-world-geometry#uo-getdistance) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getdistance) · [日本語](JA-UO-Topic-world-geometry#uo-getdistance) · [한국어](KO-UO-Topic-world-geometry#uo-getdistance)

<a name="uo-getdistance-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

根據最大 X/Y 差異測量單元格中的距離。這是沒有尋路的幾何估計。

<a name="uo-getdistance-參數"></a>
### 參數

- `id` — 一個參數：serial 或載入物件的別名，也就是您想要取得的距離。
- `ObjID` — 一個參數：serial 或載入物件的別名，也就是您想要取得的距離。
- `x` — 兩個參數：世界目的地。開頭是GetX(self)、GetY(self)。
- `y` — 兩個參數：世界目的地。開頭是GetX(self)、GetY(self)。
- `id1` - 三參數形式 - serial/座標作為原點的物件的別名。
- `x1` — 四參數形式，原點座標。此形式不需要任何物件。
- `y1` — 四參數形式，原點座標。此形式不需要任何物件。
- `x2` — 在具有三/四個參數的表單中，結束座標。不要將它們與第二個物件的 serial 混淆。
- `y2` — 在具有三/四個參數的表單中，結束座標。不要將它們與第二個物件的 serial 混淆。

<a name="uo-getdistance-傳回值"></a>
### 傳回值

int - max(abs(x2-x1), abs(y2-y1))：到相鄰單元格的水平、垂直和對角線距離為1。不考慮高度Z和障礙物。對於未知的serial，單一參數形式傳回0；對於沒有字元的現有物件 - 65535。對於未知的 id1，三參數形式使用 (0,0)，因此首先檢查 Exists(id1)。

<a name="uo-getdistance-行為"></a>
### 行為

- 單物件形式使用目前 World.RangeSize 範圍中心和移動生物步驟佇列中的最後一個位置。在移動過程中，結果可能與 GetX/GetY 的計算結果不同。
- 座標表格與傳遞的數字一起使用。對於遊戲座標，使用範圍0..65535；不支援極端 int 值和差異溢出座標。
- 團隊不承諾目標一定能夠達成。要移動，您需要 MoveXY/NewMoveXY 並檢查其結果；牆壁可以使實際路徑更長。

<a name="uo-getdistance-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getdistance-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetDistance("lasttarget");
UO.Print("GetDistance: " + Convert.ToString(result));
```

<a name="uo-getdistance-1檢查目標範圍---直接腳本"></a>
#### 1。檢查目標範圍 - 直接腳本

**參數與執行流程：**

- 目标是serial，而不是type。 Exists 檢查可防止未知物體的零被誤認為是近距離目標。
- distance<=2 檢查 X/Y 範圍。可見性和透過性分別進行檢查。

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdistance-2兩點之間的距離---腳本函數"></a>
#### 2。兩點之間的距離 - 腳本函數

**參數與執行流程：**

- x1=100，y1=200，x2=103，y2=204。差別是3和4。
- 結果是4，不是7，也不是歐幾裡得5。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

<a name="uo-getdistance-3從物件和角色開始---腳本類"></a>
#### 3。從物件和角色開始 - 腳本類

**參數與執行流程：**

- 兩個 x/y 參數使用 self 的目前位置。三個參數 id1/x2/y2 讓您明確指定起始物件。
- 在恆定位置，兩個量都等於 3。座標必須保持在地圖邊界內。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```

---

<a name="uo-getlandtileat"></a>
## UO.GetLandTileAt

[Українська](UO-Topic-world-geometry#uo-getlandtileat) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtileat) · [English](EN-UO-Topic-world-geometry#uo-getlandtileat) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtileat) · [Français](FR-UO-Topic-world-geometry#uo-getlandtileat) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtileat) · [Español](ES-UO-Topic-world-geometry#uo-getlandtileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtileat) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtileat) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtileat)

<a name="uo-getlandtileat-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLandTileAt(object? arg0, object? arg1);
dynamic UO.GetLandTileAt(object? arg0, object? arg1, object? arg2);
```

傳回所選單元格的擴充土地記錄。

<a name="uo-getlandtileat-參數"></a>
### 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

<a name="uo-getlandtileat-傳回值"></a>
### 傳回值

一筆記錄的11字段數組；索引以 0 開頭：

- `[0] kind` — string：「陸地」、「靜態」或「object」。
- `[1] serial` - int：serial動態項；對於陸地/靜態是0。
- `[2] graphic` - int：type 圖形。
- `[3] x`, `[4] y` — int：單元格的世界座標。
- `[5] z` - int：世界上底面的高度。
- `[6] hue` - int：顏色，靠近地面0。
- `[7] flags` - int：tiledata 標誌的低 32 位。
- `[8] name` - string：來自tiledata的名稱。
- `[9] layer` - int：來自tiledata的設備層，靠近地面0；不是靜態索引。
- `[10] height` - int：距tiledata的高度graphic，近地面0；不是座標Z。

空數組`[]`表示沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的索引也會產生`[]`；索引溢位不會選擇其他人的條目。

<a name="uo-getlandtileat-行為"></a>
### 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。

<a name="uo-getlandtileat-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlandtileat-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtileat-1分別讀取typez和圖層---直接腳本"></a>
#### 1。分別讀取type、Z和圖層 - 直接腳本

**參數與執行流程：**

- x/y——字元位置；卡片會自動降低並被選擇。對於GetStaticTileAt索引=0表示第一個條目。
- [2]、[5]、[9]欄位意義不同；檢查11的長度後，所有內容都是唯讀的。

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-2取得姓名和身高graphic---腳本函數"></a>
#### 2。取得姓名和身高graphic - 腳本函數

**參數與執行流程：**

- 使用相同的座標；GetStaticTileAt 讀取索引 =0。
- tile[8] 是標題字串，tile[10] 是tiledata 的高度尺寸，而不是Z 基礎。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-3透過type和座標準備目標-場景類"></a>
#### 3。透過type和座標準備目標-場景類

**參數與執行流程：**

- WaitTargetTile 從字段2…5 接收graphic、x、y、z。
- 這只是為下一個目標做準備。此範例不會觸發工具或咒語。對於靜態數據，serial=0 不應作為項目的 ID 傳遞。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtiledata"></a>
## UO.GetLandTileData

[Українська](UO-Topic-world-geometry#uo-getlandtiledata) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtiledata) · [English](EN-UO-Topic-world-geometry#uo-getlandtiledata) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtiledata) · [Français](FR-UO-Topic-world-geometry#uo-getlandtiledata) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtiledata) · [Español](ES-UO-Topic-world-geometry#uo-getlandtiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtiledata) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtiledata) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtiledata)

<a name="uo-getlandtiledata-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

從tiledata讀取擴展的土地參考記錄。

<a name="uo-getlandtiledata-參數"></a>
### 參數

- `Tile` 是一個 Graphic/type 條目，而不是 serial，也不是單元格內的索引。土地表由球隊名稱本身選擇。

<a name="uo-getlandtiledata-傳回值"></a>
### 傳回值

有效 graphic 的 7 欄位數組。除名稱 (string) 之外的所有欄位 int：

- `[0] graphic` — graphic/type 記錄。
- `[1] flags` — 低位 32 標誌位。
- `[2] name` - 來自tiledata的名稱（string）。
- `[3] texId` - ID 地面紋理。
- `[4] wet` — 1 如果安裝濕式，否則 0.
- 若無法通行則`[5] impassable` — 1，否則0。
- 若noDiagonal，則`[6] noDiagonal` — 1，否則0。

對於無效的graphic，沒有引用屬性：傳回一個短數組`[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal 記錄或物件清單。

<a name="uo-getlandtiledata-行為"></a>
### 行為

- 該指令讀取tiledata，且不需要世界上具有該graphic的項目。標誌描述資源；結果不會取代完整的路由檢查。

<a name="uo-getlandtiledata-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlandtiledata-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtiledata-1讀取條目名稱---直接腳本"></a>
#### 1。讀取條目名稱 - 直接腳本

**參數與執行流程：**

- Tile 是所選表格的數字 graphic。
- data[2] 包含名稱。長度檢查將完整條目與無效graphic的短條目分開。

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-2檢查單一布林標誌---腳本函數"></a>
#### 2。檢查單一布林標誌 - 腳本函數

**參數與執行流程：**

- data[5] 是一個單獨的不可存取欄位：1（滿足條件），0（不滿足條件）。
- 此檢查不考慮單元格中的其他物件或角色的能力。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-3列印graphic和通用標誌掩碼-腳本類"></a>
#### 3。列印graphic和通用標誌掩碼-腳本類

**參數與執行流程：**

- data[0]重複發送的graphic，data[1]是通用標誌掩碼。
- 遮罩可以同時包含多個位元；它的數值不是serial。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtilesarray"></a>
## UO.GetLandTilesArray

[Українська](UO-Topic-world-geometry#uo-getlandtilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtilesarray) · [English](EN-UO-Topic-world-geometry#uo-getlandtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getlandtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getlandtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtilesarray)

<a name="uo-getlandtilesarray-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLandTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

在長方形中搜尋graphic/type處的土地圖塊。

<a name="uo-getlandtilesarray-參數"></a>
### 參數

- `Xmin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Xmax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `WorldNum` — 地圖/構面 0..255；使用UO.WorldNum()。另一個映射給出了一個空數組。如果映射在區塊之間發生變化，則部分結果將被丟棄。
- `TileType` - 一塊 graphic/type 方塊，通常為 0..65535；這不是serial。 0 是確切的 graphic 0，-1 不代表任何 type。不匹配的 type 會給出空白結果。

<a name="uo-getlandtilesarray-傳回值"></a>
### 傳回值

條目數組 [graphic, X, Y, Z];所有字段int。 graphic - 地球的type，Z - 地球的基礎。沒有符合項：空數組。數量是ArrayLength(結果)，而不是結果本身。索引以 0 開頭。這不是 bool、serial 或 Pascal 記錄；沒有第七個輸出參數。

<a name="uo-getlandtilesarray-行為"></a>
### 行為

- 讀取本地資料。搜尋不會變更 FindItem/FindCount，且不會執行移動、目標或網路指令。
- 順序：X 升序，X - Y 內升序。一個單元格的記錄保留了橋接的順序；它不按距離或高度排序。
- 搜尋以最多 32 個單元的區塊處理，軟預算約為 1 毫秒。兩次服務之間會檢查取消情況。複雜的單元格或冷讀可能會超出預算。最好劃分一個大的區域；世界可以在閱讀中改變。

<a name="uo-getlandtilesarray-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlandtilesarray-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarray-1搜尋字元附近---直接腳本"></a>
#### 1。搜尋字元附近 - 直接腳本

**參數與執行流程：**

- x/y — 位置 self，map — 目前地圖。區域3×3包括邊界。在Ex中，兩個type以正常形式一被傳送。更改範例以適合您的資源；這是一個 graphic，而不是 ID 物件。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarray-2重新排列角度和所有欄位的輸出---腳本功能"></a>
#### 2。重新排列角度和所有欄位的輸出 - 腳本功能

**參數與執行流程：**

- 區域2×2從較大角度轉移到較小角度。演算法本身對邊界進行標準化。 row - 一筆記錄； PrintTile 被完整聲明，僅格式化數字，不移動任何內容。 graphic - type，x/y - 座標，z - 高度，hue - 顏色。對於土地，傳遞條件hue=0：土地記錄中沒有顏色欄位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtilesarray-3具有重試限制的重新輪詢---腳本類"></a>
#### 3。具有重試限制的重新輪詢 - 腳本類

**參數與執行流程：**

- 一個儲存格的搜尋次數不超過 3 次；嘗試之間WaitAsync(250)。每次呼叫都會建立一個新結果。零長度意味著現在沒有匹配項，而不是該物件從伺服器永久遺失。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtilesarrayex"></a>
## UO.GetLandTilesArrayEx

[Українська](UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [English](EN-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Français](FR-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Español](ES-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtilesarrayex)

<a name="uo-getlandtilesarrayex-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLandTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

在長方形中搜尋graphic/type處的土地圖塊。

<a name="uo-getlandtilesarrayex-參數"></a>
### 參數

- `Xmin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Xmax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `WorldNum` — 地圖/構面 0..255；使用UO.WorldNum()。另一個映射給出了一個空數組。如果映射在區塊之間發生變化，則部分結果將被丟棄。
- `TileTypes` — 数值数组graphic/type；每个匹配的type均已打开。重複type不會重複條目。標量也被視為 1 type。空数组意味着一切type；包含一个 0 的数组仅搜索 0。

<a name="uo-getlandtilesarrayex-傳回值"></a>
### 傳回值

條目數組 [graphic, X, Y, Z];所有字段int。 graphic - 地球的type，Z - 地球的基礎。沒有符合項：空數組。數量是ArrayLength(結果)，而不是結果本身。索引以 0 開頭。這不是 bool、serial 或 Pascal 記錄；沒有第七個輸出參數。

<a name="uo-getlandtilesarrayex-行為"></a>
### 行為

- 讀取本地資料。搜尋不會變更 FindItem/FindCount，且不會執行移動、目標或網路指令。
- 順序：X 升序，X - Y 內升序。一個單元格的記錄保留了橋接的順序；它不按距離或高度排序。
- 搜尋以最多 32 個單元的區塊處理，軟預算約為 1 毫秒。兩次服務之間會檢查取消情況。複雜的單元格或冷讀可能會超出預算。最好劃分一個大的區域；世界可以在閱讀中改變。

<a name="uo-getlandtilesarrayex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlandtilesarrayex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLandTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0003 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarrayex-1搜尋字元附近---直接腳本"></a>
#### 1。搜尋字元附近 - 直接腳本

**參數與執行流程：**

- x/y — 位置 self，map — 目前地圖。區域3×3包括邊界。在Ex中，兩個type以正常形式一被傳送。更改範例以適合您的資源；這是一個 graphic，而不是 ID 物件。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarrayex-2重新排列角度和所有欄位的輸出---腳本功能"></a>
#### 2。重新排列角度和所有欄位的輸出 - 腳本功能

**參數與執行流程：**

- 區域2×2從較大角度轉移到較小角度。演算法本身對邊界進行標準化。 row - 一筆記錄； PrintTile 被完整聲明，僅格式化數字，不移動任何內容。 graphic - type，x/y - 座標，z - 高度，hue - 顏色。對於土地，傳遞條件hue=0：土地記錄中沒有顏色欄位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtilesarrayex-3具有重試限制的重新輪詢---腳本類"></a>
#### 3。具有重試限制的重新輪詢 - 腳本類

**參數與執行流程：**

- 一個儲存格的搜尋次數不超過 3 次；嘗試之間WaitAsync(250)。每次呼叫都會建立一個新結果。零長度意味著現在沒有匹配項，而不是該物件從伺服器永久遺失。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandscapetile"></a>
## UO.GetLandscapeTile

[Українська](UO-Topic-world-geometry#uo-getlandscapetile) · [Русский](RU-UO-Topic-world-geometry#uo-getlandscapetile) · [English](EN-UO-Topic-world-geometry#uo-getlandscapetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandscapetile) · [Français](FR-UO-Topic-world-geometry#uo-getlandscapetile) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandscapetile) · [Español](ES-UO-Topic-world-geometry#uo-getlandscapetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandscapetile) · [日本語](JA-UO-Topic-world-geometry#uo-getlandscapetile) · [한국어](KO-UO-Topic-world-geometry#uo-getlandscapetile)

<a name="uo-getlandscapetile-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

讀取目前卡的一格的土地。

<a name="uo-getlandscapetile-參數"></a>
### 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

<a name="uo-getlandscapetile-傳回值"></a>
### 傳回值

三個int的陣列：`[0] graphic` - type 著陸； `[1] z` — 地球的世界高度； `[2] flags` —tiledata 標誌的低 32 位。如果卡片/牌不可用或沒有土地，則傳回空數組`[]`。這是一個平面記錄，而不是三個圖塊的列表。

<a name="uo-getlandscapetile-行為"></a>
### 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。

<a name="uo-getlandscapetile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlandscapetile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandscapetile-1顯示角色下方的地面---直接腳本"></a>
#### 1。顯示角色下方的地面 - 直接腳本

**參數與執行流程：**

- x/y 取自角色的位置； map=WorldNum() 選擇目前地圖。
- 在建立索引之前會檢查三個字段是否存在；土地[0] - graphic，土地[1] - Z。

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-2比較相鄰單元格的高度---腳本函數"></a>
#### 2。比較相鄰單元格的高度 - 腳本函數

**參數與執行流程：**

- x+1是相鄰單元，y和map被保留。
- deltaZ比較土地和人物。這不是通過性測試：橋樑和靜力學是分開計算的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-3讀取找到的土地的名稱---場景類"></a>
#### 3。讀取找到的土地的名稱 - 場景類

**參數與執行流程：**

- group=0選土地；土地[0] — graphic。
- GetTileName 返回文本，而 GetLandscapeTile 返回數組。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlayercount"></a>
## UO.GetLayerCount

[Українська](UO-Topic-world-geometry#uo-getlayercount) · [Русский](RU-UO-Topic-world-geometry#uo-getlayercount) · [English](EN-UO-Topic-world-geometry#uo-getlayercount) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlayercount) · [Français](FR-UO-Topic-world-geometry#uo-getlayercount) · [Italiano](IT-UO-Topic-world-geometry#uo-getlayercount) · [Español](ES-UO-Topic-world-geometry#uo-getlayercount) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlayercount) · [日本語](JA-UO-Topic-world-geometry#uo-getlayercount) · [한국어](KO-UO-Topic-world-geometry#uo-getlayercount)

<a name="uo-getlayercount-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

計算一個單元格中的非地球幾何記錄。

<a name="uo-getlayercount-參數"></a>
### 參數

- `X` — 目前地圖單元格的世界座標 X，而非 Gump 中的位置。
- `Y` — 目前地圖單元格的世界 Y 座標。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。

<a name="uo-getlayercount-傳回值"></a>
### 傳回值

int — GetStaticTiles 收到的三元組graphic/Z/hue 的數量。當前客戶端中考慮了Static、Multi、Item：多個相同高度的記錄分別進行統計。空方塊/另一張卡給0。這不是設備層數、樓層數、唯一高度數或bool。

<a name="uo-getlayercount-行為"></a>
### 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。
- 此構圖對應於ReadStaticsXY，而不是GetLayer或ObjAtLayer。該客戶端包括動態項目和多部分。

<a name="uo-getlayercount-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlayercount-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlayercount-1計算一個字元下的記錄數---直接腳本"></a>
#### 1。計算一個字元下的記錄數 - 直接腳本

**參數與執行流程：**

- count－儲存格記錄的數量；1 表示一次進入，而不是邏輯上的成功。

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

<a name="uo-getlayercount-2檢查相鄰單元格---腳本函數"></a>
#### 2。檢查相鄰單元格 - 腳本函數

**參數與執行流程：**

- 沒有記錄並不能證明土地的通過。錄音的存在也不能證明它是一面牆。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayercount-3比較兩個地圖圖層的內容---腳本類"></a>
#### 3。比較兩個地圖圖層的內容 - 腳本類

**參數與執行流程：**

- 檢查同一世界中的目前單元格和相鄰單元格。層數不是它們的高度或graphic。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```

---

<a name="uo-getmapcell"></a>
## UO.GetMapCell

[Українська](UO-Topic-world-geometry#uo-getmapcell) · [Русский](RU-UO-Topic-world-geometry#uo-getmapcell) · [English](EN-UO-Topic-world-geometry#uo-getmapcell) · [Deutsch](DE-UO-Topic-world-geometry#uo-getmapcell) · [Français](FR-UO-Topic-world-geometry#uo-getmapcell) · [Italiano](IT-UO-Topic-world-geometry#uo-getmapcell) · [Español](ES-UO-Topic-world-geometry#uo-getmapcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getmapcell) · [日本語](JA-UO-Topic-world-geometry#uo-getmapcell) · [한국어](KO-UO-Topic-world-geometry#uo-getmapcell)

<a name="uo-getmapcell-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

在一個地圖方塊中讀取graphic、高度和土地標誌。

<a name="uo-getmapcell-參數"></a>
### 參數

- `X` — 目前地圖單元格的世界座標 X，而非 Gump 中的位置。
- `Y` — 目前地圖單元格的世界 Y 座標。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。

<a name="uo-getmapcell-傳回值"></a>
### 傳回值

三個數組 int: [0] graphic/type 土地， [1] 全球的 Z 陸地基地， [2] 青少年組 32 tiledata 標誌位。無法存取的儲存格或其他卡片會導致空數組。這不是 serial, bool 或帕斯卡記錄；不要使用 .Tile/ 欄位。Z。對於字段數調用 ArrayLength(cell).

<a name="uo-getmapcell-行為"></a>
### 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。

<a name="uo-getmapcell-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getmapcell-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmapcell-1讀字下地直接腳本"></a>
#### 1。讀字下地——直接腳本

**參數與執行流程：**

- X/Y取自self，WorldNum為當前卡。單元格儲存一次呼叫的所有欄位。
- 索引以 0 開頭。 cell[1]是高度，不代表搜尋成功；在索引之前檢查空數組。

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-2比較兩個相鄰單元格---腳本函數"></a>
#### 2。比較兩個相鄰單元格 - 腳本函數

**參數與執行流程：**

- 第二次呼叫讀取東邊的方塊，兩者都使用同一張卡。
- 地面高度的差異並不能證明通過性：牆壁、靜力學和其他物體是單獨檢查的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-3比較地球的底部與平均表面---腳本類"></a>
#### 3。比較地球的底部與平均表面 - 腳本類

**參數與執行流程：**

- GetMapCell 讀取 Land.Z； GetSurfaceZ 讀取 Land.AverageZ。
- 兩個值都是高度。在傾斜的地面上，它們可能會有所不同；這不是房子地板的高度。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getnextstepz"></a>
## UO.GetNextStepZ

[Українська](UO-Topic-world-geometry#uo-getnextstepz) · [Русский](RU-UO-Topic-world-geometry#uo-getnextstepz) · [English](EN-UO-Topic-world-geometry#uo-getnextstepz) · [Deutsch](DE-UO-Topic-world-geometry#uo-getnextstepz) · [Français](FR-UO-Topic-world-geometry#uo-getnextstepz) · [Italiano](IT-UO-Topic-world-geometry#uo-getnextstepz) · [Español](ES-UO-Topic-world-geometry#uo-getnextstepz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz) · [日本語](JA-UO-Topic-world-geometry#uo-getnextstepz) · [한국어](KO-UO-Topic-world-geometry#uo-getnextstepz)

<a name="uo-getnextstepz-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

計算指定方向下一步的估計高度。

<a name="uo-getnextstepz-參數"></a>
### 參數

- `CurrX` — 初始世界 X，通常為 UO.GetX()。
- `CurrY` — 初始世界 Y，通常為 UO.GetY()。
- `DestX` — X 目的地。若要檢查某一特定步驟，請通過相鄰的儲存格。
- `DestY` — Y 目的地；它與 DestX 一起設定一步的方向，而不是完整的路線。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。
- `CurrZ` — 初始高度Z，通常為UO.GetZ()；幾何計算使用範圍 -128..127。

<a name="uo-getnextstepz-傳回值"></a>
### 傳回值

int — 下一步計算的 Z； 0 和負數是有效高度。當角色或其他卡片0無效時。即使失敗，此方法也會傳回檢查的 Z 分量；數字本身並不確認通過。對於旗幟和高度，請使用 IsWorldCellPassable 並閱讀 [0]/[1]。

<a name="uo-getnextstepz-行為"></a>
### 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。
- 算計不邁一步，不開門。它檢查局部幾何形狀；伺服器可能會拒絕實際的移動。如果網橋不回傳 Z，則使用 CurrZ。

<a name="uo-getnextstepz-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getnextstepz-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetNextStepZ(UO.GetX(), UO.GetY(), UO.GetX() + 1, UO.GetY(), UO.WorldNum(), UO.GetZ());
UO.Print("GetNextStepZ: " + Convert.ToString(result));
```

<a name="uo-getnextstepz-1找出東部台階的估計高度---直接腳本"></a>
#### 1。找出東部台階的估計高度 - 直接腳本

**參數與執行流程：**

- 六個參數：原始 X/Y、鄰近 X/Y、地圖和原始 Z。 nextZ - 高度，非 true/false。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

<a name="uo-getnextstepz-2與真實高度分開的行程0---腳本函數"></a>
#### 2。與真實高度分開的行程0 - 腳本函數

**參數與執行流程：**

- 僅當存在已知連線時才會進行通話。在檢查和讀取之間，連接可能會遺失；Z=0仍然不是成功代碼。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnextstepz-3從目前高度檢查下一步---腳本類"></a>
#### 3。從目前高度檢查下一步 - 腳本類

**參數與執行流程：**

- 來源單元格和目標單元格的座標分別傳輸。結果是預期高度，即使有障礙物；通道標誌分別給出 IsWorldCellPassable.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```

---

<a name="uo-getstaticart"></a>
## UO.GetStaticArt

[Українська](UO-Topic-world-geometry#uo-getstaticart) · [Русский](RU-UO-Topic-world-geometry#uo-getstaticart) · [English](EN-UO-Topic-world-geometry#uo-getstaticart) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstaticart) · [Français](FR-UO-Topic-world-geometry#uo-getstaticart) · [Italiano](IT-UO-Topic-world-geometry#uo-getstaticart) · [Español](ES-UO-Topic-world-geometry#uo-getstaticart) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstaticart) · [日本語](JA-UO-Topic-world-geometry#uo-getstaticart) · [한국어](KO-UO-Topic-world-geometry#uo-getstaticart)

<a name="uo-getstaticart-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

從已安裝的 Ultima Online 圖形檔案中取得單一圖形影像，並將其以 BMP 格式返回記憶體。對於檢查遊戲資源、圖示大小、讀取像素顏色以及比較項目的彩色版本非常有用。該命令本身不會打開視窗、儲存檔案或搜尋世界中的項目。

<a name="uo-getstaticart-參數"></a>
### 參數

- `ObjType` — 來自靜態藝術部分的強制圖形/type：整數0..65535、具有該數字的字串或儲存的名稱AddType。例如，0x0EED是一疊金子的藝術。這不是該項目的 serial、地圖/圖塊座標或主體動畫編號。要獲得加載項目的藝術，請傳遞UO.GetType(item)，其中項目是其serial。當數值type超出範圍時，結果為空數組；未知的字串名稱會導致轉換錯誤。
- `Hue` — 強制整數顏色值： 0 — 藝術作品的原始顏色；正值是來自客戶端檔案的hue。數字字串是可接受的，包括結果UO.GetColor(item)。該值限制在0..65535範圍內：負數變為0，太大則變為65535。這裡-1不代表任何顏色。 PartialHue旗幟藝術採用局部著色；對於其他人 - 完成。特定hue的結果取決於載入的顏色表。

<a name="uo-getstaticart-傳回值"></a>
### 傳回值

陣列是一個一維數組int，每個元素0..255代表完整的BMP檔案的一個位元組，從檔案頭開始。使用 0 進行索引。它不是bool，不是ID，不是路徑，不是Bitmap對象，也不是顏色數組RGB。空數組意味著數字 type 無效、美術遺失或未載入所需的遊戲檔案。看標題之前先看一下ArrayLength；空數組不等於數字0。

<a name="uo-getstaticart-行為"></a>
### 行為

- 恰好需要两个参数。读取是从客户端的本地资源执行的，无需向服务器发出请求。世界上某个物体的存在不是必需的。對於mobile，GetType中的數字意味著body；這裡，相同的編號涉及不同的資源部分，並且不提供角色動畫的圖像。
- 結果格式：未壓縮 24-bit BMP。位元組 [0]=66 和 [1]=77 — BM; [2..5] — 整個檔案的大小； [10..13] - 像素開始，現在 54; [14..17] - 尺寸 DIB- 標題，現在 40; [18..21] - 寬度; [22..25] ——正高度； [26..27] — 1 飛機; [28..29] — 24 蝙蝠。多位元組數字以小尾數法書寫。
- 每個像素按 B、G、R 的順序佔用三個位元組。這些行從下到上並用零位元組填充，最多為 4 的倍數。字串長度 = Int((寬度 * 3 + 3) / 4) * 4。對於從左上角開始的 x,y 座標，偏移量 = 54 + (高度 - 1 - y) * 步幅 + x * 3。訪問之前檢查數組的邊界和大小。
- 原始藝術的透明度未保留：BMP此處不包含alpha。透明背景變成黑色，透過結果無法將其與原來的黑色像素區分開來。不涉及截圖、遊戲視窗縮放、光線、可見範圍和物件座標。
- 對於每次調用，都會產生一個圖像數組。如果您多次需要藝術，請將結果保存到變數中並再次處理。不要為循環內的每個像素呼叫載入/著色。相同的參數和未更改的檔案給出相同的結果；不同的hue不需要改變每個像素，尤其是PartialHue。
- 真正的 .bmp 需要精確位元組的二進位輸出，而不需要文字編碼。常規 File.WriteLine 或 JsonSave 不會建立 BMP。下面的範例處理記憶體中的數組，並且不保證存在不存在的 File.WriteBytes。

<a name="uo-getstaticart-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getstaticart-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstaticart-1在自己處理之前檢查圖標大小---直接腳本"></a>
#### 1。在自己處理之前檢查圖標大小 - 直接腳本

**參數與執行流程：**

- ObjType=0x0EED 選擇資源，Hue=0 保留原始顏色。在讀取偏移量18和22之前檢查陣列。 64 是範例自身的限制，而不是指令限制。
- ArtSizeField 是使用者定義函數C#，而不是UO 指令。新增權重為 1、256、65536、16777216 的四個位元組。該腳本可以幫助您選擇單元格的大小；不會自動建立一個 Gump。

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-2考慮反轉線-bmp-計算像素的-rgb---腳本函數"></a>
#### 2。考慮反轉線 BMP 計算像素的 RGB - 腳本函數

**參數與執行流程：**

- GetStaticArt 傳回BMP； ArtPixelRGB 是此格式的一個單獨的範例函數。 x=0,y=0表示影像的左上角像素，而非世界座標。由於線條從下到上的順序，需要替換高度-1-y。
- 此函數傳回 RGB int 0..16777215，並僅使用 -1 作為不存在像素的指示符。黑色0是有效顏色，不是false，也不是錯誤。因此， if rgb < 0 的測試與 if rgb = 0 的測試是分開的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-3比較同一藝術的原始版本和彩色版本---腳本類"></a>
#### 3。比較同一藝術的原始版本和彩色版本 - 腳本類

**參數與執行流程：**

- 0x1F03 — 圖案長袍； 0和0x0044是原始的和選擇的hue。相同的圖形具有相同的尺寸。如果結果為空，則不開始比較。
- 更改計算顏色通道的不同字節，而不是物件或像素數。一個像素最多可以改變三個位元組。 PartialHue，顏色表和原始顏色可能會導致影像部分或全部相同；這並不是團隊錯誤的證據。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictileat"></a>
## UO.GetStaticTileAt

[Українська](UO-Topic-world-geometry#uo-getstatictileat) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictileat) · [English](EN-UO-Topic-world-geometry#uo-getstatictileat) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictileat) · [Français](FR-UO-Topic-world-geometry#uo-getstatictileat) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictileat) · [Español](ES-UO-Topic-world-geometry#uo-getstatictileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictileat) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictileat) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictileat)

<a name="uo-getstatictileat-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

傳回所選儲存格上方一筆記錄的擴充記錄。

<a name="uo-getstatictileat-參數"></a>
### 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。
- `index` — 結果GetStaticTiles 中記錄的序號，從0 開始。這不是graphic，不是Z，也不是一層裝備。在3參數的形式中，索引排在第三位；以4參數的形式表示第三個地圖，第四個索引。

<a name="uo-getstatictileat-傳回值"></a>
### 傳回值

一筆記錄的11字段數組；索引以 0 開頭：

- `[0] kind` — string：「陸地」、「靜態」或「object」。
- `[1] serial` - int：serial動態項；對於陸地/靜態是0。
- `[2] graphic` - int：type 圖形。
- `[3] x`, `[4] y` — int：單元格的世界座標。
- `[5] z` - int：世界上底面的高度。
- `[6] hue` - int：顏色，靠近地面0。
- `[7] flags` - int：tiledata 標誌的低 32 位。
- `[8] name` - string：來自tiledata的名稱。
- `[9] layer` - int：來自tiledata的設備層，靠近地面0；不是靜態索引。
- `[10] height` - int：距tiledata的高度graphic，近地面0；不是座標Z。

空數組`[]`表示沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的索引也會產生`[]`；索引溢位不會選擇其他人的條目。

<a name="uo-getstatictileat-行為"></a>
### 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。

<a name="uo-getstatictileat-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getstatictileat-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictileat-1分別讀取typez和圖層---直接腳本"></a>
#### 1。分別讀取type、Z和圖層 - 直接腳本

**參數與執行流程：**

- x/y——字元位置；卡片會自動降低並被選擇。對於GetStaticTileAt索引=0表示第一個條目。
- [2]、[5]、[9]欄位意義不同；檢查11的長度後，所有內容都是唯讀的。

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-2取得姓名和身高graphic---腳本函數"></a>
#### 2。取得姓名和身高graphic - 腳本函數

**參數與執行流程：**

- 使用相同的座標；GetStaticTileAt 讀取索引 =0。
- tile[8] 是標題字串，tile[10] 是tiledata 的高度尺寸，而不是Z 基礎。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-3透過type和座標準備目標-場景類"></a>
#### 3。透過type和座標準備目標-場景類

**參數與執行流程：**

- WaitTargetTile 從字段2…5 接收graphic、x、y、z。
- 這只是為下一個目標做準備。此範例不會觸發工具或咒語。對於靜態數據，serial=0 不應作為項目的 ID 傳遞。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictiledata"></a>
## UO.GetStaticTileData

[Українська](UO-Topic-world-geometry#uo-getstatictiledata) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictiledata) · [English](EN-UO-Topic-world-geometry#uo-getstatictiledata) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictiledata) · [Français](FR-UO-Topic-world-geometry#uo-getstatictiledata) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictiledata) · [Español](ES-UO-Topic-world-geometry#uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictiledata) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictiledata) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictiledata)

<a name="uo-getstatictiledata-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

從tiledata讀取靜態擴充引用條目graphic。

<a name="uo-getstatictiledata-參數"></a>
### 參數

- `Tile` 是一個 Graphic/type 條目，而不是 serial，也不是單元格內的索引。靜態表由命令名稱本身選擇。

<a name="uo-getstatictiledata-傳回值"></a>
### 傳回值

有效 graphic 的 17 欄位數組。除名稱 (string) 之外的所有欄位 int：

- `[0] graphic` — graphic/type 記錄。
- `[1] flags` — 低位 32 標誌位。
- `[2] name` - 來自tiledata的名稱（string）。
- `[3] weight` — 來自tiledata的權重。
- `[4] layer`——設備層號。
- `[5] count`是tiledata中的Count字段，而不是世界上的項目數。
- `[6] animId` - ID 動畫。
- `[7] hue` — hue 來自tiledata。
- `[8] lightIndex`——光源索引。
- `[9] height` — 高度graphic，而非世界高度Z。
- `[10] wet` — 1 如果安裝濕式，否則 0.
- 若無法通行則`[11] impassable` — 1，否則0。
- `[12] surface` — 1 若是表面，否則0。
- `[13] foliage` — 1 如果是樹葉，否則0。
- `[14] door` — 1 如果是門，否則0。
- `[15] wall` — 1 若是牆壁，否則0。
- `[16] container` — 1（如果是容器），否則為 0。

對於無效的graphic，沒有引用屬性：傳回一個短數組`[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal 記錄或物件清單。

<a name="uo-getstatictiledata-行為"></a>
### 行為

- 該指令讀取tiledata，且不需要世界上具有該graphic的項目。標誌描述資源；結果不會取代完整的路由檢查。

<a name="uo-getstatictiledata-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getstatictiledata-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiledata-1讀取條目名稱---直接腳本"></a>
#### 1。讀取條目名稱 - 直接腳本

**參數與執行流程：**

- Tile 是所選表格的數字 graphic。
- data[2] 包含名稱。長度檢查將完整條目與無效graphic的短條目分開。

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-2檢查單一布林標誌---腳本函數"></a>
#### 2。檢查單一布林標誌 - 腳本函數

**參數與執行流程：**

- data[11] 是一個單獨的不可存取欄位：1（滿足條件），0（不滿足條件）。
- 此檢查不考慮單元格中的其他物件或角色的能力。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-3列印graphic和通用標誌掩碼-腳本類"></a>
#### 3。列印graphic和通用標誌掩碼-腳本類

**參數與執行流程：**

- data[0]重複發送的graphic，data[1]是通用標誌掩碼。
- 遮罩可以同時包含多個位元；它的數值不是serial。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictiles"></a>
## UO.GetStaticTiles

[Українська](UO-Topic-world-geometry#uo-getstatictiles) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictiles) · [English](EN-UO-Topic-world-geometry#uo-getstatictiles) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictiles) · [Français](FR-UO-Topic-world-geometry#uo-getstatictiles) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictiles) · [Español](ES-UO-Topic-world-geometry#uo-getstatictiles) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictiles) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictiles) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictiles)

<a name="uo-getstatictiles-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

讀取目前地圖的一個儲存格中地面以上的條目。

<a name="uo-getstatictiles-參數"></a>
### 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

<a name="uo-getstatictiles-傳回值"></a>
### 傳回值

數組是int-三元組`[graphic0, z0, hue0, graphic1, z1, hue1, …]`的平面序列。條目數等於數組長度/3。對於 i 表示法，graphic 在`[i*3]` 中，Z 在`[i*3+1]` 中，hue 在`[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。此處不傳回序號和層數。

<a name="uo-getstatictiles-行為"></a>
### 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。
- 目前的橋列出了單元鏈中的靜態、多和世界項目。命令名稱不僅僅將結果限制為 statics.mul 條目。鏈序不保證 Z 排序。

<a name="uo-getstatictiles-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getstatictiles-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiles-1計算單元格記錄---直接腳本"></a>
#### 1。計算單元格記錄 - 直接腳本

**參數與執行流程：**

- x/y/map 選擇目前儲存格。
- 數組的長度就是字段的數量。除以 3 即可得到條目數。

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictiles-2循環遍歷graphic和所有條目的高度---腳本函數"></a>
#### 2。循環遍歷graphic和所有條目的高度 - 腳本函數

**參數與執行流程：**

- offset 是下一個三元組的第一個字段的索引，增加3。
- offset+2 檢查可保護整個記錄不被讀取。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiles-3閱讀第一個條目的hue---腳本類"></a>
#### 3。閱讀第一個條目的hue - 腳本類

**參數與執行流程：**

- x+1 選擇相鄰單元格。
- tiles[2] — 第一個條目的顏色；這不是第三塊磁磚。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictilesarray"></a>
## UO.GetStaticTilesArray

[Українська](UO-Topic-world-geometry#uo-getstatictilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictilesarray) · [English](EN-UO-Topic-world-geometry#uo-getstatictilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getstatictilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictilesarray)

<a name="uo-getstatictilesarray-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetStaticTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

在長方形中按 graphic/type 搜尋靜態/多/項目條目。

<a name="uo-getstatictilesarray-參數"></a>
### 參數

- `Xmin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Xmax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `WorldNum` — 地圖/構面 0..255；使用UO.WorldNum()。另一個映射給出了一個空數組。如果映射在區塊之間發生變化，則部分結果將被丟棄。
- `TileType` - 一塊 graphic/type 方塊，通常為 0..65535；這不是serial。 0 是確切的 graphic 0，-1 不代表任何 type。不匹配的 type 會給出空白結果。

<a name="uo-getstatictilesarray-傳回值"></a>
### 傳回值

數組條目 [graphic, X, Y, Z, hue];所有字段int。 graphic - type、Z - 基礎、hue - 顏色。多個單元格條目保持獨立。沒有符合項：空數組。數量是ArrayLength(結果)，而不是結果本身。下標以0開頭。這不是 bool、serial 或 Pascal 記錄；沒有第七個輸出參數。

<a name="uo-getstatictilesarray-行為"></a>
### 行為

- 讀取本地資料。搜尋不會變更 FindItem/FindCount，且不會執行移動、目標或網路指令。
- 順序：X 升序，X - Y 內升序。一個單元格的記錄保留了橋接的順序；它不按距離或高度排序。
- 搜尋以最多 32 個單元的區塊處理，軟預算約為 1 毫秒。兩次服務之間會檢查取消情況。複雜的單元格或冷讀可能會超出預算。最好劃分一個大的區域；世界可以在閱讀中改變。
- 目前客戶端的Static分支包括來自cell的Static、Multi和Item，包括地面上載入的物品；不包括陸地和移動。它比僅靜態文件的經典選擇更廣泛。

<a name="uo-getstatictilesarray-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getstatictilesarray-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarray-1搜尋字元附近---直接腳本"></a>
#### 1。搜尋字元附近 - 直接腳本

**參數與執行流程：**

- x/y — 位置 self，map — 目前地圖。區域3×3包括邊界。在Ex中，兩個type以正常形式一被傳送。更改範例以適合您的資源；這是一個 graphic，而不是 ID 物件。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictilesarray-2重新排列角度和所有欄位的輸出---腳本功能"></a>
#### 2。重新排列角度和所有欄位的輸出 - 腳本功能

**參數與執行流程：**

- 區域2×2從較大角度轉移到較小角度。演算法本身對邊界進行標準化。 row - 一筆記錄； PrintTile 被完整聲明，僅格式化數字，不移動任何內容。 graphic - type，x/y - 座標，z - 高度，hue - 顏色。對於土地，傳遞條件hue=0：土地記錄中沒有顏色欄位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictilesarray-3具有重試限制的重新輪詢---腳本類"></a>
#### 3。具有重試限制的重新輪詢 - 腳本類

**參數與執行流程：**

- 一個儲存格的搜尋次數不超過 3 次；嘗試之間WaitAsync(250)。每次呼叫都會建立一個新結果。零長度意味著現在沒有匹配項，而不是該物件從伺服器永久遺失。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Українська](UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [English](EN-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Français](FR-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Español](ES-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictilesarrayex)

<a name="uo-getstatictilesarrayex-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

在長方形中按 graphic/type 搜尋靜態/多/項目條目。

<a name="uo-getstatictilesarrayex-參數"></a>
### 參數

- `Xmin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Xmax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `WorldNum` — 地圖/構面 0..255；使用UO.WorldNum()。另一個映射給出了一個空數組。如果映射在區塊之間發生變化，則部分結果將被丟棄。
- `TileTypes` — 数值数组graphic/type；每个匹配的type均已打开。重複type不會重複條目。標量也被視為 1 type。空数组意味着一切type；包含一个 0 的数组仅搜索 0。

<a name="uo-getstatictilesarrayex-傳回值"></a>
### 傳回值

數組條目 [graphic, X, Y, Z, hue];所有字段int。 graphic - type、Z - 基礎、hue - 顏色。多個單元格條目保持獨立。沒有符合項：空數組。數量是ArrayLength(結果)，而不是結果本身。下標以0開頭。這不是 bool、serial 或 Pascal 記錄；沒有第七個輸出參數。

<a name="uo-getstatictilesarrayex-行為"></a>
### 行為

- 讀取本地資料。搜尋不會變更 FindItem/FindCount，且不會執行移動、目標或網路指令。
- 順序：X 升序，X - Y 內升序。一個單元格的記錄保留了橋接的順序；它不按距離或高度排序。
- 搜尋以最多 32 個單元的區塊處理，軟預算約為 1 毫秒。兩次服務之間會檢查取消情況。複雜的單元格或冷讀可能會超出預算。最好劃分一個大的區域；世界可以在閱讀中改變。
- 目前客戶端的Static分支包括來自cell的Static、Multi和Item，包括地面上載入的物品；不包括陸地和移動。它比僅靜態文件的經典選擇更廣泛。

<a name="uo-getstatictilesarrayex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getstatictilesarrayex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarrayex-1搜尋字元附近---直接腳本"></a>
#### 1。搜尋字元附近 - 直接腳本

**參數與執行流程：**

- x/y — 位置 self，map — 目前地圖。區域3×3包括邊界。在Ex中，兩個type以正常形式一被傳送。更改範例以適合您的資源；這是一個 graphic，而不是 ID 物件。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictilesarrayex-2重新排列角度和所有欄位的輸出---腳本功能"></a>
#### 2。重新排列角度和所有欄位的輸出 - 腳本功能

**參數與執行流程：**

- 區域2×2從較大角度轉移到較小角度。演算法本身對邊界進行標準化。 row - 一筆記錄； PrintTile 被完整聲明，僅格式化數字，不移動任何內容。 graphic - type，x/y - 座標，z - 高度，hue - 顏色。對於土地，傳遞條件hue=0：土地記錄中沒有顏色欄位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictilesarrayex-3具有重試限制的重新輪詢---腳本類"></a>
#### 3。具有重試限制的重新輪詢 - 腳本類

**參數與執行流程：**

- 一個儲存格的搜尋次數不超過 3 次；嘗試之間WaitAsync(250)。每次呼叫都會建立一個新結果。零長度意味著現在沒有匹配項，而不是該物件從伺服器永久遺失。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getsurfacez"></a>
## UO.GetSurfaceZ

[Українська](UO-Topic-world-geometry#uo-getsurfacez) · [Русский](RU-UO-Topic-world-geometry#uo-getsurfacez) · [English](EN-UO-Topic-world-geometry#uo-getsurfacez) · [Deutsch](DE-UO-Topic-world-geometry#uo-getsurfacez) · [Français](FR-UO-Topic-world-geometry#uo-getsurfacez) · [Italiano](IT-UO-Topic-world-geometry#uo-getsurfacez) · [Español](ES-UO-Topic-world-geometry#uo-getsurfacez) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez) · [日本語](JA-UO-Topic-world-geometry#uo-getsurfacez) · [한국어](KO-UO-Topic-world-geometry#uo-getsurfacez)

<a name="uo-getsurfacez-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

讀取單元格中地面的平均高度。

<a name="uo-getsurfacez-參數"></a>
### 參數

- `X` — 目前地圖單元格的世界座標 X，而非 Gump 中的位置。
- `Y` — 目前地圖單元格的世界 Y 座標。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。

<a name="uo-getsurfacez-傳回值"></a>
### 傳回值

int — Land.AverageZ，包括負高度和 0。如果沒有地圖/地面或地圖不匹配，則返回0，因此該值無法區分缺失資料和真實高度0。這不是 bool、地板或最近靜態的高度。

<a name="uo-getsurfacez-行為"></a>
### 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。

<a name="uo-getsurfacez-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getsurfacez-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getsurfacez-1角色平均高度---直接腳本"></a>
#### 1。角色平均高度 - 直接腳本

**參數與執行流程：**

- 所有三個參數都與地圖的當前單元格相關。 z 是數字高度，而不是移動的結果。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="uo-getsurfacez-2閱讀前檢查地面可用性---腳本功能"></a>
#### 2。閱讀前檢查地面可用性 - 腳本功能

**參數與執行流程：**

- 需要GetMapCell来区分缺失数据和高度0。地圖在兩次調用之間仍可能發生變化。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getsurfacez-3顯示向東平均高度的變化---場景類"></a>
#### 3。顯示向東平均高度的變化 - 場景類

**參數與執行流程：**

- 差異顯示了地球的坡度。此範例不移動任何東西，也不計算路線。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettileflags"></a>
## UO.GetTileFlags

[Українська](UO-Topic-world-geometry#uo-gettileflags) · [Русский](RU-UO-Topic-world-geometry#uo-gettileflags) · [English](EN-UO-Topic-world-geometry#uo-gettileflags) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettileflags) · [Français](FR-UO-Topic-world-geometry#uo-gettileflags) · [Italiano](IT-UO-Topic-world-geometry#uo-gettileflags) · [Español](ES-UO-Topic-world-geometry#uo-gettileflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettileflags) · [日本語](JA-UO-Topic-world-geometry#uo-gettileflags) · [한국어](KO-UO-Topic-world-geometry#uo-gettileflags)

<a name="uo-gettileflags-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetTileFlags(object? arg0, object? arg1);
```

從tiledata條目中讀取屬性位元遮罩graphic。

<a name="uo-gettileflags-參數"></a>
### 參數

- `group` - 0 - 土地表； 1 — 靜態graphic表。此實作將任何非空組視為第二個表；使用0或1。
- `tileId` —tiledata 中的圖形/type 條目，通常是整數0…65535。這不是物件的 serial 或單元格內的靜態索引。

<a name="uo-gettileflags-傳回值"></a>
### 傳回值

int —tiledata 標誌的低 32 位。最高有效位元組產生負號。 0表示沒有這些標誌或tileId無效；這不是錯誤的獨立標誌，也不是bool。可以同時設定多個屬性。

<a name="uo-gettileflags-行為"></a>
### 行為

- 此指令讀取參考條目graphic；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。
- 該屬性是從 graphic 資料中讀取的，而不是從特定項目的當前狀態中讀取的。

<a name="uo-gettileflags-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-gettileflags-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettileflags-1讀取已知靜態graphic的屬性---直接腳本"></a>
#### 1。讀取已知靜態graphic的屬性 - 直接腳本

**參數與執行流程：**

- group=1 選擇靜態tiledata; tileId=0x0CCA - graphic 樹。
- value 包含 Returns 部分中所述的結果；其意義與serial不一致。

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileflags-2讀取找到的項目的屬性graphic---腳本函數"></a>
#### 2。讀取找到的項目的屬性graphic - 腳本函數

**參數與執行流程：**

- FindType 回傳serial。 GetType 將其轉換為數字graphic。
- group=1 用於專案；在 tileId graphic 中傳輸，而非項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileflags-3讀取角色下地面的屬性-場景類"></a>
#### 3。讀取角色下地面的屬性-場景類

**參數與執行流程：**

- 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是當前地圖。
- land[0] 包含 graphic 土地。 group=0 選擇土地圖塊資料。對於GetTileLayer/GetTileHeight，地面給出0。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettileheight"></a>
## UO.GetTileHeight

[Українська](UO-Topic-world-geometry#uo-gettileheight) · [Русский](RU-UO-Topic-world-geometry#uo-gettileheight) · [English](EN-UO-Topic-world-geometry#uo-gettileheight) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettileheight) · [Français](FR-UO-Topic-world-geometry#uo-gettileheight) · [Italiano](IT-UO-Topic-world-geometry#uo-gettileheight) · [Español](ES-UO-Topic-world-geometry#uo-gettileheight) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettileheight) · [日本語](JA-UO-Topic-world-geometry#uo-gettileheight) · [한국어](KO-UO-Topic-world-geometry#uo-gettileheight)

<a name="uo-gettileheight-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetTileHeight(object? arg0, object? arg1);
```

從tiledata條目中讀取高度graphic。

<a name="uo-gettileheight-參數"></a>
### 參數

- `group` - 0 - 土地表； 1 — 靜態graphic表。此實作將任何非空組視為第二個表；使用0或1。
- `tileId` —tiledata 中的圖形/type 條目，通常是整數0…65535。這不是物件的 serial 或單元格內的靜態索引。

<a name="uo-gettileheight-傳回值"></a>
### 傳回值

int 是來自tiledata 的圖形高度，以Z 為單位。这是图形的高度尺寸，而不是其基础Z的世界坐标。对于地面、缺失条目或零高度，返回0。身高本身並不能證明越野能力。

<a name="uo-gettileheight-行為"></a>
### 行為

- 此指令讀取參考條目graphic；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。
- 該屬性是從 graphic 資料中讀取的，而不是從特定項目的當前狀態中讀取的。

<a name="uo-gettileheight-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-gettileheight-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="uo-gettileheight-1讀取已知靜態graphic的屬性---直接腳本"></a>
#### 1。讀取已知靜態graphic的屬性 - 直接腳本

**參數與執行流程：**

- group=1 選擇靜態tiledata; tileId=0x0CCA - graphic 樹。
- value 包含 Returns 部分中所述的結果；其意義與serial不一致。

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="uo-gettileheight-2讀取找到的項目的屬性graphic---腳本函數"></a>
#### 2。讀取找到的項目的屬性graphic - 腳本函數

**參數與執行流程：**

- FindType 回傳serial。 GetType 將其轉換為數字graphic。
- group=1 用於專案；在 tileId graphic 中傳輸，而非項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileheight-3讀取角色下地面的屬性-場景類"></a>
#### 3。讀取角色下地面的屬性-場景類

**參數與執行流程：**

- 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是當前地圖。
- land[0] 包含 graphic 土地。 group=0 選擇土地圖塊資料。對於GetTileLayer/GetTileHeight，地面給出0。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilelayer"></a>
## UO.GetTileLayer

[Українська](UO-Topic-world-geometry#uo-gettilelayer) · [Русский](RU-UO-Topic-world-geometry#uo-gettilelayer) · [English](EN-UO-Topic-world-geometry#uo-gettilelayer) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilelayer) · [Français](FR-UO-Topic-world-geometry#uo-gettilelayer) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilelayer) · [Español](ES-UO-Topic-world-geometry#uo-gettilelayer) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer) · [日本語](JA-UO-Topic-world-geometry#uo-gettilelayer) · [한국어](KO-UO-Topic-world-geometry#uo-gettilelayer)

<a name="uo-gettilelayer-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetTileLayer(object? arg0, object? arg1);
```

從tiledata條目中讀取設備層編號。

<a name="uo-gettilelayer-參數"></a>
### 參數

- `group` - 0 - 土地表； 1 — 靜態graphic表。此實作將任何非空組視為第二個表；使用0或1。
- `tileId` —tiledata 中的圖形/type 條目，通常是整數0…65535。這不是物件的 serial 或單元格內的靜態索引。

<a name="uo-gettilelayer-傳回值"></a>
### 傳回值

int — 設備層編號graphic：例如1=Rhand、2=Lhand、21=Backpack。對於地面、缺失條目或空層，返回0。這不是單元格、樓層、也不是 Z 中的靜力學順序。

<a name="uo-gettilelayer-行為"></a>
### 行為

- 此指令讀取參考條目graphic；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。
- 該屬性是從 graphic 資料中讀取的，而不是從特定項目的當前狀態中讀取的。

<a name="uo-gettilelayer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-gettilelayer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="uo-gettilelayer-1讀取已知靜態graphic的屬性---直接腳本"></a>
#### 1。讀取已知靜態graphic的屬性 - 直接腳本

**參數與執行流程：**

- group=1 選擇靜態tiledata; tileId=0x0CCA - graphic 樹。
- value 包含 Returns 部分中所述的結果；其意義與serial不一致。

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilelayer-2讀取找到的項目的屬性graphic---腳本函數"></a>
#### 2。讀取找到的項目的屬性graphic - 腳本函數

**參數與執行流程：**

- FindType 回傳serial。 GetType 將其轉換為數字graphic。
- group=1 用於專案；在 tileId graphic 中傳輸，而非項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilelayer-3讀取角色下地面的屬性-場景類"></a>
#### 3。讀取角色下地面的屬性-場景類

**參數與執行流程：**

- 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是當前地圖。
- land[0] 包含 graphic 土地。 group=0 選擇土地圖塊資料。對於GetTileLayer/GetTileHeight，地面給出0。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilename"></a>
## UO.GetTileName

[Українська](UO-Topic-world-geometry#uo-gettilename) · [Русский](RU-UO-Topic-world-geometry#uo-gettilename) · [English](EN-UO-Topic-world-geometry#uo-gettilename) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilename) · [Français](FR-UO-Topic-world-geometry#uo-gettilename) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilename) · [Español](ES-UO-Topic-world-geometry#uo-gettilename) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilename) · [日本語](JA-UO-Topic-world-geometry#uo-gettilename) · [한국어](KO-UO-Topic-world-geometry#uo-gettilename)

<a name="uo-gettilename-c-簽章"></a>
### C# 簽章

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

從tiledata條目中讀取名稱graphic。

<a name="uo-gettilename-參數"></a>
### 參數

- `group` - 0 - 土地表； 1 — 靜態graphic表。此實作將任何非空組視為第二個表；使用0或1。
- `tileId` —tiledata 中的圖形/type 條目，通常是整數0…65535。這不是物件的 serial 或單元格內的靜態索引。

<a name="uo-gettilename-傳回值"></a>
### 傳回值

string — 遊戲檔案的名稱tiledata.空字串意味著空名稱或無效的tileId。名稱取自遊戲資源，不會自動翻譯為介面語言IDE。這不是伺服器中特定項目的名稱。

<a name="uo-gettilename-行為"></a>
### 行為

- 此指令讀取參考條目graphic；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。
- 該屬性是從 graphic 資料中讀取的，而不是從特定項目的當前狀態中讀取的。

<a name="uo-gettilename-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-gettilename-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="uo-gettilename-1讀取已知靜態graphic的屬性---直接腳本"></a>
#### 1。讀取已知靜態graphic的屬性 - 直接腳本

**參數與執行流程：**

- group=1 選擇靜態tiledata; tileId=0x0CCA - graphic 樹。
- value 包含 Returns 部分中所述的結果；其意義與serial不一致。

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilename-2讀取找到的項目的屬性graphic---腳本函數"></a>
#### 2。讀取找到的項目的屬性graphic - 腳本函數

**參數與執行流程：**

- FindType 回傳serial。 GetType 將其轉換為數字graphic。
- group=1 用於專案；在 tileId graphic 中傳輸，而非項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilename-3讀取角色下地面的屬性-場景類"></a>
#### 3。讀取角色下地面的屬性-場景類

**參數與執行流程：**

- 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是當前地圖。
- land[0] 包含 graphic 土地。 group=0 選擇土地圖塊資料。對於GetTileLayer/GetTileHeight，地面給出0。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilexym"></a>
## UO.GetTileXYM

[Українська](UO-Topic-world-geometry#uo-gettilexym) · [Русский](RU-UO-Topic-world-geometry#uo-gettilexym) · [English](EN-UO-Topic-world-geometry#uo-gettilexym) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilexym) · [Français](FR-UO-Topic-world-geometry#uo-gettilexym) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilexym) · [Español](ES-UO-Topic-world-geometry#uo-gettilexym) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilexym) · [日本語](JA-UO-Topic-world-geometry#uo-gettilexym) · [한국어](KO-UO-Topic-world-geometry#uo-gettilexym)

<a name="uo-gettilexym-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

從目前載入的遊戲卡的單元格的物件鏈中讀取符合的graphicID。

<a name="uo-gettilexym-參數"></a>
### 參數

- `x` — 座標 X 單元格，int。
- `y` — 座標 Y 單元格，int。
- `map`－卡號；必須符合 World.MapIndex，且 World.Map 必須存在。
- `tileStart` — 下部啟用的圖形邊框。
- `tileEnd` — 圖形的上包含邊框。反向範圍不會重新排列，也不會產生匹配項。
- `uoPath` - 相容性參數轉換為string，但目前橋不使用它，且不載入其他資料夾UO。

<a name="uo-gettilexym-傳回值"></a>
### 傳回值

具有平面四邊形的陣列 int [graphic,x,y,z,graphic,x,y,z,...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。

<a name="uo-gettilexym-行為"></a>
### 行為

- 遵循世界地圖。GetTile(x,y).TNext 並檢查 tileStart<=Graphic<=tileEnd。物件類型不會單獨過濾：它是一個單元鏈，而不僅僅是靜態資料。
- 此命令讀取客戶端載入的幾何圖形。不會載入來自另一個地圖/構面的資料。 uoPath參數不用於下載檔案；條目數等於陣列長度/4。

<a name="uo-gettilexym-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-gettilexym-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettilexym-1目前單元格的所有圖形都是直接腳本"></a>
#### 1。目前單元格的所有圖形都是直接腳本

**參數與執行流程：**

- 每個條目佔用四個int。

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-2列印graphic和高度---腳本函數"></a>
#### 2。列印graphic和高度 - 腳本函數

**參數與執行流程：**

- 索引 i 和 i+3 對應於同一記錄的graphic 和 z。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-3反向範圍---腳本類"></a>
#### 3。反向範圍 - 腳本類

**參數與執行流程：**

- 範圍 100..99 不包含任何 graphic 並產生一個空數組。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getuserstatic"></a>
## UO.GetUserStatic

[Українська](UO-Topic-world-geometry#uo-getuserstatic) · [Русский](RU-UO-Topic-world-geometry#uo-getuserstatic) · [English](EN-UO-Topic-world-geometry#uo-getuserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uo-getuserstatic) · [Français](FR-UO-Topic-world-geometry#uo-getuserstatic) · [Italiano](IT-UO-Topic-world-geometry#uo-getuserstatic) · [Español](ES-UO-Topic-world-geometry#uo-getuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getuserstatic) · [日本語](JA-UO-Topic-world-geometry#uo-getuserstatic) · [한국어](KO-UO-Topic-world-geometry#uo-getuserstatic)

<a name="uo-getuserstatic-c-簽章"></a>
### C# 簽章

```csharp
string UO.GetUserStatic(object? arg0);
```

讀取已儲存的使用者靜態記錄。

<a name="uo-getuserstatic-參數"></a>
### 參數

- `id` - int ID，由AddUserStatic獲得；不是世界的graphic/type，也不是serial。

<a name="uo-getuserstatic-傳回值"></a>
### 傳回值

string — 儲存的序列化記錄；未知 ID 給出一個空字串。

<a name="uo-getuserstatic-行為"></a>
### 行為

- state.UserStatics.TryGetValue 傳回字串而不解析它。幾何符號-“graphic|x|y|z|hue|map”；舊的文本條目可能是不同的文本。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-getuserstatic-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getuserstatic-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="uo-getuserstatic-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取已儲存的使用者靜態記錄。

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="uo-getuserstatic-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- state.UserStatics.TryGetValue 傳回字串而不解析它。幾何符號-“graphic|x|y|z|hue|map”；舊的文本條目可能是不同的文本。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getuserstatic-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getuserstatics"></a>
## UO.GetUserStatics

[Українська](UO-Topic-world-geometry#uo-getuserstatics) · [Русский](RU-UO-Topic-world-geometry#uo-getuserstatics) · [English](EN-UO-Topic-world-geometry#uo-getuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uo-getuserstatics) · [Français](FR-UO-Topic-world-geometry#uo-getuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uo-getuserstatics) · [Español](ES-UO-Topic-world-geometry#uo-getuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getuserstatics) · [日本語](JA-UO-Topic-world-geometry#uo-getuserstatics) · [한국어](KO-UO-Topic-world-geometry#uo-getuserstatics)

<a name="uo-getuserstatics-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetUserStatics();
```

讀取狀態。 UserStatics。

<a name="uo-getuserstatics-參數"></a>
### 參數

沒有參數。

<a name="uo-getuserstatics-傳回值"></a>
### 傳回值

字串陣列 [id, serializedText]，依 id 排序。每個id為int，serializedText - string；空字典給出空數組。

<a name="uo-getuserstatics-行為"></a>
### 行為

- 讀取狀態。 UserStatics。幾何符號儲存為「graphic|x|y|z|hue|map」；較舊的文字條目 AddUserStatic 可能有不同的格式。這些是本機使用者條目，並非所有靜態地圖。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-getuserstatics-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getuserstatics-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getuserstatics-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取狀態。 UserStatics。

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="uo-getuserstatics-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 讀取狀態。 UserStatics。幾何符號儲存為「graphic|x|y|z|hue|map」；較舊的文字條目 AddUserStatic 可能有不同的格式。這些是本機使用者條目，並非所有靜態地圖。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getuserstatics-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-getworldcell"></a>
## UO.GetWorldCell

[Українська](UO-Topic-world-geometry#uo-getworldcell) · [Русский](RU-UO-Topic-world-geometry#uo-getworldcell) · [English](EN-UO-Topic-world-geometry#uo-getworldcell) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldcell) · [Français](FR-UO-Topic-world-geometry#uo-getworldcell) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldcell) · [Español](ES-UO-Topic-world-geometry#uo-getworldcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldcell) · [日本語](JA-UO-Topic-world-geometry#uo-getworldcell) · [한국어](KO-UO-Topic-world-geometry#uo-getworldcell)

<a name="uo-getworldcell-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetWorldCell(object? arg0, object? arg1);
dynamic UO.GetWorldCell(object? arg0, object? arg1, object? arg2);
```

讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。

<a name="uo-getworldcell-參數"></a>
### 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

<a name="uo-getworldcell-傳回值"></a>
### 傳回值

記錄數組。每個 result[i] 元素具有以下格式：

一筆記錄的11字段數組；索引以 0 開頭：

- `[0] kind` — string：「陸地」、「靜態」或「object」。
- `[1] serial` - int：serial動態項；對於陸地/靜態是0。
- `[2] graphic` - int：type 圖形。
- `[3] x`, `[4] y` — int：單元格的世界座標。
- `[5] z` - int：世界上底面的高度。
- `[6] hue` - int：顏色，靠近地面0。
- `[7] flags` - int：tiledata 標誌的低 32 位。
- `[8] name` - string：來自tiledata的名稱。
- `[9] layer` - int：來自tiledata的設備層，靠近地面0；不是靜態索引。
- `[10] height` - int：距tiledata的高度graphic，近地面0；不是座標Z。

ArrayLength(結果) - 記錄數，不是儲存格數，也不是路線步驟數。結果可能為空。一個 x/y 可以有多個不同 Z 的條目。條目「object」有serial；條目「static」沒有可用的serial。

<a name="uo-getworldcell-行為"></a>
### 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。
- 靜態部分使用GetStaticTiles：其目前選擇還包括Multi/Item。世界物品可能另外顯示為“object”和serial；不要將每個條目視為唯一的項目。
- GetWorldTilesArray 限制1 000 000 單元格的區域。超出0…65535之外的座標/0…255以外的地圖會導致命令錯誤而非部分陣列。對於頻繁輪詢，請選擇較小的區域。

<a name="uo-getworldcell-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getworldcell-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetWorldCell(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldcell-1計數和列出記錄---直接腳本"></a>
#### 1。計數和列出記錄 - 直接腳本

**參數與執行流程：**

- GetWorldCell 讀取一個單元格；本例中的GetWorldTilesArray讀取啟用了邊框的正方形3×3。
- cells[i] 是一個嵌套數組。平鋪[0] - 類別，[2] - graphic，[5] - Z。

```csharp
var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldcell-2僅顯示帶有項目-serial-的條目---腳本函數"></a>
#### 2。僅顯示帶有項目 serial 的條目 - 腳本函數

**參數與執行流程：**

- 該區域是透過座標而不是容器來選擇的。
- kind="object" 檢查將串列項目與接地/靜電分開； [1]包含serial。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldcell-3選擇字元高度處的記錄---腳本類"></a>
#### 3。選擇字元高度處的記錄 - 腳本類

**參數與執行流程：**

- tile[5] 和 GetZ() 以相同的世界高度單位進行比較。
- 等式Z過濾了底層，但不代表整個樓層的通暢或重合。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworldnum"></a>
## UO.GetWorldNum

[Українська](UO-Topic-world-geometry#uo-getworldnum) · [Русский](RU-UO-Topic-world-geometry#uo-getworldnum) · [English](EN-UO-Topic-world-geometry#uo-getworldnum) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldnum) · [Français](FR-UO-Topic-world-geometry#uo-getworldnum) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldnum) · [Español](ES-UO-Topic-world-geometry#uo-getworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldnum) · [日本語](JA-UO-Topic-world-geometry#uo-getworldnum) · [한국어](KO-UO-Topic-world-geometry#uo-getworldnum)

<a name="uo-getworldnum-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetWorldNum();
```

從客戶端型號讀取目前卡號。

<a name="uo-getworldnum-參數"></a>
### 參數

沒有參數。

<a name="uo-getworldnum-傳回值"></a>
### 傳回值

int — 目前客戶端卡的索引，通常 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=泰爾穆爾。用戶伺服器可以使用不同的卡片組。 0 ——一張完整的地圖，沒有錯誤的跡象。

<a name="uo-getworldnum-行為"></a>
### 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

<a name="uo-getworldnum-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getworldnum-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="uo-getworldnum-1顯示你的角色的目前值---直接腳本"></a>
#### 1。顯示你的角色的目前值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫指的是 self。當前卡號被儲存在值中。
- Convert.ToString 轉換要輸出的數字，不改變結果的意義。

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="uo-getworldnum-2在應用程式驗證中使用值---腳本函數"></a>
#### 2。在應用程式驗證中使用值 - 腳本函數

**參數與執行流程：**

- 該值在沒有任何參數的情況下被讀取一次。當前卡號用於顯示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworldnum-3一秒看變化腳本類"></a>
#### 3。一秒看變化——腳本類

**參數與執行流程：**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 UO.Wait(1000) 在兩次拍攝之間提供以毫秒為單位的暫停。
- 比較的變化就是目前卡的號碼。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworldtilesarray"></a>
## UO.GetWorldTilesArray

[Українська](UO-Topic-world-geometry#uo-getworldtilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getworldtilesarray) · [English](EN-UO-Topic-world-geometry#uo-getworldtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldtilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getworldtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldtilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getworldtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldtilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getworldtilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getworldtilesarray)

<a name="uo-getworldtilesarray-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。

<a name="uo-getworldtilesarray-參數"></a>
### 參數

- `minX` — 長方形的第一個 X 邊框，包括在內； 0…65535。
- `minY` — 長方形的第一個 Y 邊框，包括在內； 0…65535。
- `maxX` — 第二個包含邊界 X；自動選擇兩個 X 中較小/較大的一個。
- `maxY` — 第二個包含邊界 Y；自動選擇兩個 Y 中較小/較大的一個。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

<a name="uo-getworldtilesarray-傳回值"></a>
### 傳回值

記錄數組。每個 result[i] 元素具有以下格式：

一筆記錄的11字段數組；索引以 0 開頭：

- `[0] kind` — string：「陸地」、「靜態」或「object」。
- `[1] serial` - int：serial動態項；對於陸地/靜態是0。
- `[2] graphic` - int：type 圖形。
- `[3] x`, `[4] y` — int：單元格的世界座標。
- `[5] z` - int：世界上底面的高度。
- `[6] hue` - int：顏色，靠近地面0。
- `[7] flags` - int：tiledata 標誌的低 32 位。
- `[8] name` - string：來自tiledata的名稱。
- `[9] layer` - int：來自tiledata的設備層，靠近地面0；不是靜態索引。
- `[10] height` - int：距tiledata的高度graphic，近地面0；不是座標Z。

ArrayLength(結果) - 記錄數，不是儲存格數，也不是路線步驟數。結果可能為空。一個 x/y 可以有多個不同 Z 的條目。條目「object」有serial；條目「static」沒有可用的serial。

<a name="uo-getworldtilesarray-行為"></a>
### 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。
- 靜態部分使用GetStaticTiles：其目前選擇還包括Multi/Item。世界物品可能另外顯示為“object”和serial；不要將每個條目視為唯一的項目。
- GetWorldTilesArray 限制1 000 000 單元格的區域。超出0…65535之外的座標/0…255以外的地圖會導致命令錯誤而非部分陣列。對於頻繁輪詢，請選擇較小的區域。

<a name="uo-getworldtilesarray-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getworldtilesarray-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldtilesarray-1計數和列出記錄---直接腳本"></a>
#### 1。計數和列出記錄 - 直接腳本

**參數與執行流程：**

- GetWorldCell 讀取一個單元格；本例中的GetWorldTilesArray讀取啟用了邊框的正方形3×3。
- cells[i] 是一個嵌套數組。平鋪[0] - 類別，[2] - graphic，[5] - Z。

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldtilesarray-2僅顯示帶有項目-serial-的條目---腳本函數"></a>
#### 2。僅顯示帶有項目 serial 的條目 - 腳本函數

**參數與執行流程：**

- 該區域是透過座標而不是容器來選擇的。
- kind="object" 檢查將串列項目與接地/靜電分開； [1]包含serial。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldtilesarray-3選擇字元高度處的記錄---腳本類"></a>
#### 3。選擇字元高度處的記錄 - 腳本類

**參數與執行流程：**

- tile[5] 和 GetZ() 以相同的世界高度單位進行比較。
- 等式Z過濾了底層，但不代表整個樓層的通暢或重合。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getx"></a>
## UO.GetX

[Українська](UO-Topic-world-geometry#uo-getx) · [Русский](RU-UO-Topic-world-geometry#uo-getx) · [English](EN-UO-Topic-world-geometry#uo-getx) · [Deutsch](DE-UO-Topic-world-geometry#uo-getx) · [Français](FR-UO-Topic-world-geometry#uo-getx) · [Italiano](IT-UO-Topic-world-geometry#uo-getx) · [Español](ES-UO-Topic-world-geometry#uo-getx) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getx) · [日本語](JA-UO-Topic-world-geometry#uo-getx) · [한국어](KO-UO-Topic-world-geometry#uo-getx)

<a name="uo-getx-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetX();
int UO.GetX(object? arg0);
```

讀取已載入物件或目前字元的 X 欄位。

<a name="uo-getx-參數"></a>
### 參數

- `id` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。
- `ObjID` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。

<a name="uo-getx-傳回值"></a>
### 傳回值

int 是 X 座標。對於未知對象，傳回0。零也是一個有效的座標。在世界物體的單元格中測量；這些不是螢幕像素。

<a name="uo-getx-行為"></a>
### 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists以及特定動作的條件。
- 對於地面上的角色或物體，這是世界座標。容器內的物品在口香糖內具有 X/Y 位置；該命令不會將它們轉換為所有者的世界座標。
- 讀取物件的當前座標。此命令不會將待處理步驟轉換為路徑計算。

<a name="uo-getx-範例csx"></a>
### 範例.csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="uo-getx-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getx-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="uo-getx-1讀取您的座標---直接腳本"></a>
#### 1。讀取您的座標 - 直接腳本

**參數與執行流程：**

- 不含參數的形式選擇目前字元 self。
- 位置包含座標X，而不是serial。

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="uo-getx-2與選定的字元比較---腳本功能"></a>
#### 2。與選定的字元比較 - 腳本功能

**參數與執行流程：**

- lasttarget 應表示地面上已加載的角色或物品。
- delta — 沿一個軸的差異。它不是路線的長度；而是路線的長度。該值可能為負數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getx-3記住一點稍後比較---腳本類"></a>
#### 3。記住一點，稍後比較 - 腳本類

**參數與執行流程：**

- id="self" 是字元選擇的明確形式。 UO.Wait=500 毫秒。
- 比較僅顯示 X 軸的變化。這裡不考慮其他軸或旋轉的變化。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gety"></a>
## UO.GetY

[Українська](UO-Topic-world-geometry#uo-gety) · [Русский](RU-UO-Topic-world-geometry#uo-gety) · [English](EN-UO-Topic-world-geometry#uo-gety) · [Deutsch](DE-UO-Topic-world-geometry#uo-gety) · [Français](FR-UO-Topic-world-geometry#uo-gety) · [Italiano](IT-UO-Topic-world-geometry#uo-gety) · [Español](ES-UO-Topic-world-geometry#uo-gety) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gety) · [日本語](JA-UO-Topic-world-geometry#uo-gety) · [한국어](KO-UO-Topic-world-geometry#uo-gety)

<a name="uo-gety-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetY();
int UO.GetY(object? arg0);
```

讀取已載入物件或目前字元的 Y 欄位。

<a name="uo-gety-參數"></a>
### 參數

- `id` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。
- `ObjID` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。

<a name="uo-gety-傳回值"></a>
### 傳回值

int 是 Y 座標。對於未知對象，傳回0。零也是一個有效的座標。在世界物體的單元格中測量；這些不是螢幕像素。

<a name="uo-gety-行為"></a>
### 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists以及特定動作的條件。
- 對於地面上的角色或物體，這是世界座標。容器內的物品在口香糖內具有 X/Y 位置；該命令不會將它們轉換為所有者的世界座標。
- 讀取物件的當前座標。此命令不會將待處理步驟轉換為路徑計算。

<a name="uo-gety-範例csx"></a>
### 範例.csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="uo-gety-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-gety-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="uo-gety-1讀取您的座標---直接腳本"></a>
#### 1。讀取您的座標 - 直接腳本

**參數與執行流程：**

- 不含參數的形式選擇目前字元 self。
- 位置包含座標Y，而不是serial。

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="uo-gety-2與選定的字元比較---腳本功能"></a>
#### 2。與選定的字元比較 - 腳本功能

**參數與執行流程：**

- lasttarget 應表示地面上已加載的角色或物品。
- delta — 沿一個軸的差異。它不是路線的長度；而是路線的長度。該值可能為負數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gety-3記住一點稍後比較---腳本類"></a>
#### 3。記住一點，稍後比較 - 腳本類

**參數與執行流程：**

- id="self" 是字元選擇的明確形式。 UO.Wait=500 毫秒。
- 比較僅顯示 Y 軸的變化。這裡不考慮其他軸或旋轉的變化。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getz"></a>
## UO.GetZ

[Українська](UO-Topic-world-geometry#uo-getz) · [Русский](RU-UO-Topic-world-geometry#uo-getz) · [English](EN-UO-Topic-world-geometry#uo-getz) · [Deutsch](DE-UO-Topic-world-geometry#uo-getz) · [Français](FR-UO-Topic-world-geometry#uo-getz) · [Italiano](IT-UO-Topic-world-geometry#uo-getz) · [Español](ES-UO-Topic-world-geometry#uo-getz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getz) · [日本語](JA-UO-Topic-world-geometry#uo-getz) · [한국어](KO-UO-Topic-world-geometry#uo-getz)

<a name="uo-getz-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetZ();
int UO.GetZ(object? arg0);
```

讀取已載入物件或目前字元的 Z 欄位。

<a name="uo-getz-參數"></a>
### 參數

- `id` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。
- `ObjID` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。

<a name="uo-getz-傳回值"></a>
### 傳回值

int 是 Z 的高度。對於未知物體，返回0。零也是一個有效的座標。高度可以為負值；這不是設備層或靜態索引。

<a name="uo-getz-行為"></a>
### 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists以及特定動作的條件。
- 對於地面上的角色或物體，這是世界座標。容器內的物品在口香糖內具有 X/Y 位置；該命令不會將它們轉換為所有者的世界座標。
- 讀取物件的當前座標。此命令不會將待處理步驟轉換為路徑計算。

<a name="uo-getz-範例csx"></a>
### 範例.csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="uo-getz-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getz-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="uo-getz-1讀取您的座標---直接腳本"></a>
#### 1。讀取您的座標 - 直接腳本

**參數與執行流程：**

- 不含參數的形式選擇目前字元 self。
- 位置包含Z的高度，而不是serial。

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="uo-getz-2與選定的字元比較---腳本功能"></a>
#### 2。與選定的字元比較 - 腳本功能

**參數與執行流程：**

- lasttarget 應表示地面上已加載的角色或物品。
- delta — 沿一個軸的差異。它不是路線的長度；而是路線的長度。該值可能為負數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getz-3記住一點稍後比較---腳本類"></a>
#### 3。記住一點，稍後比較 - 腳本類

**參數與執行流程：**

- id="self" 是字元選擇的明確形式。 UO.Wait=500 毫秒。
- 比較僅顯示 Z 軸的變化。這裡不考慮其他軸或旋轉的變化。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isminetile"></a>
## UO.IsMineTile

[Українська](UO-Topic-world-geometry#uo-isminetile) · [Русский](RU-UO-Topic-world-geometry#uo-isminetile) · [English](EN-UO-Topic-world-geometry#uo-isminetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-isminetile) · [Français](FR-UO-Topic-world-geometry#uo-isminetile) · [Italiano](IT-UO-Topic-world-geometry#uo-isminetile) · [Español](ES-UO-Topic-world-geometry#uo-isminetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-isminetile) · [日本語](JA-UO-Topic-world-geometry#uo-isminetile) · [한국어](KO-UO-Topic-world-geometry#uo-isminetile)

<a name="uo-isminetile-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

根據本地地圖資料檢查單元格的特徵。

<a name="uo-isminetile-參數"></a>
### 參數

- `x` — 目前卡片的 int X 個單元格；世界座標，而非螢幕像素。
- `y` — 目前卡片的 int Y 個單元格；世界座標，而非螢幕像素。

<a name="uo-isminetile-傳回值"></a>
### 傳回值

數字標誌 int: 1 — 找到符合條件的物件； 0 - 不存在此類物件或單元/卡片無法存取。

<a name="uo-isminetile-行為"></a>
### 行為

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsMineTile：靜態/多，有StaticFilters.IsRock或包含洞穴、山或岩石的名稱，不區分大小寫。
- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

<a name="uo-isminetile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isminetile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="uo-isminetile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 根據本地地圖資料檢查單元格的特徵。

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="uo-isminetile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsMineTile：靜態/多，有StaticFilters.IsRock或包含洞穴、山或岩石的名稱，不區分大小寫。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isminetile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

---

<a name="uo-istreetile"></a>
## UO.IsTreeTile

[Українська](UO-Topic-world-geometry#uo-istreetile) · [Русский](RU-UO-Topic-world-geometry#uo-istreetile) · [English](EN-UO-Topic-world-geometry#uo-istreetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-istreetile) · [Français](FR-UO-Topic-world-geometry#uo-istreetile) · [Italiano](IT-UO-Topic-world-geometry#uo-istreetile) · [Español](ES-UO-Topic-world-geometry#uo-istreetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-istreetile) · [日本語](JA-UO-Topic-world-geometry#uo-istreetile) · [한국어](KO-UO-Topic-world-geometry#uo-istreetile)

<a name="uo-istreetile-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsTreeTile(object? arg0, object? arg1);
```

根據本地地圖資料檢查單元格的特徵。

<a name="uo-istreetile-參數"></a>
### 參數

- `x` — 目前卡片的 int X 個單元格；世界座標，而非螢幕像素。
- `y` — 目前卡片的 int Y 個單元格；世界座標，而非螢幕像素。

<a name="uo-istreetile-傳回值"></a>
### 傳回值

數字標誌 int: 1 — 找到符合條件的物件； 0 - 不存在此類物件或單元/卡片無法存取。

<a name="uo-istreetile-行為"></a>
### 行為

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsTreeTile：靜態/多重被StaticFilters.IsTree識別。
- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

<a name="uo-istreetile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-istreetile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="uo-istreetile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 根據本地地圖資料檢查單元格的特徵。

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="uo-istreetile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsTreeTile：靜態/多重被StaticFilters.IsTree識別。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-istreetile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

---

<a name="uo-iswatertile"></a>
## UO.IsWaterTile

[Українська](UO-Topic-world-geometry#uo-iswatertile) · [Русский](RU-UO-Topic-world-geometry#uo-iswatertile) · [English](EN-UO-Topic-world-geometry#uo-iswatertile) · [Deutsch](DE-UO-Topic-world-geometry#uo-iswatertile) · [Français](FR-UO-Topic-world-geometry#uo-iswatertile) · [Italiano](IT-UO-Topic-world-geometry#uo-iswatertile) · [Español](ES-UO-Topic-world-geometry#uo-iswatertile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-iswatertile) · [日本語](JA-UO-Topic-world-geometry#uo-iswatertile) · [한국어](KO-UO-Topic-world-geometry#uo-iswatertile)

<a name="uo-iswatertile-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsWaterTile(object? arg0, object? arg1);
```

根據本地地圖資料檢查單元格的特徵。

<a name="uo-iswatertile-參數"></a>
### 參數

- `x` — 目前卡片的 int X 個單元格；世界座標，而非螢幕像素。
- `y` — 目前卡片的 int Y 個單元格；世界座標，而非螢幕像素。

<a name="uo-iswatertile-傳回值"></a>
### 傳回值

數字標誌 int: 1 — 找到符合條件的物件； 0 - 不存在此類物件或單元/卡片無法存取。

<a name="uo-iswatertile-行為"></a>
### 行為

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsWaterTile：以TileData.IsWet或具有有效靜態graphic和標誌IsWet的物體著陸。
- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

<a name="uo-iswatertile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-iswatertile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="uo-iswatertile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 根據本地地圖資料檢查單元格的特徵。

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="uo-iswatertile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsWaterTile：以TileData.IsWet或具有有效靜態graphic和標誌IsWet的物體著陸。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswatertile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

---

<a name="uo-isworldcellpassable"></a>
## UO.IsWorldCellPassable

[Українська](UO-Topic-world-geometry#uo-isworldcellpassable) · [Русский](RU-UO-Topic-world-geometry#uo-isworldcellpassable) · [English](EN-UO-Topic-world-geometry#uo-isworldcellpassable) · [Deutsch](DE-UO-Topic-world-geometry#uo-isworldcellpassable) · [Français](FR-UO-Topic-world-geometry#uo-isworldcellpassable) · [Italiano](IT-UO-Topic-world-geometry#uo-isworldcellpassable) · [Español](ES-UO-Topic-world-geometry#uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-isworldcellpassable) · [日本語](JA-UO-Topic-world-geometry#uo-isworldcellpassable) · [한국어](KO-UO-Topic-world-geometry#uo-isworldcellpassable)

<a name="uo-isworldcellpassable-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

檢查到相鄰世界單元的一個轉換並返回可通過的標誌以及高度。

<a name="uo-isworldcellpassable-參數"></a>
### 參數

- `CurrX` — 源單元的強制世界 X 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `CurrY` — 源單元的強制世界 Y 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `CurrZ` — 強制初始高度−128..127。這是世界的高度，而不是樓層數。無效高度將被拒絕且不會被修剪。
- `DestX` — 目標單元格的強制世界 X 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `DestY` — 目標單元格的強制世界 Y 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `DestZ` - 所需的輸入備用Z，通常為 CurrZ。這不是var：變數不會改變，也不會設定所需的樓層。從結果中讀取計算出的高度[1]。這座橋總是返回它的高度；為了與 Pascal 形式相容，需要該參數。
- `WorldNum` — 強制卡號：UO.WorldNum()。僅檢查目前已知尺寸的地圖；其他地圖將無法載入。

<a name="uo-isworldcellpassable-傳回值"></a>
### 傳回值

兩個int的陣列：[0] - 可通過性，1（滿足條件），0（不滿足條件）； [1] - 計算Z。只有第一個元素是合乎邏輯的。數組本身無法與true進行比較。高度0/負值可以接受；對於 [0]=0 ，高度並不能證明可達性。拒絕參數回傳 [0, CurrZ]。

<a name="uo-isworldcellpassable-行為"></a>
### 行為

- 無移動、門開啟、十字準線或網路資料包。讀取現有的局部幾何圖形；伺服器稍後可能會拒絕該步驟。兩個請求可能會看到不同的狀態。
- 相鄰單元格被接受（X/Y 差異不再 1）。一個更遙遠的目標，離開地圖，缺乏角色/地圖和 IsDestroyed 結算前拒絕。如需完整行程，請使用 GetPathArray 或者 NewMoveXY.
- 相同的有效 X/Y 給出 [1, CurrZ]，無需碰撞檢查：無需步驟。這並不是考驗逃出牢籠的能力。角色的狀況和目前的探路者規則會影響相鄰的步驟；如果沒有載入幾何體，它可能會被拒絕。

<a name="uo-isworldcellpassable-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isworldcellpassable-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isworldcellpassable-1檢查東邊的單元格---直接腳本"></a>
#### 1。檢查東邊的單元格 - 直接腳本

**參數與執行流程：**

- x/y/z為起始位置，x+1/y為相鄰單元格，第六個參數z為備用Z，最後一個為目前卡。在使用 result[1] 之前檢查 result[0]。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-2讀取-z-而不更改輸入參數---腳本函數"></a>
#### 2。讀取 Z 而不更改輸入參數 - 腳本函數

**參數與執行流程：**

- 呼叫後proposedZ仍為0。 targetZ取自結果[1]，而非取自參數。如果失敗，則此範例不會推斷身高。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-3全功能iscellopen腳本類"></a>
#### 3。全功能IsCellOpen——腳本類

**參數與執行流程：**

- Main 下面的完整助手接受來源 X/Y/Z、目標 X/Y 和映射。它添加所需的第六個參數並僅返回 int 1/0，而不是數組。因此，IsCellOpen的結果可以與true進行比較。該代碼不會移動角色。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-losoptions"></a>
## UO.LOSOptions

[Українська](UO-Topic-world-geometry#uo-losoptions) · [Русский](RU-UO-Topic-world-geometry#uo-losoptions) · [English](EN-UO-Topic-world-geometry#uo-losoptions) · [Deutsch](DE-UO-Topic-world-geometry#uo-losoptions) · [Français](FR-UO-Topic-world-geometry#uo-losoptions) · [Italiano](IT-UO-Topic-world-geometry#uo-losoptions) · [Español](ES-UO-Topic-world-geometry#uo-losoptions) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-losoptions) · [日本語](JA-UO-Topic-world-geometry#uo-losoptions) · [한국어](KO-UO-Topic-world-geometry#uo-losoptions)

<a name="uo-losoptions-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? arg0);
```

讀取或保存本機選項掩碼 LOS runtime.

<a name="uo-losoptions-參數"></a>
### 參數

- `value` - 選修的 int;無參數唯讀。在此線程中，不檢查範圍和各個位元。雅戈爾 byte (value & 0xFF) 選擇演算法 1..4;次要的其他意義 byte V CheckLosCell 使用演算法 3。演算法 1/2 堵牆且無法通行， 3 另外 NoShoot, 一個 4 包括 NoShoot 僅與 0x200 並僅跳過窗口障礙物 0x400。頁 0x100 另外檢查任何選定演算法的每個對角射線步驟的兩側單元。值=0 禁用額外的 CheckLosCell/對角線檢查，但是 BadLocations 和 CheckWorldStep 保持。例如 4+0x100+0x200+0x400 選擇具有三個標誌的自訂；設定器保存原始的 int，不是標準化演算法。

<a name="uo-losoptions-傳回值"></a>
### 傳回值

int - 可能錄製後的狀態。 LosOptions。這是參數代碼/掩碼，不是bool，也不是可見性檢查的結果。

<a name="uo-losoptions-行為"></a>
### 行為

- ExecuteClientApiCompatibility 分配狀態。 LosOptions 給定一個參數並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆壁。
- 該設定屬於運行時。它不能保證伺服器可見性，也不是穿越障礙的方法。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。
- 次要byte（值＆0xFF）選擇演算法1..4；CheckLosCell中次byte的其他值使用3演算法。演算法1/2阻擋牆壁和不可通行，3另外NoShoot，4僅使用0x200啟用NoShoot，僅使用0x400P18⟧。位元0x100也檢查每個對角波束步長的兩側單元是否有任何選定的演算法。 value=0 禁用額外的 CheckLosCell/對角線檢查，但 BadLocations 和 CheckWorldStep 保留。例如4+0x100+0x200+0x400選擇具有三個標誌的自訂； setter 保留原始的int，而不是標準化演算法。
- 非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.
- CheckLosCell 繞過一個單元格的載入陸地/靜態/多/項目。具有ABS的不可逾越的土地塊(rayZ-land.Z)<=20。靜態/多/項目標誌僅適用於圖塊範圍。Z-2 .. tile.Z+max(1,Height)+2;在檢查 Wall/Impassable/ 之前跳過允許的自訂窗口NoShoot。光束 X/Y 使用 Bresenham，最大 4096 步驟； Z 從表面獲取 CheckWorldStep，不插值到Zto，最終的高度公差為 20.

<a name="uo-losoptions-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-losoptions-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-losoptions-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取或保存本機選項掩碼 LOS runtime.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="uo-losoptions-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 分配狀態。 LosOptions 給定一個參數並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆壁。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="uo-losoptions-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 該設定屬於運行時。它不能保證伺服器可見性，也不是穿越障礙的方法。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

---

<a name="uo-privategettile"></a>
## UO.PrivateGetTile

[Українська](UO-Topic-world-geometry#uo-privategettile) · [Русский](RU-UO-Topic-world-geometry#uo-privategettile) · [English](EN-UO-Topic-world-geometry#uo-privategettile) · [Deutsch](DE-UO-Topic-world-geometry#uo-privategettile) · [Français](FR-UO-Topic-world-geometry#uo-privategettile) · [Italiano](IT-UO-Topic-world-geometry#uo-privategettile) · [Español](ES-UO-Topic-world-geometry#uo-privategettile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-privategettile) · [日本語](JA-UO-Topic-world-geometry#uo-privategettile) · [한국어](KO-UO-Topic-world-geometry#uo-privategettile)

<a name="uo-privategettile-c-簽章"></a>
### C# 簽章

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

在本地單元格的給定範圍內搜尋第一個 graphic。

<a name="uo-privategettile-參數"></a>
### 參數

- `x` — 目前地圖的 int 世界座標。
- `y` — 目前地圖的 int 世界座標。
- `unknown` — 語法中保留了舊參數 int，但橋不使用它。
- `minTile` - int 包含邊界 graphic。順序不會自動改變； minTile>maxTile 不符。
- `maxTile` - int 包含邊界 graphic。順序不會自動改變； minTile>maxTile 不符。

<a name="uo-privategettile-傳回值"></a>
### 傳回值

第一個匹配的string“0xXXXX”graphic； “0x0000” - 沒有匹配或地圖未加載。真實的graphic=0也有這樣的表示。

<a name="uo-privategettile-行為"></a>
### 行為

- PrivateGetTile依map順序遍歷所有cell物件的TNext鏈，比較graphic>=minTile && graphic<=maxTile。只有靜態不過濾且不考慮hue/高度。
- 無探路者/伺服器請求。對於精確的結構化幾何，請使用GetWorldCell/ReadStaticsXY。遺失卡牌的守衛會回到先前不符的哨兵。

<a name="uo-privategettile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-privategettile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="uo-privategettile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在本地單元格的給定範圍內搜尋第一個 graphic。

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="uo-privategettile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- PrivateGetTile依map順序遍歷所有cell物件的TNext鏈，比較graphic>=minTile && graphic<=maxTile。只有靜態不過濾且不考慮hue/高度。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="uo-privategettile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 無探路者/伺服器請求。對於精確的結構化幾何，請使用GetWorldCell/ReadStaticsXY。遺失卡牌的守衛會回到先前不符的哨兵。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-readstaticsxy"></a>
## UO.ReadStaticsXY

[Українська](UO-Topic-world-geometry#uo-readstaticsxy) · [Русский](RU-UO-Topic-world-geometry#uo-readstaticsxy) · [English](EN-UO-Topic-world-geometry#uo-readstaticsxy) · [Deutsch](DE-UO-Topic-world-geometry#uo-readstaticsxy) · [Français](FR-UO-Topic-world-geometry#uo-readstaticsxy) · [Italiano](IT-UO-Topic-world-geometry#uo-readstaticsxy) · [Español](ES-UO-Topic-world-geometry#uo-readstaticsxy) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-readstaticsxy) · [日本語](JA-UO-Topic-world-geometry#uo-readstaticsxy) · [한국어](KO-UO-Topic-world-geometry#uo-readstaticsxy)

<a name="uo-readstaticsxy-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

讀取單元中目前卡片的平面靜態記錄。

<a name="uo-readstaticsxy-參數"></a>
### 參數

- `X` — 單元格的 int 世界座標。
- `Y` — 單元格的 int 世界座標。
- `WorldNum` — int 當前卡號。另一個地圖未載入並給出一個空數組。

<a name="uo-readstaticsxy-傳回值"></a>
### 傳回值

數組int，三元組[graphic，Z，hue，graphic，Z，hue，...]。無映射/不匹配 WorldNum 是一個空數組。

<a name="uo-readstaticsxy-行為"></a>
### 行為

- Bridge.GetStaticTiles 包括單元格 TNext 鏈中的 Static、Multi 和 Item；土地不包括在內。這不是 Pascal 記錄或嵌套三元素記錄的陣列。
- 記錄數 = ArrayLength(結果)/3。只讀取下載的資料；沒有向伺服器發送未知幾何圖形的請求。

<a name="uo-readstaticsxy-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-readstaticsxy-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-readstaticsxy-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取單元中目前卡片的平面靜態記錄。

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="uo-readstaticsxy-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.GetStaticTiles 包括單元格 TNext 鏈中的 Static、Multi 和 Item；土地不包括在內。這不是 Pascal 記錄或嵌套三元素記錄的陣列。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-readstaticsxy-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 記錄數 = ArrayLength(結果)/3。只讀取下載的資料；沒有向伺服器發送未知幾何圖形的請求。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
