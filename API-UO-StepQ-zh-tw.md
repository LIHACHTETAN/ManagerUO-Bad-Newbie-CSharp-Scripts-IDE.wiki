# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求通過隊列一步；附加表格可以等待隊列空閒並確認。

## 完整語法

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## 參數

- `direction` — 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `run` — TRUE/1 - 運行請求，FALSE/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的佇列等待時間（以毫秒為單位）。 0/負數不等待釋放； waitForAck=TRUE 和 timeout=0 預計在 10000 毫秒之前確認。如果值為正數，則等待確認會收到相同持續時間的單獨時間段。
- `queue` — 可選標誌，預設TRUE。 FALSE 請求步驟時傳送 forcePacket；不會覆寫伺服器限製或清除累積的佇列。
- `waitForAck` — FALSE/absence - 立即傳回語句的結果。 TRUE — 等待發送步驟的確認/拒絕。

## 傳回值

Integer 沒有 waitForAck: 0..255 — sequence 已發送請求，包括有效的 0; 256 - 僅轉彎； -2 ——對客戶造成的障礙； -1 - 一般故障/佇列已滿/關閉/耐力。和 waitForAck=TRUE: 7 - 確認， 5 - 伺服器故障， 4 - 暫停; -1/-2/256 保留之前的意思。數位 7 形式無需等待 - sequence，不確認。考試 IF result 不足的。

## 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮 moveCheckStamina、moveExitOnDisconnect 和 moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在不分析結果和 WAIT 的情況下循環重複該命令：運動佇列和伺服器速度受到限制。
- 如果不等待，則命令不會確認位置變更。 LastStepQUsedDoor 顯示開門嘗試，而不是該步驟的結果。
- QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Register

請求通過隊列一步；附加表格可以等待隊列空閒並確認。

報名表：
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。

測試片段C#：
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 2. QueueStep

QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `QueueStep`.

#### 3. StepControlled

QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `StepControlled`.

Integer 沒有 waitForAck: 0..255 — sequence 已發送請求，包括有效的 0; 256 - 僅轉彎； -2 ——對客戶造成的障礙； -1 - 一般故障/佇列已滿/關閉/耐力。和 waitForAck=TRUE: 7 - 確認， 5 - 伺服器故障， 4 - 暫停; -1/-2/256 保留之前的意思。數位 7 形式無需等待 - sequence，不確認。考試 IF result 不足的。


## 範例

### 無需等待即可取得sequence

```vb
# 無需等待即可取得sequence
#
# 請求通過隊列一步；附加表格可以等待隊列空閒並且
# 確認。
#
# Integer 不含 waitForAck：0..255 - 發送請求的 sequence，包括有效的 0；256—
# 只轉；-2——客戶端的障礙；-1 - 一般失敗/完成
# 隊列/剪切/耐力。當 waitForAck=TRUE 時：7 - 確認，5 - 伺服器故障，4 -
# 超時; -1/-2/256 保留原意義。不等待表格中的數字7是sequence，不是
# 確認。檢查 IF result 是不夠的。

SUB Main()
    # direction=2 - E，run=FALSE。兩個參數表示正常設置，無需等待
    # 確認。
    # sequence=0 是可以接受的登台成功；sequence=256 表示轉彎。

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**參數與執行說明:**

- direction=2 - E，run=FALSE。兩個參數表示正常設置，無需等待確認。
- sequence=0 是可以接受的登台成功；sequence=256 表示轉彎。

### 等待確認

```vb
# 等待確認
#
# 請求通過隊列一步；附加表格可以等待隊列空閒並且
# 確認。
#
# Integer 不含 waitForAck：0..255 - 發送請求的 sequence，包括有效的 0；256—
# 只轉；-2——客戶端的障礙；-1 - 一般失敗/完成
# 隊列/剪切/耐力。當 waitForAck=TRUE 時：7 - 確認，5 - 伺服器故障，4 -
# 超時; -1/-2/256 保留原意義。不等待表格中的數字7是sequence，不是
# 確認。檢查 IF result 是不夠的。

SUB Main()
    # direction=4 - S、run=TRUE、timeout=1500 毫秒。 queue=TRUE，waitForAck=TRUE。
    # 等待座位然後確認最多可能需要兩個 1500 毫秒的時間間隔。 256 需要
    # 輪換的單獨核算。

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**參數與執行說明:**

- direction=4 - S、run=TRUE、timeout=1500 毫秒。 queue=TRUE，waitForAck=TRUE。
- 等待座位然後確認最多可能需要兩個 1500 毫秒的時間間隔。 256需要單獨考慮旋轉。

### 局部牆面單獨處理

```vb
# 局部牆面單獨處理
#
# 請求通過隊列一步；附加表格可以等待隊列空閒並且
# 確認。
#
# Integer 不含 waitForAck：0..255 - 發送請求的 sequence，包括有效的 0；256—
# 只轉；-2——客戶端的障礙；-1 - 一般失敗/完成
# 隊列/剪切/耐力。當 waitForAck=TRUE 時：7 - 確認，5 - 伺服器故障，4 -
# 超時; -1/-2/256 保留原意義。不等待表格中的數字7是sequence，不是
# 確認。檢查 IF result 是不夠的。

SUB Main()
    # direction=6 - W，run=FALSE; timeout=0 不排隊等候；queue=FALSE 請求 forcePacket，
    # waitForAck=FALSE.
    # ForcePacket不給穿牆的權利。對於 -2，計算不同的路線
    # 重新發送到同一小區。

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**參數與執行說明:**

- direction=6 — W, run=FALSE; timeout=0 不排隊等候； queue=FALSE 要求 forcePacket, waitForAck=FALSE.
- ForcePacket不給穿牆的權利。使用-2，計算不同的路線，而不是再次將其發送到同一個廣場。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
