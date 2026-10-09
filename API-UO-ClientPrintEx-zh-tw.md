# UO.ClientPrintEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在已載入物件上方顯示只有自己看得到的文字，例如目標標記或角色警告。這不是角色發言，也不是視窗左下方的訊息。

## 完整語法

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```

## 參數

- `SenderID` — 物件 serial，不是 graphic/type 或座標。三個參數的 UO.CharPrint 也能解析 self、lasttarget 和已儲存物件名稱。UO.ClientPrintEx 的 SenderID 必須是數字，例如 UO.Hex2Int(UO.GetSerial("self"))；不會把文字別名解析成物件。
- `Color` — UO hue，不是 RGB。取低 16 位元，例如 0x0044。-1 會變成 0xFFFF，不是「任意顏色」篩選。此處不使用 ConColor。
- `Font` — UO 字型索引，不是點數或 Windows 字型名稱。限制在 0..255；可用字型取決於遊戲檔案。範例使用索引 3。
- `Text` — 訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。

## 傳回值

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

## 行為

- 物件必須存在於已載入世界且未被刪除；空字串或不存在的目標不會繪製。指令不會向伺服器載入物件。伺服器和其他玩家收不到這段文字。沒有圖形視窗就看不到世界標記；診斷請使用管理員系統日誌。
- UO.CharPrint(color, msg) 選自己的角色；UO.CharPrint(id, color, msg) 選指定物件。兩者都用字型 3。UO.ClientPrintEx 需要 SenderID、Color、Font、Text 四個參數。
- UO 字型索引，不是點數或 Windows 字型名稱。限制在 0..255；可用字型取決於遊戲檔案。範例使用索引 3。
- GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。
- [UO.Print](API-UO-Print-zh-tw) · [UO.CharPrint](API-UO-CharPrint-zh-tw) · [UO.ClientPrintEx](API-UO-ClientPrintEx-zh-tw) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-zh-tw)

### 內部函式：從呼叫到結果

在已載入物件上方顯示只有自己看得到的文字，例如目標標記或角色警告。這不是角色發言，也不是視窗左下方的訊息。

#### 1. ExecuteClientApiCompatibility

物件 serial，不是 graphic/type 或座標。三個參數的 UO.CharPrint 也能解析 self、lasttarget 和已儲存物件名稱。UO.ClientPrintEx 的 SenderID 必須是數字，例如 UO.Hex2Int(UO.GetSerial("self"))；不會把文字別名解析成物件。

UO.CharPrint(color, msg) 選自己的角色；UO.CharPrint(id, color, msg) 選指定物件。兩者都用字型 3。UO.ClientPrintEx 需要 SenderID、Color、Font、Text 四個參數。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. CharPrintEx

UO hue，不是 RGB。取低 16 位元，例如 0x0044。-1 會變成 0xFFFF，不是「任意顏色」篩選。此處不使用 ConColor。 UO 字型索引，不是點數或 Windows 字型名稱。限制在 0..255；可用字型取決於遊戲檔案。範例使用索引 3。

物件必須存在於已載入世界且未被刪除；空字串或不存在的目標不會繪製。指令不會向伺服器載入物件。伺服器和其他玩家收不到這段文字。沒有圖形視窗就看不到世界標記；診斷請使用管理員系統日誌。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `CharPrintEx`.

#### 3. Print

訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。

在已載入物件上方顯示只有自己看得到的文字，例如目標標記或角色警告。這不是角色發言，也不是視窗左下方的訊息。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `Print`.




## 範例

### UO.ClientPrintEx — 1

```vb
# UO.ClientPrintEx — 1
#
# 在已載入物件上方顯示只有自己看得到的文字，例如目標標記或角色警告。這不是角色發言，也不是視窗左下方的訊息。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # 簡短 CharPrint 在自己頭上顯示 Ready。ClientPrintEx 透過 UO.Hex2Int(UO.GetSerial("self")) 取得 serial 並指定字型
    # 3。不會啟用任何遊戲模式。
    # GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。

    UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready")
END SUB
```

**參數與執行說明:**

- 簡短 CharPrint 在自己頭上顯示 Ready。ClientPrintEx 透過 UO.Hex2Int(UO.GetSerial("self")) 取得 serial 並指定字型 3。不會啟用任何遊戲模式。
- GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。

### UO.ClientPrintEx — 2

```vb
# UO.ClientPrintEx — 2
#
# 在已載入物件上方顯示只有自己看得到的文字，例如目標標記或角色警告。這不是角色發言，也不是視窗左下方的訊息。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # target 是上次目標的 serial。零表示此例沒有可標記目標。Selected target 只是本機標籤，不會攻擊，也不會回覆伺服器目標游標。
    # GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。

    VAR target = UO.Hex2Int(UO.GetSerial("lasttarget"))
    IF target <> 0 THEN
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target")
    END IF
END SUB
```

**參數與執行說明:**

- target 是上次目標的 serial。零表示此例沒有可標記目標。Selected target 只是本機標籤，不會攻擊，也不會回覆伺服器目標游標。
- GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。

### UO.ClientPrintEx — 3

```vb
# UO.ClientPrintEx — 3
#
# 在已載入物件上方顯示只有自己看得到的文字，例如目標標記或角色警告。這不是角色發言，也不是視窗左下方的訊息。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # ShowWeightWarning 在下方完整定義。比較重量與已知正數上限，僅超重時在自己頭上提示，不會丟棄物品。CStr 把重量轉為文字。
    # GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。

    ShowWeightWarning(UO.Weight(), UO.MaxWeight())
END SUB

SUB ShowWeightWarning(weight, maximum)
    IF maximum > 0 AND weight >= maximum THEN
        UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + CStr(weight))
    END IF
END SUB
```

**參數與執行說明:**

- ShowWeightWarning 在下方完整定義。比較重量與已知正數上限，僅超重時在自己頭上提示，不會丟棄物品。CStr 把重量轉為文字。
- GetSerial 傳回十六進位字串。Hex2Int 先轉成 Integer 再與數字 0 比較；不要直接把字串 "0x00000000" 與整數 0 比較。

---

[ru](API-UO-ClientPrintEx) · [en](API-UO-ClientPrintEx-en) · [uk](API-UO-ClientPrintEx-uk) · [de](API-UO-ClientPrintEx-de) · [fr](API-UO-ClientPrintEx-fr) · [it](API-UO-ClientPrintEx-it) · [es](API-UO-ClientPrintEx-es) · [zh-tw](API-UO-ClientPrintEx-zh-tw) · [ja](API-UO-ClientPrintEx-ja) · [ko](API-UO-ClientPrintEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
