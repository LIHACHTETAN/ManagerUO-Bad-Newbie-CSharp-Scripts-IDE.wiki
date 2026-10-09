# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取客戶已知的物品或角色的名稱。

## 完整語法

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## 參數

- `id` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.
- `ObjID` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.

## 傳回值

String 是物件的名稱。未知物件或尚未取得的名稱會導致空字串 ""。這不是 serial，不是 type，也不是 tooltip 的完整屬性清單。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetName

讀取客戶已知的物品或角色的名稱。此階段調用`GetName`、`GetGraphics`、`GetColor`、`GetLayer`、`ContainerOf`。讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。未知物件和尚未檢索的屬性可以具有 null/空值。檢查 Exists 和特定操作的條件。

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetName`.

#### 2. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetName() => GetName("self");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetName`.

#### 3. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetName`.

#### 4. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetName`。

```csharp
public string GetName(int id) => bridge.GetName(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetName`.

#### 5. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetName`。

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 6. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

#### 7. GetGraphics

`GetGraphics` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGraphics`.

#### 8. GetColor

`GetColor` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetColor`.

#### 9. GetLayer

`GetLayer` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLayer`.

#### 10. ContainerOf

`ContainerOf` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ContainerOf`.

外部指令的結果：String - 物件名稱。未知物件或尚未取得的名稱會導致空字串 ""。這不是 serial，不是 type，也不是 tooltip 的完整屬性清單。


## 範例

### 列印角色名稱

```vb
# 列印角色名稱
#
# 讀取客戶已知的物品或角色的名稱。
#
# String 是物件的名稱。未知物件或尚未取得的名稱會導致空字串 ""。這不是 serial，不是 type，也不是 tooltip 的完整屬性清單。

SUB Main()
    # 如果沒有參數，則使用 self。
    # 結果是名稱的文本，可以直接顯示。

    # 如果沒有參數，則使用 self。
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**參數與執行說明:**

- 如果沒有參數，則使用 self。
- 結果是名稱的文本，可以直接顯示。

### 行程未知目標名稱

```vb
# 行程未知目標名稱
#
# 讀取客戶已知的物品或角色的名稱。
#
# String 是物件的名稱。未知物件或尚未取得的名稱會導致空字串 ""。這不是 serial，不是 type，也不是 tooltip 的完整屬性清單。

SUB Main()
    # lasttarget — 物件別名。 GetName不開新的target。
    # 空名稱並不能證明物件不存在：首先，有關 serial 的資訊可能沒有名稱。

    # lasttarget — 物件別名。 GetName不開新的target。
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**參數與執行說明:**

- lasttarget — 物件別名。 GetName不開新的target。
- 空名稱並不能證明物件不存在：首先，有關 serial 的資訊可能沒有名稱。

### 比較名稱不區分大小寫

```vb
# 比較名稱不區分大小寫
#
# 讀取客戶已知的物品或角色的名稱。
#
# String 是物件的名稱。未知物件或尚未取得的名稱會導致空字串 ""。這不是 serial，不是 type，也不是 tooltip 的完整屬性清單。

SUB Main()
    # LCASE 將字串轉換為小寫以進行比較。
    # 該名稱由伺服器設定並且可以本地化。若要按圖形類型選擇，請使用 FindType/GetGraphic。

    # LCASE 將字串轉換為小寫以進行比較。
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**參數與執行說明:**

- LCASE 將字串轉換為小寫以進行比較。
- 該名稱由伺服器設定並且可以本地化。若要按圖形類型選擇，請使用 FindType/GetGraphic。

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
