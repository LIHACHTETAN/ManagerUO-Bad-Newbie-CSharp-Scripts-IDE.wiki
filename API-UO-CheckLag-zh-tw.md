# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查是否在期限內收到新的遊戲伺服器回應，例如網路延遲後決定是否繼續指令碼。

## 完整語法

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## 參數

- `timeout` — timeout / timeoutMS：每次嘗試的等待毫秒數，轉成 Integer，最小為 0。0 可能送出請求但不等待，不表示無限等待。
- `timeoutMS` — timeout / timeoutMS：每次嘗試的等待毫秒數，轉成 Integer，最小為 0。0 可能送出請求但不等待，不表示無限等待。
- `retries` — retries 是嘗試總數，不是額外重試數。轉成 Integer，最少一次。(250, 3) 表示最多三次、每次 250 毫秒，首次成功即結束。

## 傳回值

Integer Boolean：1 = TRUE 表示新回應；0 = FALSE 表示無法請求或逾時。單參數形式雖登錄為 Any，實際也傳回此 Integer，不是延遲或嘗試次數。

## 行為

- CheckLag()：一次，最多等待 10000 毫秒。CheckLag(timeoutMS)：一次，使用指定等待時間。CheckLag(timeout, retries)：直到成功或用完總次數。
- 等待只延遲呼叫指令碼，並非確認遊戲動作。不會重新連線或更改網路設定。伺服器可能忽略 echo；失敗本身不能證明斷線。排程也影響時間。不要每幀檢查；停止指令碼會中斷等待。
- [UO.GetPing](API-UO-GetPing-zh-tw) · [UO.CheckLag](API-UO-CheckLag-zh-tw) · [UO.IsOnline](API-UO-IsOnline-zh-tw)

### 內部函式：從呼叫到結果

檢查是否在期限內收到新的遊戲伺服器回應，例如網路延遲後決定是否繼續指令碼。

#### 1. CheckLag

timeout, retries

CheckLag()：一次，最多等待 10000 毫秒。CheckLag(timeoutMS)：一次，使用指定等待時間。CheckLag(timeout, retries)：直到成功或用完總次數。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `CheckLag`.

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

### CheckLag — 1

```vb
# CheckLag — 1
#
# 檢查是否在期限內收到新的遊戲伺服器回應，例如網路延遲後決定是否繼續指令碼。
#
# Integer Boolean：1 = TRUE 表示新回應；0 = FALSE 表示無法請求或逾時。單參數形式雖登錄為 Any，實際也傳回此 Integer，不是延遲或嘗試次數。

SUB Main()
    # 無參數最多等待十秒。TRUE 表示新 echo。Hiding 是另外的請求，仍可能被遊戲規則拒絕。

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**參數與執行說明:**

- 無參數最多等待十秒。TRUE 表示新 echo。Hiding 是另外的請求，仍可能被遊戲規則拒絕。

### CheckLag — 2

```vb
# CheckLag — 2
#
# 檢查是否在期限內收到新的遊戲伺服器回應，例如網路延遲後決定是否繼續指令碼。
#
# Integer Boolean：1 = TRUE 表示新回應；0 = FALSE 表示無法請求或逾時。單參數形式雖登錄為 Any，實際也傳回此 Integer，不是延遲或嘗試次數。

SUB Main()
    # 250 是單次等待，3 是總次數。成功即停止重試，0 不繼續後續動作。不是 250 毫秒測量，也不是額外三次。

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**參數與執行說明:**

- 250 是單次等待，3 是總次數。成功即停止重試，0 不繼續後續動作。不是 250 毫秒測量，也不是額外三次。

### CheckLag — 3

```vb
# CheckLag — 3
#
# 檢查是否在期限內收到新的遊戲伺服器回應，例如網路延遲後決定是否繼續指令碼。
#
# Integer Boolean：1 = TRUE 表示新回應；0 = FALSE 表示無法請求或逾時。單參數形式雖登錄為 Any，實際也傳回此 Integer，不是延遲或嘗試次數。

SUB Main()
    # CanContinue(timeoutMs, attempts) 先檢查 UO.IsOnline，再檢查新回應。此判斷中 FALSE = 0。500
    # 毫秒與兩次嘗試分開指定，不會自動重新連線。

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**參數與執行說明:**

- CanContinue(timeoutMs, attempts) 先檢查 UO.IsOnline，再檢查新回應。此判斷中 FALSE = 0。500 毫秒與兩次嘗試分開指定，不會自動重新連線。

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
