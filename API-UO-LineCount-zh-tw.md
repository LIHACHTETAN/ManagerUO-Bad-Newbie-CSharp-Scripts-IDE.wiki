# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取上次搜尋中符合的行數。

## 完整語法

```text
UO.LineCount() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 是最後檢查區域中匹配記錄的數量。若沒有符合則為 0；其中 newestOnly=TRUE 不超過 1。這不是整個日誌中的行數，也不是一則訊息中子字串出現的次數，也不是找到的文字的位置。

## 行為

- 搜尋考慮限制、時間、serial、hue 和單參數 SetJournalLine。直接Journal/GetJournal不重新計算計數器。清潔會重置它。該計數器屬於目前腳本的橋。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取上次搜尋中符合的行數。

報名表：
```text
UO.LineCount() -> Any
```

搜尋考慮限制、時間、serial、hue 和單參數 SetJournalLine。直接Journal/GetJournal不會重新計算計數器。清潔會重置它。該計數器屬於目前腳本的橋。

測試片段C#：
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄：

測試片段C#：
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `JournalMatchCount`.

Integer 是最後檢查區域中匹配記錄的數量。若沒有符合則為 0；其中 newestOnly=TRUE 不超過 1。這不是整個日誌中的行數，也不是一則訊息中子字串出現的次數，也不是找到的文字的位置。


## 範例

### 所有比賽

```vb
# 所有比賽
#
# 讀取上次搜尋中符合的行數。
#
# Integer 是最後檢查區域中匹配記錄的數量。 0 缺席時
# 巧合；其中 newestOnly=TRUE 不超過 1。這不是整個日誌的行數，不是數量
# 子字串在一則訊息中出現的次數，而不是找到的文字的位置。

SUB Main()
    # 無限制搜尋並註冊。計算的是行數，而不是行內 ore 的數量。
    # result——位置加1；matches - 單獨數量。

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**參數與執行說明:**

- 無限制搜尋並註冊。計算的是行數，而不是行內 ore 的數量。
- result——位置加1；matches - 單獨數量。

### 最後十行之間的匹配

```vb
# 最後十行之間的匹配
#
# 讀取上次搜尋中符合的行數。
#
# Integer 是最後檢查區域中匹配記錄的數量。 0 缺席時
# 巧合；其中 newestOnly=TRUE 不超過 1。這不是整個日誌的行數，不是數量
# 子字串在一則訊息中出現的次數，而不是找到的文字的位置。

SUB Main()
    # 10 — 要檢查的最大行數；情況被考慮。
    # 即使還有更多較舊的比賽，號碼也可以從 0 到 10。

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**參數與執行說明:**

- 10 — 要檢查的最大行數；情況被考慮。
- 即使還有更多較舊的比賽，號碼也可以從 0 到 10。

### 提前完成搜尋

```vb
# 提前完成搜尋
#
# 讀取上次搜尋中符合的行數。
#
# Integer 是最後檢查區域中匹配記錄的數量。 0 缺席時
# 巧合；其中 newestOnly=TRUE 不超過 1。這不是整個日誌的行數，不是數量
# 子字串在一則訊息中出現的次數，而不是找到的文字的位置。

SUB Main()
    # serial/color=-1，時間=0/0 - 過濾器已停用。 TRUE 在第一個合適的處停止搜索
    # 線。
    # checkedMatches 等於 0 或 1，並不表示整個日誌中相符的總數。

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**參數與執行說明:**

- serial/color=-1，時間=0/0 - 過濾器已停用。 TRUE 在第一個符合行處停止搜尋。
- checkedMatches 等於 0 或 1，並不表示整個日誌中相符的總數。

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
