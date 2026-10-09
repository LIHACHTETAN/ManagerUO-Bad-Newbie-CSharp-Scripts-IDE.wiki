# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最新本機日誌條目的文字。

## 完整語法

```text
UO.LastMessage() -> String
```

## 參數

沒有參數。

## 傳回值

String — 新條目的文本；如果沒有日誌或條目本身包含空文本，則為空字串。

## 行為

- 此 getter 讀取新條目，但保留先前的選擇 GetFoundedText/Line*。若要選擇最後一個條目，請使用 LastJournalMessage 或 Journal(0)。
- 主目錄：https://forum.yoko.com.ua/viewtopic.php?p=27633。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. LastMessage

讀取最新本機日誌條目的文字。

報名表：
```text
UO.LastMessage() -> String
```

此 getter 讀取新條目，但保留先前的選擇 GetFoundedText/Line*。若要選擇最後一個條目，請使用 LastJournalMessage 或 Journal(0)。

測試片段C#：
```csharp
public string LastMessage() => bridge.LastMessage();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `LastMessage`.

#### 2. LastMessage

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄：https://forum.yoko.com.ua/viewtopic.php?p=27633。

測試片段C#：
```csharp
public string LastMessage() => GetJournalText(0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `LastMessage`.

String — 新條目的文本；如果沒有日誌或條目本身包含空文本，則為空字串。


## 範例

### 讀取並保存文本

```vb
# 讀取並保存文本
#
# 讀取最新本機日誌條目的文字。
#
# String — 新條目的文字；如果沒有日誌或條目本身包含空字串，則為空字串
# 文本。

SUB Main()
    # 沒有爭論；text 複製當前最後一行。
    # 閱讀後的列印本身可能成為最後一條訊息。

    VAR text = UO.LastMessage()
    UO.Print(text)
END SUB
```

**參數與執行說明:**

- 沒有爭論；text 複製當前最後一行。
- 閱讀後的列印本身可能成為最後一條訊息。

### 檢查子字串

```vb
# 檢查子字串
#
# 讀取最新本機日誌條目的文字。
#
# String — 新條目的文字；如果沒有日誌或條目本身包含空字串，則為空字串
# 文本。

SUB Main()
    # InStr 傳回 1 或 0 的位置。僅檢查最後一行。
    # 要搜尋整本雜誌，請使用 InJournal。

    VAR text = UO.LastMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**參數與執行說明:**

- InStr 傳回 1 或 0 的位置。僅檢查最後一行。
- 要搜尋整本雜誌，請使用 InJournal。

### 與搜尋結果比較

```vb
# 與搜尋結果比較
#
# 讀取最新本機日誌條目的文字。
#
# String — 新條目的文字；如果沒有日誌或條目本身包含空字串，則為空字串
# 文本。

SUB Main()
    # matched 一直儲存到 latest 被讀取為止，因此它不會隨著新的選擇而改變。
    # 最後一則訊息可能與找到的訊息不同； found > 0 表示搜尋成功。

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**參數與執行說明:**

- matched 一直儲存到 latest 被讀取為止，因此它不會隨著新的選擇而改變。
- 最後一則訊息可能與找到的訊息不同； found > 0 表示搜尋成功。

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
