# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求單步/旋轉，如果發送了一步，則等待伺服器確認。

## 完整語法

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## 參數

- `Direction` — 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `Running` — TRUE/1 - 運行請求，FALSE/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。

## 傳回值

Integer: 7 — 此步驟已確認或僅執行轉彎； 5 — 伺服器拒絕了該步驟； 4 — 確認逾時（直到 10000 毫秒）; 3 — 該步驟被客戶端阻止； 2 — 隊列已滿； 0 - 一般故障、關機或缺乏耐力。這不是 true/false：例如非零代碼 5 意味著拒絕。

## 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮 moveCheckStamina、moveExitOnDisconnect 和 moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在不分析結果和 WAIT 的情況下循環重複該命令：運動佇列和伺服器速度受到限制。
- QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求單步/旋轉，如果發送了一步，則等待伺服器確認。

報名表：
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。

測試片段C#：
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. IsOnline

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

考慮 moveCheckStamina、moveExitOnDisconnect 和 moveOpenDoor。伺服器封禁和本地封禁是不同的。

測試片段C#：
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsOnline`.

#### 3. OpenDoor

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不要在不分析結果和 WAIT 的情況下循環重複該命令：運動佇列和伺服器速度受到限制。

測試片段C#：
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `OpenDoor`.

#### 4. Step

QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

```text
0 / 2 / 3 / 4 / 5 / 7
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Step`.

#### 5. QueueStep

QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `QueueStep`.

Integer: 7 — 此步驟已確認或僅執行轉彎； 5 — 伺服器拒絕了該步驟； 4 — 確認逾時（直到 10000 毫秒）; 3 — 該步驟被客戶端阻止； 2 — 隊列已滿； 0 - 一般故障、關機或缺乏耐力。這不是 true/false：例如非零代碼 5 意味著拒絕。


## 範例

### 向東邁進

```vb
# 向東邁進
#
# 請求單步/旋轉，如果發送了一步，則等待伺服器確認。
#
# Integer：7——該步已確認或僅進行一輪；5 - 伺服器拒絕該步驟；4—
# 確認逾時（最多 10000 毫秒）；3－客戶端阻止的步驟；2 - 佇列
# 過度擁擠；0—一般故障、關機或續航力不足。這不是 true/false：
# 例如，非零代碼 5 表示失敗。

SUB Main()
    # Direction=2 - E，Running=FALSE - 步驟。
    # 檢查確切的代碼7；要確認運動狀況，請比較 X/Y 前後的情況。

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**參數與執行說明:**

- Direction=2 - E，Running=FALSE - 步驟。
- 檢查確切的代碼7；要確認運動狀況，請比較 X/Y 前後的情況。

### 區分旋轉和平移

```vb
# 區分旋轉和平移
#
# 請求單步/旋轉，如果發送了一步，則等待伺服器確認。
#
# Integer：7——該步已確認或僅進行一輪；5 - 伺服器拒絕該步驟；4—
# 確認逾時（最多 10000 毫秒）；3－客戶端阻止的步驟；2 - 佇列
# 過度擁擠；0—一般故障、關機或續航力不足。這不是 true/false：
# 例如，非零代碼 5 表示失敗。

SUB Main()
    # Direction=0 - N。在調用之前和之後讀取座標。
    # 轉動或故障時可保持恆定位置，因此單獨需要 result。

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**參數與執行說明:**

- Direction=0 - N。在調用之前和之後讀取座標。
- 轉動或故障時可保持恆定位置，因此單獨需要 result。

### 處理運行時伺服器故障

```vb
# 處理運行時伺服器故障
#
# 請求單步/旋轉，如果發送了一步，則等待伺服器確認。
#
# Integer：7——該步已確認或僅進行一輪；5 - 伺服器拒絕該步驟；4—
# 確認逾時（最多 10000 毫秒）；3－客戶端阻止的步驟；2 - 佇列
# 過度擁擠；0—一般故障、關機或續航力不足。這不是 true/false：
# 例如，非零代碼 5 表示失敗。

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # 代碼 5 - 伺服器故障。 WAIT=250 ms 指定腳本暫停，且不保證下一個
    # 嘗試將會成功。

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**參數與執行說明:**

- Direction=4 — S, Running=TRUE.
- 代碼 5 - 伺服器故障。 WAIT=250 ms 暫停腳本，不保證下次嘗試會成功。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
