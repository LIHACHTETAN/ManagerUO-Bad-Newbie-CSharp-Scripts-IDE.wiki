# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取或儲存本機參數遮罩 LOS runtime。

## 完整語法

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## 參數

- `value` — 可選配Integer；無參數唯讀。在此線程中，不檢查範圍和各個位元。 低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。

## 傳回值

可能錄製的 Integer - state.LosOptions。這是參數代碼/掩碼，不是 Boolean，也不是可見性檢查的結果。

## 行為

- 如果給定參數，ExecuteClientApiCompatibility 會指派 state.LosOptions 並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆。
- 此設定屬於runtime。它不能保證伺服器可見性，也不是穿越障礙的方法。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。
- 低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。
- 非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。
- CheckLosCell 檢查格子中已載入的 Land/Static/Multi/Item。abs(rayZ-land.Z)<=20 時，Impassable Land 阻擋。Static/Multi/Item 旗標僅在 tile.Z-2 .. tile.Z+max(1,Height)+2 高度範圍生效；custom 允許的 Window 會先略過 Wall/Impassable/NoShoot 判斷。X/Y 射線使用 Bresenham，最多 4096 步；Z 跟隨 CheckWorldStep 表面結果，不向 Zto 線性內插，終點高度容許差為 20。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取或儲存本機參數遮罩 LOS runtime。

可能錄製的 Integer - state.LosOptions。這是參數代碼/掩碼，不是 Boolean，也不是可見性檢查的結果。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。

非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。

CheckLosCell 檢查格子中已載入的 Land/Static/Multi/Item。abs(rayZ-land.Z)<=20 時，Impassable Land 阻擋。Static/Multi/Item 旗標僅在 tile.Z-2 .. tile.Z+max(1,Height)+2 高度範圍生效；custom 允許的 Window 會先略過 Wall/Impassable/NoShoot 判斷。X/Y 射線使用 Bresenham，最多 4096 步；Z 跟隨 CheckWorldStep 表面結果，不向 Zto 線性內插，終點高度容許差為 20。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CheckWorldStep`.

#### 4. CheckLosCell

低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。

CheckLosCell 檢查格子中已載入的 Land/Static/Multi/Item。abs(rayZ-land.Z)<=20 時，Impassable Land 阻擋。Static/Multi/Item 旗標僅在 tile.Z-2 .. tile.Z+max(1,Height)+2 高度範圍生效；custom 允許的 Window 會先略過 Wall/Impassable/NoShoot 判斷。X/Y 射線使用 Bresenham，最多 4096 步；Z 跟隨 CheckWorldStep 表面結果，不向 Zto 線性內插，終點高度容許差為 20。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CheckLosCell`.

此設定屬於runtime。它不能保證伺服器可見性，也不是穿越障礙的方法。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取或儲存本機參數遮罩 LOS runtime。
#
# 可能錄製的 Integer - state.LosOptions。這是參數代碼/掩碼，不是 Boolean 也不是
# 能見度檢查結果。

Sub Main()
    # 讀取或儲存本機參數遮罩 LOS runtime。

    # 讀取或儲存本機參數遮罩 LOS runtime。
    UO.Print(UO.LOSOptions())
End Sub
```

**參數與執行說明:**

- 讀取或儲存本機參數遮罩 LOS runtime。

### 顯式選項

```vb
# 顯式選項
#
# 讀取或儲存本機參數遮罩 LOS runtime。
#
# 可能錄製的 Integer - state.LosOptions。這是參數代碼/掩碼，不是 Boolean 也不是
# 能見度檢查結果。

Sub Main()
    # ExecuteClientApiCompatibility 在給定參數的情況下分配 state.LosOptions 並傳回
    # 這是同一個領域。此呼叫不執行CheckLOS，也不檢查牆。

    # 如果給定參數，ExecuteClientApiCompatibility 會指派 state.LosOptions 並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆。
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**參數與執行說明:**

- 如果給定參數，ExecuteClientApiCompatibility 會指派 state.LosOptions 並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取或儲存本機參數遮罩 LOS runtime。
#
# 可能錄製的 Integer - state.LosOptions。這是參數代碼/掩碼，不是 Boolean 也不是
# 能見度檢查結果。

Sub Main()
    # 此設定屬於runtime。它不保證伺服器可見性並且不是一種方法
    # 穿過障礙物。

    # 此設定屬於runtime。它不能保證伺服器可見性，也不是穿越障礙的方法。
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**參數與執行說明:**

- 此設定屬於runtime。它不能保證伺服器可見性，也不是穿越障礙的方法。

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
