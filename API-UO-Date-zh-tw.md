# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

以 YYMMDD 讀取電腦本地日曆日期，用於每日批次標籤或偵測日期變化。

## 完整語法

```text
UO.Date() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer YYMMDD：2026-09-30 -> 260930。不含分隔符，也不保留前置零。不是耗時、Unix 時間或 TRUE/FALSE。

## 行為

- 沒有參數，也沒有帶引數的形式。空括號只讀取時間，不會等待、建立計時器或傳送遊戲封包。
- RealTimeSource.Now 讀取 DateTime.Now，即電腦本地日期／時間，不是 UTC、分流時間或遊戲時鐘。時區、夏令時間及手動調整都會影響結果。每次呼叫各自擷取一個時刻。
- 只保留年份最後兩位：2000-01-01 與 2100-01-01 都得到 101，無法區分世紀。分開呼叫 Date 和 Time 可能跨越午夜。
- 不要將日曆編碼相減來測量延遲。應使用同一次執行的兩個 Timer() 讀數。日曆時鐘可能往回調整。

### 內部函式：從呼叫到結果

實際的 C# 內部步驟。範例中的輔助函式完整定義於腳本內，並非額外的 runtime 命令。

#### 1. Date

Date 讀取一次 timeSource.Now，計算 (Year % 100) * 10000 + Month * 100 + Day。

Integer YYMMDD：2026-09-30 -> 260930。不含分隔符，也不保留前置零。不是耗時、Unix 時間或 TRUE/FALSE。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `Date`.

RealTimeSource.Now 讀取 DateTime.Now，即電腦本地日期／時間，不是 UTC、分流時間或遊戲時鐘。時區、夏令時間及手動調整都會影響結果。每次呼叫各自擷取一個時刻。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 只保留年份最後兩位：2000-01-01 與 2100-01-01 都得到 101，無法區分世紀。分開呼叫 Date 和 Time 可能跨越午夜。


## 範例

### 標示每日採集批次

```vb
# 標示每日採集批次
#
# 以 YYMMDD 讀取電腦本地日曆日期，用於每日批次標籤或偵測日期變化。
#
# Integer YYMMDD：2026-09-30 -> 260930。不含分隔符，也不保留前置零。不是耗時、Unix 時間或 TRUE/FALSE。

SUB Main()
    # 無參數呼叫的結果只儲存一次；sessionLabel 是 harvest-260930 之類的字串。Print 只顯示標籤，不建立檔案也不開始採集。

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**參數與執行說明:**

- 無參數呼叫的結果只儲存一次；sessionLabel 是 harvest-260930 之類的字串。Print 只顯示標籤，不建立檔案也不開始採集。

### 本地日期變化時結束批次

```vb
# 本地日期變化時結束批次
#
# 以 YYMMDD 讀取電腦本地日曆日期，用於每日批次標籤或偵測日期變化。
#
# Integer YYMMDD：2026-09-30 -> 260930。不含分隔符，也不保留前置零。不是耗時、Unix 時間或 TRUE/FALSE。

SUB Main()
    # originalDate 保存起始日期。Timer 將觀察限制為 60 秒，WAIT(1000) 約每秒檢查一次。日期改變即結束 Main，不會無限等到午夜，也不代表伺服器日期改變。

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**參數與執行說明:**

- originalDate 保存起始日期。Timer 將觀察限制為 60 秒，WAIT(1000) 約每秒檢查一次。日期改變即結束 Main，不會無限等到午夜，也不代表伺服器日期改變。

### 擷取年、月、日

```vb
# 擷取年、月、日
#
# 以 YYMMDD 讀取電腦本地日曆日期，用於每日批次標籤或偵測日期變化。
#
# Integer YYMMDD：2026-09-30 -> 260930。不含分隔符，也不保留前置零。不是耗時、Unix 時間或 TRUE/FALSE。

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) 已完整提供：向下取整的除法與 MOD 100 擷取月份。day 取最後兩位，shortYear 並非完整年份。260930 得到 26、9、30。

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**參數與執行說明:**

- MonthPart(stamp) 已完整提供：向下取整的除法與 MOD 100 擷取月份。day 取最後兩位，shortYear 並非完整年份。260930 得到 26、9、30。

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
