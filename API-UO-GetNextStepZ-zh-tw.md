# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

計算指定方向下一步的估計高度。

## 完整語法

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## 參數

- `CurrX` — 初始世界X，通常為UO.GetX()。
- `CurrY` — 初始世界Y，通常為UO.GetY()。
- `DestX` — X 目的地。若要檢查某一特定步驟，請通過相鄰的儲存格。
- `DestY` — Y 目的地；與 DestX 一起指定一步的方向，而不是完整的路線。
- `WorldNum` — 卡/面號；使用 UO.WorldNum()。僅讀取目前載入的卡片。
- `CurrZ` — 初始高度Z，通常為UO.GetZ()；幾何計算使用範圍-128..127。

## 傳回值

Integer－計算出下一步的Z；0 和負數是有效高度。當角色或另一張0卡被停用時。此方法即使不通過也返回Z檢查組件；數字本身並不確認通過。對於標誌和高度一起使用 IsWorldCellPassable 並閱讀 [0]/[1]。

## 行為

- 此指令讀取本機地圖，不會觸發移動或target。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z、graphic/type的高度、hue的顏色、旗幟和裝備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。
- 算計不邁一步，不開門。它檢查局部幾何形狀；伺服器可能會拒絕實際的移動。如果 bridge 不回傳 Z，則使用 CurrZ。

### 內部函數：從呼叫到結果

這是一個真實的 C# 客戶端方法鏈。內部方法的名稱不是附加的 UO 指令。要運行的程式碼和所有支援過程如下所示。

#### 1. ExecuteClientApiCompatibility

分支GetNextStepZ解析六個參數；如果沒有連接或另一張卡返回0。

將 CurrX/CurrY/CurrZ/DestX/DestY/WorldNum 傳送至 CheckWorldStep。選擇[1]，而不是[0]；如果結果很短，則傳回CurrZ。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

在遊戲流上，它檢查地圖/Pathfinder，根據座標差的符號確定方向，並將原始Z限制在sbyte範圍內。

CanWalkForQuery計算鄰區和Z；返回 [passable, z]。缺卡片/Pathfinder 給出 [0,CurrZ]，匹配 X/Y - [1,CurrZ]。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

根據本地幾何規則測試單一過渡，而不運行自動路徑。

返回通過性並透過引用更改 X/Y/Z。該檢查不會繼承其他人的活動腳本路由過濾器。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

取得地圖塊的X/Y和load標誌。在計算線性索引之前檢查兩個軸；負且太大的座標給出 null。

傳回載入/重複使用的 Chunk 或 null。當load=true時可以從資源中讀取一個區塊；冷讀沒有嚴格的時間保證。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

讀取不會移動字元或向伺服器發送命令。幾何形狀在請求之間發生變化；生成的數組是此讀取的結果，而不是對更改的訂閱。


## 範例

### 求出東台階的估計高度

```vb
# 求出東台階的估計高度
#
# 計算指定方向下一步的估計高度。
#
# Integer－計算出下一步的Z；0 和負數是有效高度。當角色或另一張0卡被停用時。此方法即使不通過也返回Z檢查組件；數字本身並不確認通過。對於標誌和高度一起使用
# IsWorldCellPassable 並閱讀 [0]/[1]。

SUB Main()
    # 六個參數：原始X/Y、鄰近X/Y、地圖和原始Z。 nextZ - 高度，而不是 TRUE/FALSE。

    # 六個參數：原始X/Y、鄰近X/Y、地圖和原始Z。 nextZ - 高度，而不是 TRUE/FALSE。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**參數與執行說明:**

- 六個參數：原始X/Y、鄰近X/Y、地圖和原始Z。 nextZ - 高度，而不是 TRUE/FALSE。

### 取得地形標誌和海拔高度

```vb
# 取得地形標誌和海拔高度
#
# 計算指定方向下一步的估計高度。
#
# Integer－計算出下一步的Z；0 和負數是有效高度。當角色或另一張0卡被停用時。此方法即使不通過也返回Z檢查組件；數字本身並不確認通過。對於標誌和高度一起使用
# IsWorldCellPassable 並閱讀 [0]/[1]。

SUB Main()
    # IsWorldCellPassable 有七個參數的不同順序：CurrX、CurrY、CurrZ、DestX、DestY、DestZ、WorldNum。
    # 邏輯 1/0 - 僅 stepResult[0]。 stepResult[1] 和結果 GetNextStepZ 保持高度。

    # IsWorldCellPassable 有七個參數的不同順序：CurrX、CurrY、CurrZ、DestX、DestY、DestZ、WorldNum。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- IsWorldCellPassable 有七個參數的不同順序：CurrX、CurrY、CurrZ、DestX、DestY、DestZ、WorldNum。
- 邏輯 1/0 - 僅 stepResult[0]。 stepResult[1] 和結果 GetNextStepZ 保持高度。

### 與真實高度分開關閉 0

```vb
# 與真實高度分開關閉 0
#
# 計算指定方向下一步的估計高度。
#
# Integer－計算出下一步的Z；0 和負數是有效高度。當角色或另一張0卡被停用時。此方法即使不通過也返回Z檢查組件；數字本身並不確認通過。對於標誌和高度一起使用
# IsWorldCellPassable 並閱讀 [0]/[1]。

SUB Main()
    # 僅當存在已知連線時才會進行通話。在檢查和讀取之間，連線可能會遺失；Z=0 仍然不是成功代碼。

    # 僅當存在已知連線時才會進行通話。在檢查和讀取之間，連線可能會遺失；Z=0 仍然不是成功代碼。
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**參數與執行說明:**

- 僅當存在已知連線時才會進行通話。在檢查和讀取之間，連線可能會遺失；Z=0 仍然不是成功代碼。

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
