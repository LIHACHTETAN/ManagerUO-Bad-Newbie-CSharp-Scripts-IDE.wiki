# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從遊戲檔案翻譯 cliloc 模板並取代傳遞的參數。

## 完整語法

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## 參數

- `ClilocID` — 強制 Integer 是本地化訊息的 ID，而不是物件的 serial，也不是 graphic。例如，row[0] 中的數字結果為 GetTooltipRec。
- `Params` — 強制 Array<String> 替換順序為 ~1_...~、~2_...~。允許有一個標量值：它成為一個字串的陣列。對於不帶參數的模板，可以傳遞空字串。元素#number引用另一個cliloc。元素轉換為字串；最好明確傳遞字串。

## 傳回值

String - 翻譯後的模板，取代自 Params。如果沒有 cliloc 載入器，則傳回空字串。如果 ID 未知，載入的 ClilocLoader 將傳回診斷文字 MegaCliloc: missing 以及此編號和取代參數。不返回 cliloc ID 或成功標誌。

## 行為

- 讀取遊戲檔案並且不發送網路請求。 Params透過選項卡連接並傳輸到ClilocLoader。外部函數DWScript有附加形式，沒有Params；在此 BASIC 註冊中，兩個參數都是必需的。
- 對於物件屬性，首先GetTooltipRec(ObjID)：訊息號碼和物件不同ID。對於所有屬性的完成文本，請使用 GetTooltip(ObjID)。
- 主目錄：

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

從遊戲檔案翻譯 cliloc 模板並取代傳遞的參數。此階段稱為`GetClilocById`。讀取遊戲檔案並且不發送網路請求。 Params透過接頭連接並傳輸到ClilocLoader。外部函數DWScript有附加形式，沒有Params；在此 BASIC 註冊中，兩個參數都是必需的。對於物件屬性，首先GetTooltipRec(ObjID)：訊息號碼和物件不同ID。對於所有屬性的完成文本，請使用 GetTooltip(ObjID)。主要參考：

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

`GetClilocById` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetClilocById`.

外部指令的結果：String - 翻譯後的模板，並替換為 Params。如果沒有 cliloc 載入器，則傳回空字串。如果 ID 未知，載入的 ClilocLoader 將傳回診斷文字 MegaCliloc: missing 以及此編號和取代參數。不返回 cliloc ID 或成功標誌。


## 範例

### 沒有通配符的模式

```vb
# 沒有通配符的模式
#
# 從遊戲檔案翻譯 cliloc 模板並取代傳遞的參數。
#
# String - 翻譯後的模板，取代自 Params。如果沒有 cliloc 載入器，則傳回空字串。如果 ID 未知，載入的 ClilocLoader 將傳回診斷文字
# MegaCliloc: missing 以及此編號和取代參數。不返回 cliloc ID 或成功標誌。

SUB Main()
    # ClilocID=1042971 - 範例數字；替換為您需要的。 Params 是作為唯一空值傳遞的空字串。
    # 對於沒有通配符標記的模式，空參數不會變更文字。如果模板需要數據，請傳遞數組，如下例所示。

    # ClilocID=1042971 - 範例數字；替換為您需要的。 Params 是作為唯一空值傳遞的空字串。
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**參數與執行說明:**

- ClilocID=1042971 - 範例數字；替換為您需要的。 Params 是作為唯一空值傳遞的空字串。
- 對於沒有通配符標記的模式，空參數不會變更文字。如果模板需要數據，請傳遞數組，如下例所示。

### 傳遞兩個值

```vb
# 傳遞兩個值
#
# 從遊戲檔案翻譯 cliloc 模板並取代傳遞的參數。
#
# String - 翻譯後的模板，取代自 Params。如果沒有 cliloc 載入器，則傳回空字串。如果 ID 未知，載入的 ClilocLoader 將傳回診斷文字
# MegaCliloc: missing 以及此編號和取代參數。不返回 cliloc ID 或成功標誌。

SUB Main()
    # ClilocID=1042971 是模板的範例。 args[0]和args[1]佔據第一和第二個參數的位置。
    # 索引 DIM[1] 建立兩個元素：0 到 1。使用需要適當參數的 ID 模板。

    # ClilocID=1042971 是模板的範例。 args[0]和args[1]佔據第一和第二個參數的位置。
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**參數與執行說明:**

- ClilocID=1042971 是模板的範例。 args[0]和args[1]佔據第一和第二個參數的位置。
- 索引 DIM[1] 建立兩個元素：0 到 1。使用需要適當參數的 ID 模板。

### 翻譯第一個不動產

```vb
# 翻譯第一個不動產
#
# 從遊戲檔案翻譯 cliloc 模板並取代傳遞的參數。
#
# String - 翻譯後的模板，取代自 Params。如果沒有 cliloc 載入器，則傳回空字串。如果 ID 未知，載入的 ClilocLoader 將傳回診斷文字
# MegaCliloc: missing 以及此編號和取代參數。不返回 cliloc ID 或成功標誌。

SUB Main()
    # 第一個參數是 clilocID 屬性；第二個是他完成的陣列Params。
    # 檢查至少一筆記錄的存在。所有參數均從伺服器接收並與其 ID 一起傳輸。

    # 第一個參數是 clilocID 屬性；第二個是他完成的陣列Params。
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**參數與執行說明:**

- 第一個參數是 clilocID 屬性；第二個是他完成的陣列Params。
- 檢查至少一筆記錄的存在。所有參數均從伺服器接收並與其 ID 一起傳輸。

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
