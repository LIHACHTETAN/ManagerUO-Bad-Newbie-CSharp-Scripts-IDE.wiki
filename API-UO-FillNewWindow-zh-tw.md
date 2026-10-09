# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除文字窗口，添加一行並顯示它。

## 完整語法

```text
UO.FillNewWindow(S:Any) -> Unit
```

## 參數

- `S` — 字串文字；該值轉換為 String。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 在TextPrint之前，執行TextClear；先前累積的行將會被刪除。
- TextPrint 新增一行並顯示 YokoTextWindowGump 本身；TextOpen 確保開啟狀態。當緩衝區溢位時，最舊的行將被刪除。這是一個單獨的文字窗口，不是伺服器 gump 也不是 UO.GetInfo。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

清除文字窗口，添加一行並顯示它。此階段呼叫`TextClear`、`TextPrint`、`TextOpen`。在TextPrint之前，執行TextClear；先前累積的行將會被刪除。 TextPrint 新增一行並顯示 YokoTextWindowGump 本身；TextOpen 確保開啟狀態。當緩衝區溢位時，最舊的行將被刪除。這是一個單獨的文字窗口，不是伺服器 gump 也不是 UO.GetInfo。

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. TextClear

`TextClear` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextClear`.

#### 3. TextPrint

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

#### 4. TextOpen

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

外部指令的結果：Unit - 無回傳值。


## 範例

### 顯示線路

```vb
# 顯示線路
#
# 清除文字窗口，添加一行並顯示它。
#
# Unit - 沒有回傳值。

SUB Main()
    # 文字被傳送到客戶端文字視窗。

    # 文字被傳送到客戶端文字視窗。
    UO.FillNewWindow('Status ready')
END SUB
```

**參數與執行說明:**

- 文字被傳送到客戶端文字視窗。

### 來自變數的文本

```vb
# 來自變數的文本
#
# 清除文字窗口，添加一行並顯示它。
#
# Unit - 沒有回傳值。

SUB Main()
    # 此線路由本地電流 HP 形成。

    # 此線路由本地電流 HP 形成。
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**參數與執行說明:**

- 此線路由本地電流 HP 形成。

### 連續兩行

```vb
# 連續兩行
#
# 清除文字窗口，添加一行並顯示它。
#
# Unit - 沒有回傳值。

SUB Main()
    # 第二條指令替換內容：second 保留。

    # 第二條指令替換內容：second 保留。
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**參數與執行說明:**

- 第二條指令替換內容：second 保留。

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
