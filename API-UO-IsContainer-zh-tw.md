# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查載入項目的 tiledata 圖形類型中的 Container 標誌。

## 完整語法

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## 參數

- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。

## 傳回值

Integer 1 - 已知項目在其 graphic 資料中具有容器屬性。 Integer 0 - 沒有這樣的標誌，物件是mobile，未知或已刪除。這不是容器中物品的數量，不是打開口香糖的標誌，也不是對內容物訪問的確認。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查載入項目的 tiledata 圖形類型中的 Container 標誌。

報名表：
```text
UO.IsContainer(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. IsContainer

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsContainer`.

Integer 1 - 已知項目在其 graphic 資料中具有容器屬性。 Integer 0 - 沒有這樣的標誌，物件是mobile，未知或已刪除。這不是容器中物品的數量，不是打開口香糖的標誌，也不是對內容物訪問的確認。


## 範例

### 檢查最後使用的項目

```vb
# 檢查最後使用的項目
#
# 檢查載入項目的 tiledata 圖形類型中的 Container 標誌。
#
# Integer 1 - 已知項目在其 graphic 資料中具有容器屬性。 Integer 0 —
# 沒有這樣的標誌，該物件是mobile，未知或已刪除。這不是裡面東西的數量
# 容器，不是打開口香糖的標誌，也不是內容物訪問的確認。

SUB Main()
    # item 是物件 lastobject 的 serial，而不是其 type。
    # 此命令僅讀取容器屬性，並不會開啟它。

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**參數與執行說明:**

- item 是物件 lastobject 的 serial，而不是其 type。
- 此命令僅讀取容器屬性，並不會開啟它。

### 搜尋前選擇容器

```vb
# 搜尋前選擇容器
#
# 檢查載入項目的 tiledata 圖形類型中的 Container 標誌。
#
# Integer 1 - 已知項目在其 graphic 資料中具有容器屬性。 Integer 0 —
# 沒有這樣的標誌，該物件是mobile，未知或已刪除。這不是裡面東西的數量
# 容器，不是打開口香糖的標誌，也不是內容物訪問的確認。

SUB Main()
    # bag 必須事先選定，且內容必須為客戶所知。
    # FindType 接收 type 金幣、任何 hue 和 serial 容器。空結果不能證明
    # 伺服器容器是空的。

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**參數與執行說明:**

- bag 必須事先選定，且內容必須為客戶所知。
- FindType 接收 type 金幣、任何 hue 和 serial 容器。空結果並不能證明伺服器容器是空的。

### 分別檢查可用性和分類

```vb
# 分別檢查可用性和分類
#
# 檢查載入項目的 tiledata 圖形類型中的 Container 標誌。
#
# Integer 1 - 已知項目在其 graphic 資料中具有容器屬性。 Integer 0 —
# 沒有這樣的標誌，該物件是mobile，未知或已刪除。這不是裡面東西的數量
# 容器，不是打開口香糖的標誌，也不是內容物訪問的確認。

SUB Main()
    # Exists 和 IsContainer 對同一 serial 回答不同的問題。
    # 如果tiledata不合適或尚未可用，分類可能與預期不同；不
    # 用它來檢查胸部的權利。

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**參數與執行說明:**

- Exists 和 IsContainer 對同一 serial 回答不同的問題。
- 如果tiledata不合適或尚未可用，分類可能與預期不同；不要用它作為胸部權利的檢查。

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
