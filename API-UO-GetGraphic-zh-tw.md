# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。

## 完整語法

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## 參數

- `id` — 特定物件的 Serial 或可解析的別名，例如 "self"、"backpack"、"lasttarget" 或儲存的名稱 AddObject。 Graphic/type這裡不傳輸。無參形式使用 self。

## 傳回值

"0x0EED" 形式的 String - 圖形 type/body 物件。這不是獨特的 ID/serial。對於未知對象，bridge 傳回 graphic 0，其格式為 "0x0000"。此指令不回傳 true/false。

## 行為

- 此命令讀取客戶端的本機資料。它不發送target，也不更改伺服器上的物件。
- 數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性值。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetGraphics

讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。此命令讀取客戶端的本機資料。它不發送target，也不更改伺服器上的物件。數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性值。

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGraphics`.

#### 2. GetGraphics

`GetGraphics` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGraphics`.

#### 3. GetGraphics

`GetGraphics` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetGraphics`。

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGraphics`.

#### 4. GetGraphics

`GetGraphics` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGraphics`.

外部指令的結果："0x0EED" 形式的 String - 物件的圖形 type/body。這不是獨特的 ID/serial。對於未知對象，bridge 傳回 graphic 0，其格式為 "0x0000"。此指令不回傳 true/false。


## 範例

### 檢查找到的項目的 type

```vb
# 檢查找到的項目的 type
#
# 讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。
#
# "0x0EED" 形式的 String - 圖形 type/body 物件。這不是獨特的 ID/serial。對於未知對象，bridge 傳回 graphic 0，其格式為
# "0x0000"。此指令不回傳 true/false。

SUB Main()
    # FindType 收到 type 黃金並返回 serial。
    # GetGraphic(serial) 傳回文字 "0x0EED"；變數 item 和 graphic 有不同的意義。

    # FindType 收到 type 黃金並返回 serial。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**參數與執行說明:**

- FindType 收到 type 黃金並返回 serial。
- GetGraphic(serial) 傳回文字 "0x0EED"；變數 item 和 graphic 有不同的意義。

### 讀取 body 你的角色

```vb
# 讀取 body 你的角色
#
# 讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。
#
# "0x0EED" 形式的 String - 圖形 type/body 物件。這不是獨特的 ID/serial。對於未知對象，bridge 傳回 graphic 0，其格式為
# "0x0000"。此指令不回傳 true/false。

SUB Main()
    # 不含參數的形式使用 self。
    # body是角色的外觀代碼，而不是他的serial。

    # 不含參數的形式使用 self。
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**參數與執行說明:**

- 不含參數的形式使用 self。
- body是角色的外觀代碼，而不是他的serial。

### 將讀取的 graphic 傳遞到新搜尋

```vb
# 將讀取的 graphic 傳遞到新搜尋
#
# 讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。
#
# "0x0EED" 形式的 String - 圖形 type/body 物件。這不是獨特的 ID/serial。對於未知對象，bridge 傳回 graphic 0，其格式為
# "0x0000"。此指令不回傳 true/false。

SUB Main()
    # lastobject——樣品； graphic 是字串 hex，FindType 將其接受為 type。
    # -1允許任何顏色，backpack指定搜尋區域。 sameType 又是 serial。

    # lastobject——樣品； graphic 是字串 hex，FindType 將其接受為 type。
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**參數與執行說明:**

- lastobject——樣品； graphic 是字串 hex，FindType 將其接受為 type。
- -1允許任何顏色，backpack指定搜尋區域。 sameType 又是 serial。

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
