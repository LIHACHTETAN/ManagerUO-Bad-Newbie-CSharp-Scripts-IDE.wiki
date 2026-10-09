# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

寫入供 UO.GetGlobal 讀取的具名設定。再次寫入相同鍵會取代原值。

## 完整語法

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## 參數

- `name` — 簡短形式使用的名稱。區分大小寫："Loot" 和 "loot" 是不同的鍵，並非檔案路徑。
- `GlobalRegion` — GlobalRegion 是自訂區域標籤，VarName 是其中的鍵。兩者都轉成字串，且此形式不區分大小寫。可以使用 0 或 1，但不會因此啟用跨設定檔共用或伺服器儲存。名稱中請勿包含 U+001F 分隔字元。
- `VarName` — GlobalRegion 是自訂區域標籤，VarName 是其中的鍵。兩者都轉成字串，且此形式不區分大小寫。可以使用 0 或 1，但不會因此啟用跨設定檔共用或伺服器儲存。名稱中請勿包含 U+001F 分隔字元。
- `value` — 要儲存的值。簡短形式接受 String、Integer 或 Decimal，但以文字儲存。數值多載使用目前的 .NET 文化設定；請傳入 CStr(number) 以產生可攜的數值文字。區域形式的 VarValue 也會轉成文字。
- `VarValue` — 要儲存的值。簡短形式接受 String、Integer 或 Decimal，但以文字儲存。數值多載使用目前的 .NET 文化設定；請傳入 CStr(number) 以產生可攜的數值文字。區域形式的 VarValue 也會轉成文字。

## 傳回值

Unit：沒有傳回值。請獨立呼叫，不要將結果賦值或與 TRUE 比較。

## 行為

- 簡短形式和區域形式是目前執行環境狀態中的兩個獨立儲存區。SetGlobal("x", value) 不會寫入 GetGlobal(0, "x")。狀態快照包含兩者，但呼叫本身不會寫入檔案；磁碟儲存由設定檔保存機制負責。其他設定檔不會自動取得這些值。全域 VAR/Dim 和 GList 也是分開的機制。
- 只用 GetGlobal 無法區分簡短形式中儲存的 "N/A"、區域形式中儲存的 "" 與不存在的鍵。請避免將缺值標記當作資料，或另設存在狀態鍵。數值轉換前先檢查文字。
- 要儲存的值。簡短形式接受 String、Integer 或 Decimal，但以文字儲存。數值多載使用目前的 .NET 文化設定；請傳入 CStr(number) 以產生可攜的數值文字。區域形式的 VarValue 也會轉成文字。
- [UO.GetGlobal](API-UO-GetGlobal-zh-tw) · [UO.SetGlobal](API-UO-SetGlobal-zh-tw) · [UO.GListGet](API-UO-GListGet-zh-tw)
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函式：從呼叫到結果

寫入供 UO.GetGlobal 讀取的具名設定。再次寫入相同鍵會取代原值。

#### 1. SetGlobal

name, value

Globals 操作時會鎖定字典。SetGlobal 將數值轉成文字並寫入完全相符的鍵；GetGlobal 尋找相同鍵，不存在時傳回 "N/A"。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; 函式 `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility 透過 Text 轉換參數，再以 U+001F 連接區域與名稱。GlobalVariables 比對時不區分大小寫。寫入會取代值，讀取不存在的鍵則傳回空字串。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture 將兩個字典複製到快照。Restore 對簡短名稱呼叫 Globals.Replace，並替換區域的 GlobalVariables。簡短名稱的大小寫差異會保留；這段程式本身不會寫入檔案。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; 函式 `Capture`.

只用 GetGlobal 無法區分簡短形式中儲存的 "N/A"、區域形式中儲存的 "" 與不存在的鍵。請避免將缺值標記當作資料，或另設存在狀態鍵。數值轉換前先檢查文字。


## 範例

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# 寫入供 UO.GetGlobal 讀取的具名設定。再次寫入相同鍵會取代原值。
#
# Unit：沒有傳回值。請獨立呼叫，不要將結果賦值或與 TRUE 比較。

SUB Main()
    # 等待時間：manual.delay 是名稱，350/600 的單位是毫秒。先用 IsNumeric 檢查，再用 Val 轉換。WAIT 只暫停本指令碼，不會改變網路速度。

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**參數與執行說明:**

- 等待時間：manual.delay 是名稱，350/600 的單位是毫秒。先用 IsNumeric 檢查，再用 Val 轉換。WAIT 只暫停本指令碼，不會改變網路速度。

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# 寫入供 UO.GetGlobal 讀取的具名設定。再次寫入相同鍵會取代原值。
#
# Unit：沒有傳回值。請獨立呼叫，不要將結果賦值或與 TRUE 比較。

SUB Main()
    # 模式：manual 和 gather 是不同區域，mode 是鍵。MANUAL/MODE 可以讀到 manual/mode。只有 hide 模式會請求 Hiding
    # 技能；SetGlobal 本身沒有遊戲動作。

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**參數與執行說明:**

- 模式：manual 和 gather 是不同區域，mode 是鍵。MANUAL/MODE 可以讀到 manual/mode。只有 hide 模式會請求 Hiding 技能；SetGlobal 本身沒有遊戲動作。

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# 寫入供 UO.GetGlobal 讀取的具名設定。再次寫入相同鍵會取代原值。
#
# Unit：沒有傳回值。請獨立呼叫，不要將結果賦值或與 TRUE 比較。

SUB Main()
    # 完整提供 ReadDelay(name, fallback)：值不存在、非數字或超出 50–5000 時，使用 350 毫秒備用值。迴圈只等待三次，不會無限重試。

    UO.SetGlobal("manual.delay", "invalid")
    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**參數與執行說明:**

- 完整提供 ReadDelay(name, fallback)：值不存在、非數字或超出 50–5000 時，使用 350 毫秒備用值。迴圈只等待三次，不會無限重試。

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
