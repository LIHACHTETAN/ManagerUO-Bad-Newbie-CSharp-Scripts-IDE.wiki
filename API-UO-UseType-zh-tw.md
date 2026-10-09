# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找所需的 graphic/type 中的一項並套用它。例如，喝背包中的藥水、打開附近的背包或使用選定容器中的物品。該指令不會搜尋或移動角色。如果某個項目需要範圍，則必須單獨準備目標。

## 完整語法

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## 參數

- `type` — Graphic 項目：數字或 hex-字串；例如0x0F0C是一種治療藥水，0x0E75是一個背包。這不是 serial 或 body 字元。負數或0xFFFF允許任意type；對於有意義的動作，準確的 graphic 更好。
- `ObjType` — Graphic 項目：數字或 hex-字串；例如0x0F0C是一種治療藥水，0x0E75是一個背包。這不是 serial 或 body 字元。負數或0xFFFF允許任意type；對於有意義的動作，準確的 graphic 更好。
- `color` — Hue 項，預設 -1（任意）。任何負數或 0xFFFF 都會刪除過濾器； 0 選擇未上漆的物品。不是 notoriety 也不是文字顏色。
- `Color` — Hue 項，預設 -1（任意）。任何負數或 0xFFFF 都會刪除過濾器； 0 選擇未上漆的物品。不是 notoriety 也不是文字顏色。
- `container` — 預設-1：你的背包和裝載的子容器。 "my" 意思是一樣的。容器的 "backpack" 或明確 serial 定義了遞歸遍歷的根。 ground/"ground"/UO.Ground()，數字0/1僅表示世界的物件。 Self 不是 backpack 的同義詞；使用明確的背包。未知/空物件別名可以解析為背包：首先透過 Exists 檢查傳輸的容器。
- `distance` — 最大幾何範圍 X/Y，而不是路徑長度。預設或使用負參數 - FindDistance。 0表示同一單元。對於容器中的物品，客戶會考慮與所有者的距離。
- `nearest` — 預設TRUE：選擇最接近的，如果相等則較小的為serial。 FALSE：不排序遍歷時第一個找到的。不是項目數量或運作模式。
- `maxZ` — 世界高度Z和角色之間的最大絕對差。預設或使用負參數 - FindVertical。 0 需要相同的 Z。對於袋子中的物品，使用外容器離地面的高度或主人角色的高度；內部 Gump 座標不被視為世界座標。這是高度過濾器，而不是步行性或視線檢查。

## 傳回值

Integer - 呼叫 UseObject 的項目的 serial；如果沒有匹配項，則為 0。即使用 ReturnKind Any 註冊，實際上也會回傳一個數字。這不是 TRUE/FALSE 或伺服器使用確認：檢查 used <> 0，而不是 used = TRUE。需要單獨檢查狀態、內容或日誌才能使效果成功。

## 行為

- 從 1 到 6 參數。要設定範圍，還需指定 color 和 container。若要指定 maxZ，請填寫所有六個位置。數組 type，掩碼通過 |此指令不接受其他目標。
- 常規形式使用Integer/String，擴展形式使用CompactUseType：僅items、Ignore、距離和高度；容器會遞歸地遍歷已載入的內容。裝載容器不會自動開啟。 FindItem/FindCount/GetFoundItems 不由該分支更新。
- 每次呼叫都會計算一次共享所有者和容器的高度，以避免對每個堆疊重複遍歷。圓形或過深的容器鏈（未找到根的 128 連結）不用作高度匹配。
- 兩個 Any 的共享相容註冊被保留：它透過背包使用 FindType 將呼叫路由到 bridge.UseType，更新 Find* 並選擇第一個結果。對於可預測的緊湊形式，請使用 Integer/String 而不是不適當值類型的隱式轉換。
- UseObject 發送施法動作，但該命令不會等待 target、治療、飲酒、視窗開啟或伺服器故障。搜尋範圍不擴展伺服器允許的使用範圍。
- 如果沒有匹配，緊湊形式將列印一條訊息並返回 0。如果沒有角色/聯繫，則結果不應被視為允許採取行動。對於精確的 ID，請使用 [UO.UseObject](API-UO-UseObject-zh-tw)。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. CompactUseType

轉換參數、取得項目並套用過濾器 type/hue/Ignore/distance/Z。

選擇其中一個serial，呼叫UseObject；Find* 不填寫。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

採用 GetWorldItems 作為 ground 或繞過根和巢狀專案的 GetContent 並具有重播保護。

僅客戶資料； contents 不要求缺件。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

它爬到ContainerOf到外部容器或mobile並讀取它的世界Z。

每次呼叫都會快取公共根；不允許存在循環和太深的鏈。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

通用相容形式 Any/Any 應用 backpack 中 FindType 的第一個結果。

返回 serial/0 並更新 Find*。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

這些範例以緊湊的形式使用精確的數字參數。選擇物品和確認遊戲效果是不同的階段。


## 範例

### 使用背包中的治療藥水

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # 唯一的參數是type；任何顏色，根源都是背包。
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — 使用的物品的 ID，而不是恢復的生命值。
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**參數與執行說明:**

- 0x0F0C 是標準類型治療藥水的一個例子。伺服器可能會因字元條件、延遲或其自身規則而拒絕該操作。顏色和範圍未單獨指定：defaults 適用。

### 打開兩個牢房內地面上最近的背包

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**參數與執行說明:**

- 0x0E75 - type 背包，-1 - 任何 hue，ground - 世界物件。 2 - 單元格 X/Y，TRUE - 最接近，4 - 差異 Z。返回 bag - ID。內容的存取由伺服器決定；團隊沒有拿起背包。

### 使用預先選定的容器中的物品

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # 必須提前打開貨櫃才能裝載內容物。
    # 0 - 精確 hue，2 - 半徑，FALSE - 不排序，16 - 公差 Z。
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # 在開始之前，選擇所需的容器並在遊戲中打開它。
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**參數與執行說明:**

- itemType - graphic 事物，source - 單獨的 serial 容器。助手返回 serial/0 與 UseType 相同。即使找到的項目也可能被伺服器禁止從其他人或遠端容器中使用。

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
