# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取遊戲伺服器回應延遲。不帶參數讀取上次測量；指定逾時則要求新回應。

## 完整語法

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## 參數

- `timeout` — timeout / timeoutMS：每次嘗試的等待毫秒數，轉成 Integer，最小為 0。0 可能送出請求但不等待，不表示無限等待。

## 傳回值

Integer，單位毫秒。>= 0 是測量值，0 毫秒也有效。-1 表示不可用；指定逾時時代表無法送出請求或未及時收到回應。不是 Boolean：0 不是失敗，-1 不是成功。

## 行為

- GetPing() 不傳送請求，立即讀取最新 ServerPing。舊測量不能證明現在連線正常。這是伺服器 echo，不是指示器的平滑值/TCP 備用值，也不是 ICMP Ping(host)。GetPing(timeout) 等待新回應後讀取最新伺服器測量。
- 等待只延遲呼叫指令碼，並非確認遊戲動作。不會重新連線或更改網路設定。伺服器可能忽略 echo；失敗本身不能證明斷線。排程也影響時間。不要每幀檢查；停止指令碼會中斷等待。
- [UO.GetPing](API-UO-GetPing-zh-tw) · [UO.CheckLag](API-UO-CheckLag-zh-tw) · [UO.IsOnline](API-UO-IsOnline-zh-tw)

### 內部函式：從呼叫到結果

讀取遊戲伺服器回應延遲。不帶參數讀取上次測量；指定逾時則要求新回應。

#### 1. GetPing

timeout

GetPing() 不傳送請求，立即讀取最新 ServerPing。舊測量不能證明現在連線正常。這是伺服器 echo，不是指示器的平滑值/TCP 備用值，也不是 ICMP Ping(host)。GetPing(timeout) 等待新回應後讀取最新伺服器測量。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GetPing`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing 在遊戲執行緒檢查世界與連線，以 SendPingProbe 傳送權杖，再以最多 10 毫秒的 Wait 等待該權杖回應世代改變。PingReceived 更新 ServerPing。逾時不會改用舊的成功測量。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing 在遊戲執行緒檢查世界與連線，以 SendPingProbe 傳送權杖，再以最多 10 毫秒的 Wait 等待該權杖回應世代改變。PingReceived 更新 ServerPing。逾時不會改用舊的成功測量。

專案原始碼: `src/ClassicUO.Client/Network/NetStatistics.cs`; 函式 `PingReceived`.

等待只延遲呼叫指令碼，並非確認遊戲動作。不會重新連線或更改網路設定。伺服器可能忽略 echo；失敗本身不能證明斷線。排程也影響時間。不要每幀檢查；停止指令碼會中斷等待。


## 範例

### GetPing — 1

```vb
# GetPing — 1
#
# 讀取遊戲伺服器回應延遲。不帶參數讀取上次測量；指定逾時則要求新回應。
#
# Integer，單位毫秒。>= 0 是測量值，0 毫秒也有效。-1 表示不可用；指定逾時時代表無法送出請求或未及時收到回應。不是 Boolean：0 不是失敗，-1 不是成功。

SUB Main()
    # 讀取快取而不增加流量。範例以 250 毫秒為界，讓指令碼等待 50 或 200 毫秒；未知值另行處理。這些是範例設定，不是通用伺服器限制。

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**參數與執行說明:**

- 讀取快取而不增加流量。範例以 250 毫秒為界，讓指令碼等待 50 或 200 毫秒；未知值另行處理。這些是範例設定，不是通用伺服器限制。

### GetPing — 2

```vb
# GetPing — 2
#
# 讀取遊戲伺服器回應延遲。不帶參數讀取上次測量；指定逾時則要求新回應。
#
# Integer，單位毫秒。>= 0 是測量值，0 毫秒也有效。-1 表示不可用；指定逾時時代表無法送出請求或未及時收到回應。不是 Boolean：0 不是失敗，-1 不是成功。

SUB Main()
    # 1000 是新回應的等待毫秒數。-1 結束程序。測量成功才另外請求 Hiding；echo 不代表技能成功。

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**參數與執行說明:**

- 1000 是新回應的等待毫秒數。-1 結束程序。測量成功才另外請求 Hiding；echo 不代表技能成功。

### GetPing — 3

```vb
# GetPing — 3
#
# 讀取遊戲伺服器回應延遲。不帶參數讀取上次測量；指定逾時則要求新回應。
#
# Integer，單位毫秒。>= 0 是測量值，0 毫秒也有效。-1 表示不可用；指定逾時時代表無法送出請求或未及時收到回應。不是 Boolean：0 不是失敗，-1 不是成功。

SUB Main()
    # 完整 MeanPing(samples, timeoutMs)：三次、每次 500 毫秒；平均值排除失敗，沒有成功則傳回 -1。samples 限 1–10；WAIT(100) 間隔請求。

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**參數與執行說明:**

- 完整 MeanPing(samples, timeoutMs)：三次、每次 500 毫秒；平均值排除失敗，沒有成功則傳回 -1。samples 限 1–10；WAIT(100) 間隔請求。

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
