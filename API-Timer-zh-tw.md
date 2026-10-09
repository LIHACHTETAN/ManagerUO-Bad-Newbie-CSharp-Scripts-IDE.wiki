# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前 runtime 經過的秒數，包含小數部分，用於計算耗時及限制等待時間。

## 完整語法

```text
Timer() -> Decimal
```

## 參數

沒有參數。

## 傳回值

Decimal 秒數。399 毫秒約為 0.399。不是 Integer、Boolean、日期或從午夜起算的秒數。

## 行為

- 沒有參數，也沒有帶引數的形式。空括號只讀取時間，不會等待、建立計時器或傳送遊戲封包。
- 起點屬於此 runtime 執行個體。新啟動的程序可能取得新的時鐘；不要比較不同執行的讀數，也不要當成絕對日期儲存。WAIT 和腳本暫停時，實際時間仍然前進。
- UO.Timer()：十分之一秒；Now()：毫秒；Timer()：Decimal 秒數。兩次讀數必須使用同一函式。這些名稱採用本引擎的語意，與同名 Visual Basic 函式不同。
- 沒有 Int32 飽和上限。精度取決於單調碼錶與浮點表示方式，不能保證排程精度。
- 這是自己設定的延遲，不是伺服器技能／法術冷卻或成功確認。它不會繞過伺服器對移動或腳本的限制。

### 內部函式：從呼叫到結果

實際的 C# 內部步驟。範例中的輔助函式完整定義於腳本內，並非額外的 runtime 命令。

#### 1. Register

Register 將 Timer 綁定至 timeSource.SinceStart.TotalSeconds，傳回 Decimal。

Decimal 秒數。399 毫秒約為 0.399。不是 Integer、Boolean、日期或從午夜起算的秒數。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `Register`.

RealTimeSource 建構時啟動 Stopwatch。get_SinceStart 傳回單調經過時間，不受電腦日曆時鐘調整影響。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 起點屬於此 runtime 執行個體。新啟動的程序可能取得新的時鐘；不要比較不同執行的讀數，也不要當成絕對日期儲存。WAIT 和腳本暫停時，實際時間仍然前進。


## 範例

### 測量操作耗時

```vb
# 測量操作耗時
#
# 讀取目前 runtime 經過的秒數，包含小數部分，用於計算耗時及限制等待時間。
#
# Decimal 秒數。399 毫秒約為 0.399。不是 Integer、Boolean、日期或從午夜起算的秒數。

SUB Main()
    # WAIT(250) 要求等待 250 毫秒，實際排程可能更久。兩次讀數相減後除以 1.0，換算為秒。UO.Timer 的解析度只有 100 毫秒。

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**參數與執行說明:**

- WAIT(250) 要求等待 250 毫秒，實際排程可能更久。兩次讀數相減後除以 1.0，換算為秒。UO.Timer 的解析度只有 100 毫秒。

### 等待已請求的目標游標，最多約三秒

```vb
# 等待已請求的目標游標，最多約三秒
#
# 讀取目前 runtime 經過的秒數，包含小數部分，用於計算耗時及限制等待時間。
#
# Decimal 秒數。399 毫秒約為 0.399。不是 Integer、Boolean、日期或從午夜起算的秒數。

SUB Main()
    # 上限 3.0 使用此函式的單位。WAIT(50) 在檢查間讓出執行。UO.Targeting 檢查游標；範例不施法也不選擇目標。游標未出現時迴圈仍會結束。
    # 輪詢與排程可能延長等待，最後會重新讀取游標狀態。

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**參數與執行說明:**

- 上限 3.0 使用此函式的單位。WAIT(50) 在檢查間讓出執行。UO.Targeting 檢查游標；範例不施法也不選擇目標。游標未出現時迴圈仍會結束。
- 輪詢與排程可能延長等待，最後會重新讀取游標狀態。

### 可重用的本機重試間隔

```vb
# 可重用的本機重試間隔
#
# 讀取目前 runtime 經過的秒數，包含小數部分，用於計算耗時及限制等待時間。
#
# Decimal 秒數。399 毫秒約為 0.399。不是 Integer、Boolean、日期或從午夜起算的秒數。

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval) 完整定義於 Main 下方。interval=0.5 在此時鐘單位中為半秒。負間隔、時間倒退或
    # Integer 到達上限時傳回 FALSE；恰好到達間隔下限即傳回 TRUE。
    # 這是自己設定的延遲，不是伺服器技能／法術冷卻或成功確認。它不會繞過伺服器對移動或腳本的限制。

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**參數與執行說明:**

- IntervalPassed(started,current,interval) 完整定義於 Main 下方。interval=0.5 在此時鐘單位中為半秒。負間隔、時間倒退或 Integer 到達上限時傳回 FALSE；恰好到達間隔下限即傳回 TRUE。
- 這是自己設定的延遲，不是伺服器技能／法術冷卻或成功確認。它不會繞過伺服器對移動或腳本的限制。

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
