# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取載入物件或目前字元的 Y 欄位。

## 完整語法

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## 參數

- `id` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.
- `ObjID` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.

## 傳回值

Integer — 座標 Y。對於未知對象，傳回 0。零也是一個有效的座標。在世界物體的單元格中測量；這些不是螢幕像素。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。
- 對於地面上的角色或物體，這是世界座標。容器 X/Y 內的物品被指定在 Gump 內的位置；該指令不會將它們轉換為擁有者的世界座標。
- 讀取物件的當前座標。該指令不會將等待確認的步驟轉換為路線計算。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetY

讀取載入物件或目前字元的 Y 欄位。

報名表：
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。

測試片段C#：
```csharp
public int GetY() => GetY("self");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetY`.

#### 2. GetY

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

測試片段C#：
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetY`.

#### 3. GetY

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於地面上的角色或物體，這是世界座標。容器 X/Y 內的物品被指定在 Gump 內的位置；該指令不會將它們轉換為擁有者的世界座標。

測試片段C#：
```csharp
public int GetY(int id) => bridge.GetY(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetY`.

#### 4. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

讀取物件的當前座標。該指令不會將等待確認的步驟轉換為路線計算。

測試片段C#：
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 5. GetY

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

讀取物件的當前座標。該指令不會將等待確認的步驟轉換為路線計算。

測試片段C#：
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

Integer — 座標 Y。對於未知對象，傳回 0。零也是一個有效的座標。在世界物體的單元格中測量；這些不是螢幕像素。


## 範例

### 讀取你的座標

```vb
# 讀取你的座標
#
# 讀取載入物件或目前字元的 Y 欄位。
#
# Integer — 座標 Y。對於未知對象，傳回 0。零也是
# 有效坐标。在世界物體的單元格中測量；這些不是螢幕像素。

SUB Main()
    # 不含參數的形式選擇 self，即目前字元。
    # position 包含座標 Y，而不是 serial。

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**參數與執行說明:**

- 不含參數的形式選擇 self，即目前字元。
- position 包含座標 Y，而不是 serial。

### 與選定的字元進行比較

```vb
# 與選定的字元進行比較
#
# 讀取載入物件或目前字元的 Y 欄位。
#
# Integer — 座標 Y。對於未知對象，傳回 0。零也是
# 有效坐标。在世界物體的單元格中測量；這些不是螢幕像素。

SUB Main()
    # lasttarget 應指向地面上已載入的角色或物品。
    # delta - 沿著一個軸的差異。它不是路線的長度；而是路線的長度。该值可能是
    # 消極的。

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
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
# 讀取載入物件或目前字元的 Y 欄位。
#
# Integer — 座標 Y。對於未知對象，傳回 0。零也是
# 有效坐标。在世界物體的單元格中測量；這些不是螢幕像素。

SUB Main()
    # id="self" 是字元選擇的明確形式。 WAIT=500 毫秒。
    # 比較僅顯示 Y 軸的變化。改變另一個軸或在這裡旋轉不是
    # 被考虑在内。

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**參數與執行說明:**

- id="self" 是字元選擇的明確形式。 WAIT=500 毫秒。
- 比較僅顯示 Y 軸的變化。這裡不考慮改變另一個軸或旋轉。

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
