# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取具名指令碼設定，例如等待時間或工作模式。此 API 儲存區與 BASIC 變數分開。

## 完整語法

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## 參數

- `name` — 簡短形式使用的名稱。區分大小寫："Loot" 和 "loot" 是不同的鍵，並非檔案路徑。
- `GlobalRegion` — GlobalRegion 是自訂區域標籤，VarName 是其中的鍵。兩者都轉成字串，且此形式不區分大小寫。可以使用 0 或 1，但不會因此啟用跨設定檔共用或伺服器儲存。名稱中請勿包含 U+001F 分隔字元。
- `VarName` — GlobalRegion 是自訂區域標籤，VarName 是其中的鍵。兩者都轉成字串，且此形式不區分大小寫。可以使用 0 或 1，但不會因此啟用跨設定檔共用或伺服器儲存。名稱中請勿包含 U+001F 分隔字元。

## 傳回值

一定是 String：GetGlobal(name) 傳回儲存文字，鍵不存在時傳回 "N/A"。GetGlobal(GlobalRegion, VarName) 雖登錄為 Any，實際傳回文字，不存在時為 ""。不是 Boolean，也不會自動還原為數值。

## 行為

- 簡短形式和區域形式是目前執行環境狀態中的兩個獨立儲存區。SetGlobal("x", value) 不會寫入 GetGlobal(0, "x")。狀態快照包含兩者，但呼叫本身不會寫入檔案；磁碟儲存由設定檔保存機制負責。其他設定檔不會自動取得這些值。全域 VAR/Dim 和 GList 也是分開的機制。
- 只用 GetGlobal 無法區分簡短形式中儲存的 "N/A"、區域形式中儲存的 "" 與不存在的鍵。請避免將缺值標記當作資料，或另設存在狀態鍵。數值轉換前先檢查文字。
- 要儲存的值。簡短形式接受 String、Integer 或 Decimal，但以文字儲存。數值多載使用目前的 .NET 文化設定；請傳入 CStr(number) 以產生可攜的數值文字。區域形式的 VarValue 也會轉成文字。
- [UO.GetGlobal](API-UO-GetGlobal-zh-tw) · [UO.SetGlobal](API-UO-SetGlobal-zh-tw) · [UO.GListGet](API-UO-GListGet-zh-tw)

### 內部函式：從呼叫到結果

讀取具名指令碼設定，例如等待時間或工作模式。此 API 儲存區與 BASIC 變數分開。

#### 1. GetGlobal

name

Globals 操作時會鎖定字典。SetGlobal 將數值轉成文字並寫入完全相符的鍵；GetGlobal 尋找相同鍵，不存在時傳回 "N/A"。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; 函式 `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility 透過 Text 轉換參數，再以 U+001F 連接區域與名稱。GlobalVariables 比對時不區分大小寫。寫入會取代值，讀取不存在的鍵則傳回空字串。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture 將兩個字典複製到快照。Restore 對簡短名稱呼叫 Globals.Replace，並替換區域的 GlobalVariables。簡短名稱的大小寫差異會保留；這段程式本身不會寫入檔案。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; 函式 `Capture`.

只用 GetGlobal 無法區分簡短形式中儲存的 "N/A"、區域形式中儲存的 "" 與不存在的鍵。請避免將缺值標記當作資料，或另設存在狀態鍵。數值轉換前先檢查文字。


## 範例

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# 讀取具名指令碼設定，例如等待時間或工作模式。此 API 儲存區與 BASIC 變數分開。
#
# 一定是 String：GetGlobal(name) 傳回儲存文字，鍵不存在時傳回 "N/A"。GetGlobal(GlobalRegion, VarName) 雖登錄為
# Any，實際傳回文字，不存在時為 ""。不是 Boolean，也不會自動還原為數值。

SUB Main()
    # 等待時間：manual.delay 是名稱，350/600 的單位是毫秒。先用 IsNumeric 檢查，再用 Val 轉換。WAIT 只暫停本指令碼，不會改變網路速度。

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**參數與執行說明:**

- 等待時間：manual.delay 是名稱，350/600 的單位是毫秒。先用 IsNumeric 檢查，再用 Val 轉換。WAIT 只暫停本指令碼，不會改變網路速度。

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# 讀取具名指令碼設定，例如等待時間或工作模式。此 API 儲存區與 BASIC 變數分開。
#
# 一定是 String：GetGlobal(name) 傳回儲存文字，鍵不存在時傳回 "N/A"。GetGlobal(GlobalRegion, VarName) 雖登錄為
# Any，實際傳回文字，不存在時為 ""。不是 Boolean，也不會自動還原為數值。

SUB Main()
    # 模式：manual 和 gather 是不同區域，mode 是鍵。MANUAL/MODE 可以讀到 manual/mode。只有 hide 模式會請求 Hiding
    # 技能；SetGlobal 本身沒有遊戲動作。

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**參數與執行說明:**

- 模式：manual 和 gather 是不同區域，mode 是鍵。MANUAL/MODE 可以讀到 manual/mode。只有 hide 模式會請求 Hiding 技能；SetGlobal 本身沒有遊戲動作。

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# 讀取具名指令碼設定，例如等待時間或工作模式。此 API 儲存區與 BASIC 變數分開。
#
# 一定是 String：GetGlobal(name) 傳回儲存文字，鍵不存在時傳回 "N/A"。GetGlobal(GlobalRegion, VarName) 雖登錄為
# Any，實際傳回文字，不存在時為 ""。不是 Boolean，也不會自動還原為數值。

SUB Main()
    # 完整提供 ReadDelay(name, fallback)：值不存在、非數字或超出 50–5000 時，使用 350 毫秒備用值。迴圈只等待三次，不會無限重試。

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

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
