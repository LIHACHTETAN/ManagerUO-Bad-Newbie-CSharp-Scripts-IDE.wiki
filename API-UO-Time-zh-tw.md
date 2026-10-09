# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

以 HHMMSS 讀取電腦本地時刻，用於判斷時段，不用於測量耗時。

## 完整語法

```text
UO.Time() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer HHMMSS，0..235959，分秒欄位有效。07:29:35 -> 72935；午夜 -> 0。零是有效時刻，不是錯誤或 FALSE 旗標。

## 行為

- 沒有參數，也沒有帶引數的形式。空括號只讀取時間，不會等待、建立計時器或傳送遊戲封包。
- RealTimeSource.Now 讀取 DateTime.Now，即電腦本地日期／時間，不是 UTC、分流時間或遊戲時鐘。時區、夏令時間及手動調整都會影響結果。每次呼叫各自擷取一個時刻。
- 不保留前置零，也不含毫秒。13:00:00 減 12:59:59 的數值結果為 4041，但實際只過一秒。午夜時數值回到零。
- 不要將日曆編碼相減來測量延遲。應使用同一次執行的兩個 Timer() 讀數。日曆時鐘可能往回調整。

### 內部函式：從呼叫到結果

實際的 C# 內部步驟。範例中的輔助函式完整定義於腳本內，並非額外的 runtime 命令。

#### 1. Time

Time 讀取一次 timeSource.Now，計算 Hour * 10000 + Minute * 100 + Second。

Integer HHMMSS，0..235959，分秒欄位有效。07:29:35 -> 72935；午夜 -> 0。零是有效時刻，不是錯誤或 FALSE 旗標。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `Time`.

RealTimeSource.Now 讀取 DateTime.Now，即電腦本地日期／時間，不是 UTC、分流時間或遊戲時鐘。時區、夏令時間及手動調整都會影響結果。每次呼叫各自擷取一個時刻。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 不保留前置零，也不含毫秒。13:00:00 減 12:59:59 的數值結果為 4041，但實際只過一秒。午夜時數值回到零。


## 範例

### 分別顯示時、分、秒

```vb
# 分別顯示時、分、秒
#
# 以 HHMMSS 讀取電腦本地時刻，用於判斷時段，不用於測量耗時。
#
# Integer HHMMSS，0..235959，分秒欄位有效。07:29:35 -> 72935；午夜 -> 0。零是有效時刻，不是錯誤或 FALSE 旗標。

SUB Main()
    # stamp 只讀取一次。Int(stamp/10000) 為時，Int(stamp/100) MOD 100 為分，MOD 100 為秒。此簡單顯示不補前置零。

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**參數與執行說明:**

- stamp 只讀取一次。Int(stamp/10000) 為時，Int(stamp/100) MOD 100 為分，MOD 100 為秒。此簡單顯示不補前置零。

### 只允許晚間時段的批次

```vb
# 只允許晚間時段的批次
#
# 以 HHMMSS 讀取電腦本地時刻，用於判斷時段，不用於測量耗時。
#
# Integer HHMMSS，0..235959，分秒欄位有效。07:29:35 -> 72935；午夜 -> 0。零是有效時刻，不是錯誤或 FALSE 旗標。

SUB Main()
    # 180000 表示包含 18:00:00，220000 表示不包含 22:00:00。單次讀取決定 Main 是否繼續，不註冊排程也不自動啟動批次。

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**參數與執行說明:**

- 180000 表示包含 18:00:00，220000 表示不包含 22:00:00。單次讀取決定 Main 是否繼續，不註冊排程也不自動啟動批次。

### 處理跨午夜的時段

```vb
# 處理跨午夜的時段
#
# 以 HHMMSS 讀取電腦本地時刻，用於判斷時段，不用於測量耗時。
#
# Integer HHMMSS，0..235959，分秒欄位有效。07:29:35 -> 72935；午夜 -> 0。零是有效時刻，不是錯誤或 FALSE 旗標。

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) 接受有效 HHMMSS。230000..20000 表示含 23:00、不含 02:00，以 OR
    # 處理午夜。相等界限代表空時段。安靜時段內 Main 會結束；輔助函式已完整提供。

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**參數與執行說明:**

- ClockInWindow(stamp,first,last) 接受有效 HHMMSS。230000..20000 表示含 23:00、不含 02:00，以 OR 處理午夜。相等界限代表空時段。安靜時段內 Main 會結束；輔助函式已完整提供。

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
