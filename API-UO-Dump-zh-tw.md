# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印客戶端已知的物件的診斷快照。

## 完整語法

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## 參數

- `object` — 可選serial/連結。如果沒有參數，則使用 bridge.LastTarget。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 此訊息包含serial為0xXXXXXXXX、名稱、graphic/type、hue和X/Y/Z。這些欄位是從本機模型中讀取的；遺失的物件給予空名稱和空欄位。該命令不請求新鮮的 server properties。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

列印客戶端已知的物件的診斷快照。此階段調用`GetName`、`GetGraphics`、`GetColor`、`GetX`、`GetY`、`GetZ`。此訊息包含serial為0xXXXXXXXX、名稱、graphic/type、hue和X/Y/Z。這些欄位是從本機模型中讀取的；遺失的物件給予空名稱和空欄位。該命令不請求新鮮的 server properties。

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

#### 3. GetGraphics

`GetGraphics` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGraphics`.

#### 4. GetColor

`GetColor` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetColor`.

#### 5. GetX

`GetX` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 6. GetY

`GetY` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 7. GetZ

`GetZ` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 最後一個目標的快照

```vb
# 最後一個目標的快照
#
# 列印客戶端已知的物件的診斷快照。
#
# Unit - 沒有回傳值。

SUB Main()
    # 缺少參數意味著 LastTarget。

    # 缺少參數意味著 LastTarget。
    UO.Dump()
END SUB
```

**參數與執行說明:**

- 缺少參數意味著 LastTarget。

### 自拍

```vb
# 自拍
#
# 列印客戶端已知的物件的診斷快照。
#
# Unit - 沒有回傳值。

SUB Main()
    # 所有欄位都特定於您自己的角色。

    # 所有欄位都特定於您自己的角色。
    UO.Dump('self')
END SUB
```

**參數與執行說明:**

- 所有欄位都特定於您自己的角色。

### 已驗證物件的快照

```vb
# 已驗證物件的快照
#
# 列印客戶端已知的物件的診斷快照。
#
# Unit - 沒有回傳值。

SUB Main()
    # Exists 檢查將缺少的模型與具有零字段的物件分開。

    # Exists 檢查將缺少的模型與具有零字段的物件分開。
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**參數與執行說明:**

- Exists 檢查將缺少的模型與具有零字段的物件分開。

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
