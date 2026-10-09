# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將一步請求直接傳遞給 bridge。

## 完整語法

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## 參數

- `direction` — Integer; direction & 7 給出 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — 可選Integer Boolean：0/無-行走，非零-運行。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 bridge.Step(direction & 7, running != 0)，捨棄完整的 0/2/3/4/5/7 結果碼；公開結果為 Unit。這是一次步伐／轉向，不是路徑。Step 內部最多 10000 毫秒的等待仍存在，但指令碼不取得確認／拒絕／逾時碼。
- 此分支不符合 UO.Step 中的 runtime 條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 bridge/Player.Walk本身和伺服器仍然檢查動作。
- QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias 呼叫 bridge.Step(direction & 7, running != 0)，捨棄完整的 0/2/3/4/5/7 結果碼；公開結果為 Unit。這是一次步伐／轉向，不是路徑。Step 內部最多 10000 毫秒的等待仍存在，但指令碼不取得確認／拒絕／逾時碼。

ExecuteLegacyManualAlias 呼叫 bridge.Step(direction&7,running!=0)，然後丟棄回傳的 1/0。這是一個步驟，而不是通往座標的路徑。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

```text
0 / 2 / 3 / 4 / 5 / 7
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Step`.

#### 3. QueueStep

QueueStep 在遊戲執行緒檢查玩家、連線、方向、佇列、步伐時序及本機可通行性。各次呼叫在 Player.Walk 前各自保存該 sequence 的 Confirm／Deny 世代及 Walker，再將 Result 與此快照一起回傳。Step 與等待中的 StepControlled 僅比較此保存資料，不使用被其他請求覆寫的共用欄位；玩家／Walker 被替換時以一般失敗結束等待。另一個命令的確認不會確認此步伐。僅轉向而沒有位移仍是獨立情況。

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `QueueStep`.

此分支不符合 UO.Step 中的 runtime 條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 bridge/Player.Walk本身和伺服器仍然檢查動作。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將一步請求直接傳遞給 bridge。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將一步請求直接傳遞給 bridge。

    # 將一步請求直接傳遞給 bridge。
    UO.Specmove(0)
End Sub
```

**參數與執行說明:**

- 將一步請求直接傳遞給 bridge。

### 顯式選項

```vb
# 顯式選項
#
# 將一步請求直接傳遞給 bridge。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 bridge.Step(direction&7,running!=0)，然後丟棄
    # 返回 1/0。這是一個步驟，而不是通往座標的路徑。

    # ExecuteLegacyManualAlias 呼叫 bridge.Step(direction&7,running!=0)，然後丟棄回傳的 1/0。這是一個步驟，而不是通往座標的路徑。
    UO.Specmove(2, 1)
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 bridge.Step(direction&7,running!=0)，然後丟棄回傳的 1/0。這是一個步驟，而不是通往座標的路徑。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將一步請求直接傳遞給 bridge。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 此分支不符合 runtime 條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor
    # UO.Step。 bridge/Player.Walk本身和伺服器仍然檢查動作。

    # 此分支不符合 UO.Step 中的 runtime 條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 bridge/Player.Walk本身和伺服器仍然檢查動作。
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**參數與執行說明:**

- 此分支不符合 UO.Step 中的 runtime 條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 bridge/Player.Walk本身和伺服器仍然檢查動作。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
