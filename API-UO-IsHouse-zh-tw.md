# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查載入物件的 multi 屬性：房屋、船或其他多塊結構。

## 完整語法

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## 參數

- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。

## 傳回值

Integer 1 是具有 IsMulti 特性的物品。 Integer 0 是常規物品，mobile 是未知或遠程物品。該名稱並不將結果限制為房屋：船舶也可以給出 1。球隊不返回主場、地區或地區。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查載入物件的 multi 屬性：房屋、船或其他多塊結構。

報名表：
```text
UO.IsHouse(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. IsHouse

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsHouse`.

Integer 1 是具有 IsMulti 特性的物品。 Integer 0 是常規物品，mobile 是未知或遠程物品。該名稱並不將結果限制為房屋：船舶也可以給出 1。球隊不返回主場、地區或地區。


## 範例

### 檢查所選設計

```vb
# 檢查所選設計
#
# 檢查載入物件的 multi 屬性：房屋、船舶或其他多層
# 設計。
#
# Integer 1 是具有 IsMulti 特質的物品。 Integer 0 - 普通物品，mobile，未知或
# 遠端對象。該名稱並不將結果限制為房屋：船舶也可以給出 1。
# 球隊不返回主場、地區或地區。

SUB Main()
    # target 應包含物件 multi 的 serial，而不是單獨牆的 graphic。
    # 1表示multi級；這並不能證明該結構是住宅大樓。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**參數與執行說明:**

- target 應包含物件 multi 的 serial，而不是單獨牆的 graphic。
- 1表示multi級；這並不能證明該結構是住宅大樓。

### 將 multi 與常規物品分開

```vb
# 將 multi 與常規物品分開
#
# 檢查載入物件的 multi 屬性：房屋、船舶或其他多層
# 設計。
#
# Integer 1 是具有 IsMulti 特質的物品。 Integer 0 - 普通物品，mobile，未知或
# 遠端對象。該名稱並不將結果限制為房屋：船舶也可以給出 1。
# 球隊不返回主場、地區或地區。

SUB Main()
    # 首先，檢查是否存在，然後排除 mobile。
    # 沒有 Exists 的零可能意味著沒有對象，而不是普通對象。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 首先，檢查是否存在，然後排除 mobile。
- 沒有 Exists 的零可能意味著沒有對象，而不是普通對象。

### 不要將角色的位置與房屋物體混淆

```vb
# 不要將角色的位置與房屋物體混淆
#
# 檢查載入物件的 multi 屬性：房屋、船舶或其他多層
# 設計。
#
# Integer 1 是具有 IsMulti 特質的物品。 Integer 0 - 普通物品，mobile，未知或
# 遠端對象。該名稱並不將結果限制為房屋：船舶也可以給出 1。
# 球隊不返回主場、地區或地區。

SUB Main()
    # self - mobile，因此即使在房子內部，第一個結果也等於 0。
    # 要測試設計，請傳遞自己的 serial；團隊並沒有在附近尋找房子
    # 性格。

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**參數與執行說明:**

- self - mobile，因此即使在房子內部，第一個結果也等於 0。
- 要測試設計，請傳遞自己的 serial；團隊並不是在角色周圍尋找房子。

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
