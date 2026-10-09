# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。

## 完整語法

```text
UO.GetTitle(ObjID:Any) -> Any
```

## 參數

- `ObjID` — 強制 serial/ID 對象，不是 type 也不是 cliloc。允許為 Integer、十進位/hex 字串、self、backpack、lasttarget、finditem 或名稱 AddObject。 0表示沒有物體。

## 傳回值

String — Mobile 的 Title 欄位的文字。如果標題未知、物件不是字元或缺少 ID，則為空字串。它不是 serial，也不是全名，也不是屬性陣列。 GetAltName 使用與 GetTitle 相同的欄位。

## 行為

- 呼叫本身讀取本地數據，不等待伺服器，也不發送單擊。要請求姓名/頭銜，請單獨使用 ClickOnObject；回應是異步到來的。
- 對於現有字符，空字串也是可接受的。 Exists 檢查回答了另一個問題 - 物件是否已載入。
- 主目錄： Title 欄位。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。

報名表：
```text
UO.GetTitle(ObjID:Any) -> Any
```

呼叫本身讀取本地數據，不等待伺服器，也不發送單擊。要請求姓名/頭銜，請單獨使用 ClickOnObject；回應是異步到來的。

測試片段C#：
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetTitle

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於現有字符，空字串也是可接受的。 Exists 檢查回答了另一個問題 - 物件是否已載入。

測試片段C#：
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTitle`.

String — Mobile 的 Title 欄位的文字。如果標題未知、物件不是字元或缺少 ID，則為空字串。它不是 serial，也不是全名，也不是屬性陣列。 GetAltName 使用與 GetTitle 相同的欄位。


## 範例

### 你的角色的頭銜

```vb
# 你的角色的頭銜
#
# 讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。
#
# String — Mobile 的 Title 欄位的文字。如果標題未知，則為空字串，但物件未知
# 字元或 ID 遺失。它不是 serial，也不是全名，也不是屬性陣列。 GetAltName
# 使用與 GetTitle 相同的欄位。

SUB Main()
    # ObjID=self 是目前客戶端的角色。
    # title 僅包含標題；空白欄位並不意味著腳本錯誤。

    VAR title = UO.GetTitle('self')
    UO.Print(title)
END SUB
```

**參數與執行說明:**

- ObjID=self 是目前客戶端的角色。
- title 僅包含標題；空白欄位並不意味著腳本錯誤。

### 檢查所選字符

```vb
# 檢查所選字符
#
# 讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。
#
# String — Mobile 的 Title 欄位的文字。如果標題未知，則為空字串，但物件未知
# 字元或 ID 遺失。它不是 serial，也不是全名，也不是屬性陣列。 GetAltName
# 使用與 GetTitle 相同的欄位。

SUB Main()
    # ObjID=id — 最後一個目標的 serial。 GetName和標題分開讀。
    # 專案目標沒有 Title 字段，並且將給出空字串。

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- ObjID=id — 最後一個目標的 serial。 GetName和標題分開讀。
- 專案目標沒有 Title 字段，並且將給出空字串。

### 閱讀前請求姓名

```vb
# 閱讀前請求姓名
#
# 讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。
#
# String — Mobile 的 Title 欄位的文字。如果標題未知，則為空字串，但物件未知
# 字元或 ID 遺失。它不是 serial，也不是全名，也不是屬性陣列。 GetAltName
# 使用與 GetTitle 相同的欄位。

SUB Main()
    # 350 — 點擊後以毫秒為單位的暫停範例；這不是 getter 參數。
    # 伺服器可能會稍後回應，也可能不會傳輸標題。保留對空字串的處理。

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**參數與執行說明:**

- 350 — 點擊後以毫秒為單位的暫停範例；這不是 getter 參數。
- 伺服器可能會稍後回應，也可能不會傳輸標題。保留對空字串的處理。

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
