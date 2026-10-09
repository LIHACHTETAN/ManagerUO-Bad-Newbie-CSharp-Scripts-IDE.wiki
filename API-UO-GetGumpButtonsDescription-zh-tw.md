# UO.GetGumpButtonsDescription

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回常規伺服器 Gump 按鈕的描述。

## 完整語法

```text
UO.GetGumpButtonsDescription(GumpIndex:Any) -> Array
```

## 參數

- `GumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。

## 傳回值

Array<String> - 常規按鈕的描述。 [] - 無效索引或沒有符合元素。行索引以0開頭；不是ID控制。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 每行包含 ButtonID、action、toPage 和圖形。單選按鈕不是常規的答案按鈕。
- 當 SilentMode=0 時，非空結果也會加入文字視窗並開啟它。 SetSilentMode(1) 只傳回一個陣列。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

傳回常規伺服器 Gump 按鈕的描述。此階段稱為`GetGumpButtonsDescription`。與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。每行包含 ButtonID、action、toPage 和圖形。單選按鈕不是常規的答案按鈕。當 SilentMode=0 時，非空結果也會加入文字視窗並開啟它。 SetSilentMode(1) 只傳回一個陣列。

```csharp
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

`GumpLinesResult` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`TextPrint`、`TextOpen`。 `SilentMode`的狀態被讀取或改變。

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GumpLinesResult`.

#### 3. GetGumpButtonsDescription

`GetGumpButtonsDescription` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpButtonsDescription`.

#### 4. TextPrint

`TextPrint` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextPrint`.

#### 5. TextOpen

`TextOpen` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextOpen`.

外部指令的結果：Array<String> - 普通按鈕的描述。 [] - 無效索引或沒有符合元素。行索引以0開頭；不是ID控制。


## 範例

### 讀取第一行

```vb
# 讀取第一行
#
# 傳回常規伺服器 Gump 按鈕的描述。
#
# Array<String> - 常規按鈕的描述。 [] - 無效索引或沒有符合元素。行索引以0開頭；不是ID控制。

SUB Main()
    # 0 — 視窗索引。 GetArrayLength 在呼叫 lines[0] 之前檢查字串是否存在。

    # 0 — 視窗索引。 GetArrayLength 在呼叫 lines[0] 之前檢查字串是否存在。
    VAR lines = UO.GetGumpButtonsDescription(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**參數與執行說明:**

- 0 — 視窗索引。 GetArrayLength 在呼叫 lines[0] 之前檢查字串是否存在。

### 遍歷所有行，不自動開窗

```vb
# 遍歷所有行，不自動開窗
#
# 傳回常規伺服器 Gump 按鈕的描述。
#
# Array<String> - 常規按鈕的描述。 [] - 無效索引或沒有符合元素。行索引以0開頭；不是ID控制。

SUB Main()
    # SetSilentMode(1) 停用附加文字視窗。範例中的明確 Print 仍然輸出字串。
    # i — 陣列索引；從對應的描述中取出所需按鈕/開關的 ID。

    # SetSilentMode(1) 停用附加文字視窗。範例中的明確 Print 仍然輸出字串。
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpButtonsDescription(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- SetSilentMode(1) 停用附加文字視窗。範例中的明確 Print 仍然輸出字串。
- i — 陣列索引；從對應的描述中取出所需按鈕/開關的 ID。

### 在一個快照中讀取相同的數據

```vb
# 在一個快照中讀取相同的數據
#
# 傳回常規伺服器 Gump 按鈕的描述。
#
# Array<String> - 常規按鈕的描述。 [] - 無效索引或沒有符合元素。行索引以0開頭；不是ID控制。

SUB Main()
    # GetGumpInfo 傳回符合的 ID 和三個陣列。 [4]欄位包含完整的描述； [2] - 文本，[3] - 按鈕。

    # GetGumpInfo 傳回符合的 ID 和三個陣列。 [4]欄位包含完整的描述； [2] - 文本，[3] - 按鈕。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**參數與執行說明:**

- GetGumpInfo 傳回符合的 ID 和三個陣列。 [4]欄位包含完整的描述； [2] - 文本，[3] - 按鈕。

---

[ru](API-UO-GetGumpButtonsDescription) · [en](API-UO-GetGumpButtonsDescription-en) · [uk](API-UO-GetGumpButtonsDescription-uk) · [de](API-UO-GetGumpButtonsDescription-de) · [fr](API-UO-GetGumpButtonsDescription-fr) · [it](API-UO-GetGumpButtonsDescription-it) · [es](API-UO-GetGumpButtonsDescription-es) · [zh-tw](API-UO-GetGumpButtonsDescription-zh-tw) · [ja](API-UO-GetGumpButtonsDescription-ja) · [ko](API-UO-GetGumpButtonsDescription-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
