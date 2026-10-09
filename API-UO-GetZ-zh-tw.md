# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取載入物件或目前字元的 Z 欄位。

## 完整語法

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## 參數

- `id` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.
- `ObjID` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.

## 傳回值

Integer — Z 的高度。對於未知對象，傳回 0。零也是一個有效的座標。高度可以是負值；這不是設備層或靜態索引。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。
- 對於地面上的角色或物體，這是世界座標。容器 X/Y 內的物品被指定在 Gump 內的位置；該指令不會將它們轉換為擁有者的世界座標。
- 讀取物件的當前座標。該指令不會將等待確認的步驟轉換為路線計算。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetZ

讀取載入物件或目前字元的 Z 欄位。

報名表：
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。

測試片段C#：
```csharp
public int GetZ() => GetZ("self");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetZ`.

#### 2. GetZ

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

測試片段C#：
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetZ`.

#### 3. GetZ

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於地面上的角色或物體，這是世界座標。容器 X/Y 內的物品被指定在 Gump 內的位置；該指令不會將它們轉換為擁有者的世界座標。

測試片段C#：
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetZ`.

#### 4. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

讀取物件的當前座標。該指令不會將等待確認的步驟轉換為路線計算。

測試片段C#：
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 5. GetZ

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

讀取物件的當前座標。該指令不會將等待確認的步驟轉換為路線計算。

測試片段C#：
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

Integer — Z 的高度。對於未知對象，傳回 0。零也是一個有效的座標。高度可以是負值；這不是設備層或靜態索引。


## 範例

### 讀取你的座標

```vb
# 讀取你的座標
#
# 讀取載入物件或目前字元的 Z 欄位。
#
# Integer — Z 的高度。對於未知對象，傳回 0。零也是可以接受的
# 座標。高度可以是負值；這不是設備層或靜態索引。

SUB Main()
    # 不含參數的形式選擇 self，即目前字元。
    # position 包含 Z 的高度，而不是 serial 的高度。

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**參數與執行說明:**

- 不含參數的形式選擇 self，即目前字元。
- position 包含 Z 的高度，而不是 serial 的高度。

### 與選定的字元進行比較

```vb
# 與選定的字元進行比較
#
# 讀取載入物件或目前字元的 Z 欄位。
#
# Integer — Z 的高度。對於未知對象，傳回 0。零也是可以接受的
# 座標。高度可以是負值；這不是設備層或靜態索引。

SUB Main()
    # lasttarget 應指向地面上已載入的角色或物品。
    # delta - 沿著一個軸的差異。它不是路線的長度；而是路線的長度。该值可能是
    # 消極的。

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**參數與執行說明:**

- lasttarget 應指向地面上已載入的角色或物品。
- delta - 沿著一個軸的差異。它不是路線的長度；而是路線的長度。该值可能为负数。

### 記住要點，稍後比較

```vb
# 記住要點，稍後比較
#
# 讀取載入物件或目前字元的 Z 欄位。
#
# Integer — Z 的高度。對於未知對象，傳回 0。零也是可以接受的
# 座標。高度可以是負值；這不是設備層或靜態索引。

SUB Main()
    # id="self" 是字元選擇的明確形式。 WAIT=500 毫秒。
    # 比較僅顯示 Z 軸的變化。改變另一個軸或在這裡旋轉不是
    # 被考虑在内。

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**參數與執行說明:**

- id="self" 是字元選擇的明確形式。 WAIT=500 毫秒。
- 比較僅顯示 Z 軸的變化。這裡不考慮改變另一個軸或旋轉。

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
