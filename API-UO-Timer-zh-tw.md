# UO.Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前 runtime 經過的時間，單位為十分之一秒，用於本機延遲與動作時間標記。

## 完整語法

```text
UO.Timer() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer 0..2147483647；一單位 = 100 毫秒。399 毫秒得到 3。這是計時讀數，不是 Boolean 或剩餘冷卻時間。

## 行為

- 沒有參數，也沒有帶引數的形式。空括號只讀取時間，不會等待、建立計時器或傳送遊戲封包。
- 起點屬於此 runtime 執行個體。新啟動的程序可能取得新的時鐘；不要比較不同執行的讀數，也不要當成絕對日期儲存。WAIT 和腳本暫停時，實際時間仍然前進。
- UO.Timer()：十分之一秒；Now()：毫秒；Timer()：Decimal 秒數。兩次讀數必須使用同一函式。這些名稱採用本引擎的語意，與同名 Visual Basic 函式不同。
- 捨去不足十分之一秒的部分。約 2485.5 天後到達 2147483647 並保持不變，不會溢位回繞。
- 這是自己設定的延遲，不是伺服器技能／法術冷卻或成功確認。它不會繞過伺服器對移動或腳本的限制。

### 內部函式：從呼叫到結果

實際的 C# 內部步驟。範例中的輔助函式完整定義於腳本內，並非額外的 runtime 命令。

#### 1. Timer

floor(max(0, min(2147483647, 經過毫秒 / 100)))。

Integer 0..2147483647；一單位 = 100 毫秒。399 毫秒得到 3。這是計時讀數，不是 Boolean 或剩餘冷卻時間。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `Timer`.

RealTimeSource 建構時啟動 Stopwatch。get_SinceStart 傳回單調經過時間，不受電腦日曆時鐘調整影響。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 起點屬於此 runtime 執行個體。新啟動的程序可能取得新的時鐘；不要比較不同執行的讀數，也不要當成絕對日期儲存。WAIT 和腳本暫停時，實際時間仍然前進。


## 範例

### 測量操作耗時

```vb
# 測量操作耗時
#
# 讀取目前 runtime 經過的時間，單位為十分之一秒，用於本機延遲與動作時間標記。
#
# Integer 0..2147483647；一單位 = 100 毫秒。399 毫秒得到 3。這是計時讀數，不是 Boolean 或剩餘冷卻時間。

SUB Main()
    # WAIT(250) 要求等待 250 毫秒，實際排程可能更久。兩次讀數相減後除以 10.0，換算為秒。UO.Timer 的解析度只有 100 毫秒。

    VAR started = UO.Timer()
    WAIT(250)
    VAR elapsed = UO.Timer() - started
    VAR seconds = elapsed / 10.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**參數與執行說明:**

- WAIT(250) 要求等待 250 毫秒，實際排程可能更久。兩次讀數相減後除以 10.0，換算為秒。UO.Timer 的解析度只有 100 毫秒。

### 等待已請求的目標游標，最多約三秒

```vb
# 等待已請求的目標游標，最多約三秒
#
# 讀取目前 runtime 經過的時間，單位為十分之一秒，用於本機延遲與動作時間標記。
#
# Integer 0..2147483647；一單位 = 100 毫秒。399 毫秒得到 3。這是計時讀數，不是 Boolean 或剩餘冷卻時間。

SUB Main()
    # 上限 30 使用此函式的單位。WAIT(50) 在檢查間讓出執行。UO.Targeting 檢查游標；範例不施法也不選擇目標。游標未出現時迴圈仍會結束。
    # 額外的飽和檢查可在 Integer 計數器到達上限時結束等待。最後會重新讀取游標狀態，兩次讀取之間仍可能變化。

    VAR started = UO.Timer()
    WHILE UO.Timer() - started < 30 AND NOT UO.Targeting()
        IF UO.Timer() >= 2147483647 THEN
            EXIT WHILE
        END IF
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

- 上限 30 使用此函式的單位。WAIT(50) 在檢查間讓出執行。UO.Targeting 檢查游標；範例不施法也不選擇目標。游標未出現時迴圈仍會結束。
- 額外的飽和檢查可在 Integer 計數器到達上限時結束等待。最後會重新讀取游標狀態，兩次讀取之間仍可能變化。

### 可重用的本機重試間隔

```vb
# 可重用的本機重試間隔
#
# 讀取目前 runtime 經過的時間，單位為十分之一秒，用於本機延遲與動作時間標記。
#
# Integer 0..2147483647；一單位 = 100 毫秒。399 毫秒得到 3。這是計時讀數，不是 Boolean 或剩餘冷卻時間。

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) 完整定義於 Main 下方。interval=5 在此時鐘單位中為半秒。負間隔、時間倒退或 Integer
    # 到達上限時傳回 FALSE；恰好到達間隔下限即傳回 TRUE。
    # 這是自己設定的延遲，不是伺服器技能／法術冷卻或成功確認。它不會繞過伺服器對移動或腳本的限制。

    VAR started = UO.Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, UO.Timer(), 5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**參數與執行說明:**

- IntervalPassed(started,current,interval) 完整定義於 Main 下方。interval=5 在此時鐘單位中為半秒。負間隔、時間倒退或 Integer 到達上限時傳回 FALSE；恰好到達間隔下限即傳回 TRUE。
- 這是自己設定的延遲，不是伺服器技能／法術冷卻或成功確認。它不會繞過伺服器對移動或腳本的限制。

---

[ru](API-UO-Timer) · [en](API-UO-Timer-en) · [uk](API-UO-Timer-uk) · [de](API-UO-Timer-de) · [fr](API-UO-Timer-fr) · [it](API-UO-Timer-it) · [es](API-UO-Timer-es) · [zh-tw](API-UO-Timer-zh-tw) · [ja](API-UO-Timer-ja) · [ko](API-UO-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
