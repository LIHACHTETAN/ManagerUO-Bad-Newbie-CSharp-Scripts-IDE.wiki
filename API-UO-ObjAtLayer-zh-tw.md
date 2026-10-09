# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找您自己角色裝備的指定層上的物品。

## 完整語法

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## 參數

- `layer` — 一個必需參數：層級 1..29 或下面列表中的字串名稱。編號 0 和名稱 Invalid 給出 0。名稱的大小寫和尾隨空格將被忽略。未知的字串名稱會導致腳本錯誤；數字字串 "1" 不會取代數字 1。
- `LayerType` — 一個必需參數：層級 1..29 或下面列表中的字串名稱。編號 0 和名稱 Invalid 給出 0。名稱的大小寫和尾隨空格將被忽略。未知的字串名稱會導致腳本錯誤；數字字串 "1" 不會取代數字 1。

## 傳回值

數位形式傳回 Integer - serial（表示項目）或 0（表示空/無效圖層）。如果找到該項目，則字串形式傳回 "0x40001001" 形式的 String，否則傳回 Integer 0。這是商品的 ID，而不是層數、graphic/type 或數量。 Any 字串形式元資料反映了兩種可能的結果類型。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- 正在檢查self設備資料。團隊不會打開袋子、穿上物品或發送檢查請求。
- 1..29 以外的數字給出 0，無需類比轉換為 256；例如，257 不能選擇右手。
- 所有支援的數字圖層和字串名稱：
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ObjAtLayer

尋找您自己角色裝備的指定層上的物品。

報名表：
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 3. GetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

正在檢查self設備資料。團隊不會打開袋子、穿上物品或發送檢查請求。

測試片段C#：
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetObject`.

#### 4. GetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

1..29 以外的數字給出 0，無需類比轉換為 256；例如，257 不能選擇右手。

測試片段C#：
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetObject`.

#### 5. GetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

所有支援的數字圖層和字串名稱：

測試片段C#：
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetObject`.

#### 6. GetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck。

已驗證的片段 C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; 功能 `GetObject`.

#### 7. ObjAtLayer

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak。

已驗證的片段 C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ObjAtLayer`.

數位形式傳回 Integer - serial（表示項目）或 0（表示空/無效圖層）。如果找到該項目，則字串形式傳回 "0x40001001" 形式的 String，否則傳回 Integer 0。這是商品的 ID，而不是層數、graphic/type 或數量。 Any 字串形式元資料反映了兩種可能的結果類型。


## 範例

### 右手邊的項目（依圖層名稱）

```vb
# 右手邊的項目（依圖層名稱）
#
# 尋找您自己角色裝備的指定層上的物品。
#
# 數位形式傳回 Integer - serial（表示項目）或 0（表示空/無效圖層）。
# 如果找到該項目，則字串形式傳回 "0x40001001" 形式的 String，否則傳回 Integer 0。這個
# 商品的 ID，而非層數、graphic/type 或數量。元資料 Any 字串形式
# 反映兩種可能的結果類型。

SUB Main()
    # Rhand 選擇層 1。如果成功，hand — hex-字串；如果不存在，則編號為 0。
    # STR 可讓您顯示兩種可能的類型。結果不能誤認為graphic武器。

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- Rhand 選擇層 1。如果成功，hand — hex-字串；如果不存在，則編號為 0。
- STR 可讓您顯示兩種可能的類型。結果不能誤認為graphic武器。

### 數位圖層和項目屬性

```vb
# 數位圖層和項目屬性
#
# 尋找您自己角色裝備的指定層上的物品。
#
# 數位形式傳回 Integer - serial（表示項目）或 0（表示空/無效圖層）。
# 如果找到該項目，則字串形式傳回 "0x40001001" 形式的 String，否則傳回 Integer 0。這個
# 商品的 ID，而非層數、graphic/type 或數量。元資料 Any 字串形式
# 反映兩種可能的結果類型。

SUB Main()
    # 編號2選擇TwoHanded。此形式始終傳回 Integer。
    # Exists 檢查該項目的屬性是否可以讀取。 GetGraphic 回傳一個單獨的
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**參數與執行說明:**

- 編號2選擇TwoHanded。此形式始終傳回 Integer。
- Exists 檢查該項目的屬性是否可以讀取。 GetGraphic 傳回一個單獨的 type。

### 取得背包並檢查無效層

```vb
# 取得背包並檢查無效層
#
# 尋找您自己角色裝備的指定層上的物品。
#
# 數位形式傳回 Integer - serial（表示項目）或 0（表示空/無效圖層）。
# 如果找到該項目，則字串形式傳回 "0x40001001" 形式的 String，否則傳回 Integer 0。這個
# 商品的 ID，而非層數、graphic/type 或數量。元資料 Any 字串形式
# 反映兩種可能的結果類型。

SUB Main()
    # 21——層Backpack；在裝載設備之前，結果 0 是可能的。
    # 257 在列表之外，並且始終給出 0。這不是 1 層的替代名稱。

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**參數與執行說明:**

- 21——層Backpack；在裝載設備之前，結果 0 是可能的。
- 257 在列表之外，並且始終給出 0。這不是 1 層的替代名稱。

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
