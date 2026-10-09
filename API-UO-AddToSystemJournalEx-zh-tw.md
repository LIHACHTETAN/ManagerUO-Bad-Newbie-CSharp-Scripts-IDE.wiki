# UO.AddToSystemJournalEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在遊戲視窗與日誌輸出本機訊息，近似呈現要求的格式，可用來區分腳本診斷訊息。

## 完整語法

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```

## 參數

- `Text` — 訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。
- `TextColor` — 文字 RGB，格式 0xRRGGBB，不是 UO hue。忽略 Alpha。0xFF8800 為橘色；引擎選擇最接近的 UO 調色盤顏色。
- `BGColor` — 負數表示預設背景，否則為 RGB 0xRRGGBB。背景要求會記錄在 IDE 輸出，但不會在遊戲文字後面畫出獨立彩色矩形。
- `FontSize` — 要求的點數：<= 0 改成 10，再限制於 4..72。遊戲字型索引為整數除法 (大小 + 1) / 3，並非精確桌面點數。
- `FontName` — 記錄於 IDE 格式資訊的字型名稱。去除頭尾空白，空值使用 Consolas。此指令不會在遊戲視窗載入任意 Windows 字型。

## 傳回值

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

## 行為

- Text、TextColor、BGColor、FontSize、FontName 五個參數皆必填。訊息只在本機顯示，IDE 額外保留要求的格式。背景與字型名稱是格式中繼資料，不保證精確視覺呈現。ConColor 不會覆蓋明確的 RGB。
- 文字顯示於遊戲畫面左下角及本機日誌，並複製至 IDE 輸出。在管理器的統一日誌中啟用腳本訊息 (script)，即使遊戲視窗未開啟也可查看。伺服器系統訊息篩選器 (system) 不會選取這些記錄。不傳送發言封包。頭頂文字請使用 UO.CharPrint。
- [UO.Print](API-UO-Print-zh-tw) · [UO.CharPrint](API-UO-CharPrint-zh-tw) · [UO.ClientPrintEx](API-UO-ClientPrintEx-zh-tw) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-zh-tw)

### 內部函式：從呼叫到結果

在遊戲視窗與日誌輸出本機訊息，近似呈現要求的格式，可用來區分腳本診斷訊息。

#### 1. ExecuteClientApiCompatibility

Text、TextColor、BGColor、FontSize、FontName 五個參數皆必填。訊息只在本機顯示，IDE 額外保留要求的格式。背景與字型名稱是格式中繼資料，不保證精確視覺呈現。ConColor 不會覆蓋明確的 RGB。

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. PrintFormattedJournal

文字 RGB，格式 0xRRGGBB，不是 UO hue。忽略 Alpha。0xFF8800 為橘色；引擎選擇最接近的 UO 調色盤顏色。 負數表示預設背景，否則為 RGB 0xRRGGBB。背景要求會記錄在 IDE 輸出，但不會在遊戲文字後面畫出獨立彩色矩形。 要求的點數：<= 0 改成 10，再限制於 4..72。遊戲字型索引為整數除法 (大小 + 1) / 3，並非精確桌面點數。 記錄於 IDE 格式資訊的字型名稱。去除頭尾空白，空值使用 Consolas。此指令不會在遊戲視窗載入任意 Windows 字型。

Text、TextColor、BGColor、FontSize、FontName 五個參數皆必填。訊息只在本機顯示，IDE 額外保留要求的格式。背景與字型名稱是格式中繼資料，不保證精確視覺呈現。ConColor 不會覆蓋明確的 RGB。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `PrintFormattedJournal`.

#### 3. Print

訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。

在遊戲視窗與日誌輸出本機訊息，近似呈現要求的格式，可用來區分腳本診斷訊息。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `Print`.




## 範例

### UO.AddToSystemJournalEx — 1

```vb
# UO.AddToSystemJournalEx — 1
#
# 在遊戲視窗與日誌輸出本機訊息，近似呈現要求的格式，可用來區分腳本診斷訊息。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # 橘色文字、預設背景 -1、大小 12 會對應 UO 字型 4。Consolas 記錄於 IDE 資訊；遊戲調色盤可能與精確 RGB 不同。

    UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas")
END SUB
```

**參數與執行說明:**

- 橘色文字、預設背景 -1、大小 12 會對應 UO 字型 4。Consolas 記錄於 IDE 資訊；遊戲調色盤可能與精確 RGB 不同。

### UO.AddToSystemJournalEx — 2

```vb
# UO.AddToSystemJournalEx — 2
#
# 在遊戲視窗與日誌輸出本機訊息，近似呈現要求的格式，可用來區分腳本診斷訊息。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # BGColor 0x112233 在 IDE 記錄背景要求。FontSize=0 使用 10，空 FontName 變成 Consolas。此參數不會塗色遊戲視窗背景。

    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "")
END SUB
```

**參數與執行說明:**

- BGColor 0x112233 在 IDE 記錄背景要求。FontSize=0 使用 10，空 FontName 變成 Consolas。此參數不會塗色遊戲視窗背景。

### UO.AddToSystemJournalEx — 3

```vb
# UO.AddToSystemJournalEx — 3
#
# 在遊戲視窗與日誌輸出本機訊息，近似呈現要求的格式，可用來區分腳本診斷訊息。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # ReportCount 完整宣告。僅數量改變時輸出，增加為綠色、減少為紅色。傳回新數量供下次比較；這是 ReportCount 的結果，不是 AddToSystemJournalEx
    # 的結果。

    VAR previous = 10
    previous = ReportCount(previous, 12)
END SUB

SUB ReportCount(previous, current)
    IF previous <> current THEN
        VAR textColor = 0xCC3333
        IF current > previous THEN
            textColor = 0x33AA66
        END IF
        UO.AddToSystemJournalEx("Count: " + CStr(current), textColor, -1, 10, "Consolas")
    END IF
    RETURN current
END SUB
```

**參數與執行說明:**

- ReportCount 完整宣告。僅數量改變時輸出，增加為綠色、減少為紅色。傳回新數量供下次比較；這是 ReportCount 的結果，不是 AddToSystemJournalEx 的結果。

---

[ru](API-UO-AddToSystemJournalEx) · [en](API-UO-AddToSystemJournalEx-en) · [uk](API-UO-AddToSystemJournalEx-uk) · [de](API-UO-AddToSystemJournalEx-de) · [fr](API-UO-AddToSystemJournalEx-fr) · [it](API-UO-AddToSystemJournalEx-it) · [es](API-UO-AddToSystemJournalEx-es) · [zh-tw](API-UO-AddToSystemJournalEx-zh-tw) · [ja](API-UO-AddToSystemJournalEx-ja) · [ko](API-UO-AddToSystemJournalEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
