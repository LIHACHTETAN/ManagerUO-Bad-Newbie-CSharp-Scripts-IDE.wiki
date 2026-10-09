# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除客戶端文字視窗的行。

## 完整語法

```text
UO.ClearInfoWindow() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- TextClear 清除緩衝區；如果視窗打開，請用空內容更新它。窗戶不一定會關閉。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

清除客戶端文字視窗的行。此階段稱為`TextClear`。 TextClear 清除緩衝區；如果視窗打開，請用空內容更新它。窗戶不一定會關閉。

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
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

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 清除客戶端文字視窗的行。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除客戶端文字視窗的行。

    # 清除客戶端文字視窗的行。
    UO.ClearInfoWindow()
END SUB
```

**參數與執行說明:**

- 清除客戶端文字視窗的行。

### 設定後清除

```vb
# 設定後清除
#
# 清除客戶端文字視窗的行。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除先前新增的文字視窗行。

    # 清除先前新增的文字視窗行。
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**參數與執行說明:**

- 清除先前新增的文字視窗行。

### 重新清洗

```vb
# 重新清洗
#
# 清除客戶端文字視窗的行。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
