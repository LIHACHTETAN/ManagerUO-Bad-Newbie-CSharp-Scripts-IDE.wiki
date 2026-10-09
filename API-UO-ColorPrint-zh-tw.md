# UO.ColorPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

顯示腳本進度或停止條件的本機訊息。只有您看得到，其他玩家看不到。

## 完整語法

```text
UO.ColorPrint(color:Any, msg:Any) -> Unit
```

## 參數

- `msg` — 訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。
- `color` — UO hue，不是 RGB。接受數字或十六進位字串，使用低 16 位元。不是 graphic/type。範例選用 0x0044。 未指定顏色時使用 hue 0x03B2。UO.Print(text, color) 的文字在前；UO.ColorPrint(color, text) 的顏色在前。

## 傳回值

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

## 行為

- 文字顯示於遊戲畫面左下角及本機日誌，並複製至 IDE 輸出。在管理器的統一日誌中啟用腳本訊息 (script)，即使遊戲視窗未開啟也可查看。伺服器系統訊息篩選器 (system) 不會選取這些記錄。不傳送發言封包。頭頂文字請使用 UO.CharPrint。
- 輸出本身也會新增日誌。先儲存搜尋結果或最後一行，再輸出診斷資訊。快速迴圈應只報告變更，不要每次重複輸出。
- 未指定顏色時使用 hue 0x03B2。UO.Print(text, color) 的文字在前；UO.ColorPrint(color, text) 的顏色在前。
- [UO.Print](API-UO-Print-zh-tw) · [UO.CharPrint](API-UO-CharPrint-zh-tw) · [UO.Say](API-UO-Say-zh-tw) · [UO.ConColor](API-UO-ConColor-zh-tw)

### 內部函式：從呼叫到結果

文字顯示於遊戲畫面左下角及本機日誌，並複製至 IDE 輸出。在管理器的統一日誌中啟用腳本訊息 (script)，即使遊戲視窗未開啟也可查看。伺服器系統訊息篩選器 (system) 不會選取這些記錄。不傳送發言封包。頭頂文字請使用 UO.CharPrint。

#### 1. ColorPrint

訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。

未指定顏色時使用 hue 0x03B2。UO.Print(text, color) 的文字在前；UO.ColorPrint(color, text) 的顏色在前。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ColorPrint`.

#### 2. PrintClientMessage

顯示腳本進度或停止條件的本機訊息。只有您看得到，其他玩家看不到。

文字顯示於遊戲畫面左下角及本機日誌，並複製至 IDE 輸出。在管理器的統一日誌中啟用腳本訊息 (script)，即使遊戲視窗未開啟也可查看。伺服器系統訊息篩選器 (system) 不會選取這些記錄。不傳送發言封包。頭頂文字請使用 UO.CharPrint。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `PrintClientMessage`.

#### 3. Print

輸出本身也會新增日誌。先儲存搜尋結果或最後一行，再輸出診斷資訊。快速迴圈應只報告變更，不要每次重複輸出。

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `Print`.




## 範例

### 進度摘要

```vb
# 進度摘要
#
# 顯示腳本進度或停止條件的本機訊息。只有您看得到，其他玩家看不到。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # processed=12 是已處理物品數量的示範值。CStr 將它轉成文字。範例只報告數量，不會搬動物品。

    VAR processed = 12
    UO.ColorPrint(0x0044, "Processed item entries: " + CStr(processed))
END SUB
```

**參數與執行說明:**

- processed=12 是已處理物品數量的示範值。CStr 將它轉成文字。範例只報告數量，不會搬動物品。

### 超重警告

```vb
# 超重警告
#
# 顯示腳本進度或停止條件的本機訊息。只有您看得到，其他玩家看不到。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # 讀取角色重量與上限。上限為零或未知時不判定為超重。weight >= maximum 時輸出一行並結束 Main，不會丟棄物品。

    VAR weight = UO.Weight()
    VAR maximum = UO.MaxWeight()
    IF maximum > 0 AND weight >= maximum THEN
        UO.ColorPrint(0x0044, "Too heavy: " + CStr(weight) + "/" + CStr(maximum))
        RETURN
    END IF
END SUB
```

**參數與執行說明:**

- 讀取角色重量與上限。上限為零或未知時不判定為超重。weight >= maximum 時輸出一行並結束 Main，不會丟棄物品。

### 只報告重量變更

```vb
# 只報告重量變更
#
# 顯示腳本進度或停止條件的本機訊息。只有您看得到，其他玩家看不到。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # Main 儲存重量，等待 1000 毫秒，再呼叫完整定義的 ReportWeight。只有重量改變才輸出，然後傳回新重量供下次檢查。沒有無限迴圈。

    VAR previous = UO.Weight()
    UO.Wait(1000)
    previous = ReportWeight(previous, UO.Weight())
END SUB

SUB ReportWeight(previous, current)
    IF previous <> current THEN
        UO.ColorPrint(0x0044, "Weight changed: " + CStr(current))
    END IF
    RETURN current
END SUB
```

**參數與執行說明:**

- Main 儲存重量，等待 1000 毫秒，再呼叫完整定義的 ReportWeight。只有重量改變才輸出，然後傳回新重量供下次檢查。沒有無限迴圈。

---

[ru](API-UO-ColorPrint) · [en](API-UO-ColorPrint-en) · [uk](API-UO-ColorPrint-uk) · [de](API-UO-ColorPrint-de) · [fr](API-UO-ColorPrint-fr) · [it](API-UO-ColorPrint-it) · [es](API-UO-ColorPrint-es) · [zh-tw](API-UO-ColorPrint-zh-tw) · [ja](API-UO-ColorPrint-ja) · [ko](API-UO-ColorPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
