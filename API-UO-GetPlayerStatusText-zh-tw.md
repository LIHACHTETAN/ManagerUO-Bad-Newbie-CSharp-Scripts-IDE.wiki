# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

產生物件名稱和健康狀況的簡短文字。

## 完整語法

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## 參數

- `ObjID` — Serial/ID 具體對象： Integer, 小數/hex-字串或設定別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type.

## 傳回值

String 格式為「名稱 HP/MaxHP」。例如"Raven 75/100"。對於未知對象，通常為 " 0/0" 並帶有前導空格。這是文本，而不是結構，Boolean 或開放狀態命令。

## 行為

- 無需請求更新即可讀取 GetName/GetHP/GetMaxHP。不要按空格解析文字以獲得 ID 或 HP：名稱可能包含空格，對數字使用單獨的 getter 指令。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

產生物件名稱和健康狀況的簡短文字。此階段呼叫`GetName`、`GetHP`、`GetMaxHP`。無需請求更新即可閱讀 GetName/GetHP/GetMaxHP。不要按空格解析文字以獲得 ID 或 HP：名稱可能包含空格，對數字使用單獨的 getter 指令。

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

#### 3. GetHP

`GetHP` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetHP`.

#### 4. GetMaxHP

`GetMaxHP` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMaxHP`.

外部指令的結果：String，格式為「name HP/MaxHP」。例如"Raven 75/100"。對於未知對象，通常為 " 0/0" 並帶有前導空格。這是文本，而不是結構，Boolean 或開放狀態命令。


## 範例

### 顯示您的健康狀況

```vb
# 顯示您的健康狀況
#
# 產生物件名稱和健康狀況的簡短文字。
#
# String 格式為「名稱 HP/MaxHP」。例如"Raven 75/100"。對於未知對象，通常為 " 0/0" 並帶有前導空格。這是文本，而不是結構，Boolean 或開放狀態命令。

SUB Main()
    # ObjID=self - 目前字元。
    # Print 在日誌中顯示完成的文字。

    # ObjID=self - 目前字元。
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**參數與執行說明:**

- ObjID=self - 目前字元。
- Print 在日誌中顯示完成的文字。

### 顯示前檢查目標

```vb
# 顯示前檢查目標
#
# 產生物件名稱和健康狀況的簡短文字。
#
# String 格式為「名稱 HP/MaxHP」。例如"Raven 75/100"。對於未知對象，通常為 " 0/0" 並帶有前導空格。這是文本，而不是結構，Boolean 或開放狀態命令。

SUB Main()
    # 最後一個目標的ObjID=serial。
    # Exists 阻止未知物件的輸出，如 0/0。

    # 最後一個目標的ObjID=serial。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**參數與執行說明:**

- 最後一個目標的ObjID=serial。
- Exists 阻止未知物件的輸出，如 0/0。

### 保存兩張圖片

```vb
# 保存兩張圖片
#
# 產生物件名稱和健康狀況的簡短文字。
#
# String 格式為「名稱 HP/MaxHP」。例如"Raven 75/100"。對於未知對象，通常為 " 0/0" 並帶有前導空格。這是文本，而不是結構，Boolean 或開放狀態命令。

SUB Main()
    # 500 - 讀數之間的毫秒數。
    # 比較的是名字/HP的文字，並不是角色的所有特徵。

    # 500 - 讀數之間的毫秒數。
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**參數與執行說明:**

- 500 - 讀數之間的毫秒數。
- 比較的是名字/HP的文字，並不是角色的所有特徵。

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
