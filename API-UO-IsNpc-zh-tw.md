# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查物件是否為mobile：NPC、怪獸或包含self的玩家角色。

## 完整語法

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## 參數

- `id` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。僅在 IsNpc 也沒有參數的註冊形式：使用 self.
- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。僅在 IsNpc 也沒有參數的註冊形式：使用 self.

## 傳回值

Integer 1 - 已加載，未刪除 mobile。 Integer 0 是 serial 或遠端物件未知的項目。 IsNPC這個名字並不意味著「僅限非玩家角色」：你自己的角色和其他玩家也給出1。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- IsNpc 和 IsNPC 名稱相同，不區分大小寫。這個結果不能可靠地區分玩家和NPC；這種區分的規則取決於伺服器。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. IsNpc

檢查物件是否為mobile：NPC、怪獸或包含self的玩家角色。

報名表：
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsNpc`.

#### 2. IsNpc

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsNpc`.

#### 3. IsNpc

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

IsNpc 和 IsNPC 名稱相同，不區分大小寫。這個結果無法可靠地區分玩家和NPC；這種區分的規則取決於伺服器。

測試片段C#：
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsNpc`.

#### 4. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

IsNpc 和 IsNPC 名稱相同，不區分大小寫。這個結果無法可靠地區分玩家和NPC；這種區分的規則取決於伺服器。

測試片段C#：
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 5. IsNpc

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

IsNpc 和 IsNPC 名稱相同，不區分大小寫。這個結果無法可靠地區分玩家和NPC；這種區分的規則取決於伺服器。

測試片段C#：
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsNpc`.

Integer 1 - 已加載，未刪除 mobile。 Integer 0 是 serial 或遠端物件未知的項目。 IsNPC這個名字並不意味著「僅限非玩家角色」：你自己的角色和其他玩家也給出1。


## 範例

### 檢查一下你自己的性格

```vb
# 檢查一下你自己的性格
#
# 檢查物件是否為mobile：NPC、怪獸或包含self的玩家角色。
#
# Integer 1 - 已加載，未刪除 mobile。 Integer 0 - serial 未知的物品或
# 遠端對象。 IsNPC這個名字並不意味著「僅限非玩家角色」：自己的角色
# 而其他玩家也給了1。

SUB Main()
    # 空括號選擇 self。 mobile 是 1/0，而不是 serial 字元。
    # 這支球隊並不排斥它的個性。

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**參數與執行說明:**

- 空括號選擇 self。 mobile 是 1/0，而不是 serial 字元。
- 這支球隊並不排斥它的個性。

### 區分mobile、物體和未知目標

```vb
# 區分mobile、物體和未知目標
#
# 檢查物件是否為mobile：NPC、怪獸或包含self的玩家角色。
#
# Integer 1 - 已加載，未刪除 mobile。 Integer 0 - serial 未知的物品或
# 遠端對象。 IsNPC這個名字並不意味著「僅限非玩家角色」：自己的角色
# 而其他玩家也給了1。

SUB Main()
    # 必須提前選擇lasttarget。 Exists先分離出未知物體。
    # 第二次檢查得到 serial target。它不會將玩家歸類為敵人。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 必須提前選擇lasttarget。 Exists先分離出未知物體。
- 第二次檢查得到 serial target。它不會將玩家歸類為敵人。

### 僅讀取 mobile 的命中

```vb
# 僅讀取 mobile 的命中
#
# 檢查物件是否為mobile：NPC、怪獸或包含self的玩家角色。
#
# Integer 1 - 已加載，未刪除 mobile。 Integer 0 - serial 未知的物品或
# 遠端對象。 IsNPC這個名字並不意味著「僅限非玩家角色」：自己的角色
# 而其他玩家也給了1。

SUB Main()
    # 首先，檢查物件類型，然後讀取客戶端已知的欄位 HP。
    # 其他人的點擊量可以被伺服器標準化。 IsNpc 不請求完整狀態。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**參數與執行說明:**

- 首先，檢查物件類型，然後讀取客戶端已知的欄位 HP。
- 其他人的點擊量可以被伺服器標準化。 IsNpc 不請求完整狀態。

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
