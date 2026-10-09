# UO.SetRunUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

模式：徒步奔跑。設定每步間隔以減速或恢復標準速度，不能超過標準移動速率。

## 完整語法

```text
UO.SetRunUnmountTimer(Value:Any) -> Unit
```

## 參數

- `Value` — 必填整數毫秒，範圍 200..2000。小於下限的數字（包括零和負數）改為 200；大於 2000 的值改為 2000。

## 傳回值

Unit：沒有傳回值。獨立呼叫，使用 UO.GetRunUnmountTimer() 讀取套用值。設定成功不代表步伐已獲確認。

## 行為

- 只變更此模式，其他三種模式有各自的間隔。呼叫本身不移動角色、不上坐騎，也不選擇步行或奔跑。
- 此設定由本客戶端的手動移動、地圖路線與腳本共用。暫時修改前保存原值，結束後恢復；避免多個程序同時修改。
- 伺服器速度模式與飛行也會影響移動模式。障礙、轉向、伺服器確認與網路延遲可能增加實際時間。漏掉畫面更新不會造成加速補發移動封包。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函式：從呼叫到結果

模式：徒步奔跑。設定每步間隔以減速或恢復標準速度，不能超過標準移動速率。

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

將 Value 轉成 Integer 並限制範圍。SetMovementTimers 把四種間隔傳給遊戲執行緒，ConfigureYokoMovementTimers 再檢查一次界限。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

將 Value 轉成 Integer 並限制範圍。SetMovementTimers 把四種間隔傳給遊戲執行緒，ConfigureYokoMovementTimers 再檢查一次界限。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

將 Value 轉成 Integer 並限制範圍。SetMovementTimers 把四種間隔傳給遊戲執行緒，ConfigureYokoMovementTimers 再檢查一次界限。

專案原始碼: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; 函式 `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk 檢查間隔、佇列限制和下次允許請求的時間。提高 FPS 不會縮短間隔。設定指令本身不發送移動封包。

專案原始碼: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; 函式 `Walk`.

PlayerMobile.Walk 檢查間隔、佇列限制和下次允許請求的時間。提高 FPS 不會縮短間隔。設定指令本身不發送移動封包。


## 範例

### 恢復標準速度

```vb
# 恢復標準速度
#
# 模式：徒步奔跑。設定每步間隔以減速或恢復標準速度，不能超過標準移動速率。
#
# Unit：沒有傳回值。獨立呼叫，使用 UO.GetRunUnmountTimer() 讀取套用值。設定成功不代表步伐已獲確認。

SUB Main()
    # Value=200 毫秒恢復此模式，不啟動路線，也不改變其他模式。

    # Value=200 毫秒恢復此模式，不啟動路線，也不改變其他模式。
    UO.SetRunUnmountTimer(200)
END SUB
```

**參數與執行說明:**

- Value=200 毫秒恢復此模式，不啟動路線，也不改變其他模式。

### 暫時放慢移動請求

```vb
# 暫時放慢移動請求
#
# 模式：徒步奔跑。設定每步間隔以減速或恢復標準速度，不能超過標準移動速率。
#
# Unit：沒有傳回值。獨立呼叫，使用 UO.GetRunUnmountTimer() 讀取套用值。設定成功不代表步伐已獲確認。

SUB Main()
    # Value=300 增加 100 毫秒。Direction=2 表示東方；Running=TRUE。請選空曠方向；騎乘模式須先上坐騎。Step 的 7 可代表請求已確認或僅轉向，不是
    # Boolean，也不能證明已換到另一格。FINALLY 在正常完成或錯誤處理後恢復原間隔。

    # 暫時放慢移動請求
    VAR previous = UO.GetRunUnmountTimer()
    TRY
        UO.SetRunUnmountTimer(300)
        # Direction=2, Running=TRUE; 7: confirmed / turn only.
        VAR result = UO.Step(2, TRUE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetRunUnmountTimer(previous)
    END TRY
END SUB
```

**參數與執行說明:**

- Value=300 增加 100 毫秒。Direction=2 表示東方；Running=TRUE。請選空曠方向；騎乘模式須先上坐騎。Step 的 7 可代表請求已確認或僅轉向，不是 Boolean，也不能證明已換到另一格。FINALLY 在正常完成或錯誤處理後恢復原間隔。

### 檢查下限

```vb
# 檢查下限
#
# 模式：徒步奔跑。設定每步間隔以減速或恢復標準速度，不能超過標準移動速率。
#
# Unit：沒有傳回值。獨立呼叫，使用 UO.GetRunUnmountTimer() 讀取套用值。設定成功不代表步伐已獲確認。

SUB Main()
    # Value=1 會限制為 200。此範例不發送移動請求，並恢復原始設定。

    # 檢查下限
    VAR previous = UO.GetRunUnmountTimer()
    TRY
        UO.SetRunUnmountTimer(1)
        VAR applied = UO.GetRunUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetRunUnmountTimer(previous)
    END TRY
END SUB
```

**參數與執行說明:**

- Value=1 會限制為 200。此範例不發送移動請求，並恢復原始設定。

---

[ru](API-UO-SetRunUnmountTimer) · [en](API-UO-SetRunUnmountTimer-en) · [uk](API-UO-SetRunUnmountTimer-uk) · [de](API-UO-SetRunUnmountTimer-de) · [fr](API-UO-SetRunUnmountTimer-fr) · [it](API-UO-SetRunUnmountTimer-it) · [es](API-UO-SetRunUnmountTimer-es) · [zh-tw](API-UO-SetRunUnmountTimer-zh-tw) · [ja](API-UO-SetRunUnmountTimer-ja) · [ko](API-UO-SetRunUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
