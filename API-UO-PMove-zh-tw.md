# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過單獨的關鍵步驟向 X/Y 相容於移動命令，限制為 30 秒。

## 完整語法

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## 參數

- `targetX` — 目標世界X。
- `x` — 目標世界X。
- `targetY` — 目標世界Y。
- `y` — 目標世界Y。
- `z` — 第三個相容參數被接受但被忽略。對於高度控制，請使用 MoveXYZ。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 這是向目標的簡單移動，嘗試之間有 75 毫秒的暫停，無需全面搜索繞道。對於有障礙物的新場景，請使用 NewMoveXY。
- 如果在 30 秒內未達到確切的 X/Y，則會顯示一則訊息。從結果Unit不能得出成功；比較座標。
- MoveOff 停用該指令的關鍵步驟，MoveOn 再次啟用它。 PMove在關閉運動的情況下仍然可以等待到極限。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. PMove

透過單獨的關鍵步驟向 X/Y 相容移動命令，限制為 30 秒。

報名表：
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

這是向目標的簡單移動，兩次嘗試之間有 75 毫秒的暫停，無需全面搜索繞道。對於有障礙物的新場景，請使用 NewMoveXY。

測試片段C#：
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `PMove`.

#### 2. PMove

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

如果在 30 秒內未達到確切的 X/Y，則會顯示一則訊息。從結果Unit不能得出成功；比較座標。

測試片段C#：
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `PMove`.

#### 3. MakeStepByKey

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

MoveOff 停用該指令的關鍵步驟，MoveOn 再次啟用它。 PMove在關閉運動的情況下仍然可以等待到極限。

測試片段C#：
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MakeStepByKey`.

#### 4. Wait

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

MoveOff 停用該指令的關鍵步驟，MoveOn 再次啟用它。 PMove在關閉運動的情況下仍然可以等待到極限。

測試片段C#：
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Wait`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 透過下一個方格

```vb
# 透過下一個方格
#
# 透過單獨的關鍵步驟向 X/Y 相容於移動命令，限制為 30 秒。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # x/y 設定目的地。 MoveOn 啟用鍵盤步驟。
    # PMove 不回傳數字：位置是單獨讀取的。

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**參數與執行說明:**

- x/y 設定目的地。 MoveOn 啟用鍵盤步驟。
- PMove 不回傳數字：位置是單獨讀取的。

### 透過座標查看結果

```vb
# 透過座標查看結果
#
# 透過單獨的關鍵步驟向 X/Y 相容於移動命令，限制為 30 秒。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # 將 1445/1690 替換為您的可存取點。
    # 檢查比較兩個座標； Unit 不適合 IF UO.PMove(...)。

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**參數與執行說明:**

- 將 1445/1690 替換為您的可存取點。
- 檢查比較兩個座標； Unit 不適合 IF UO.PMove(...)。

### 與第三個參數相容的形式

```vb
# 與第三個參數相容的形式
#
# 透過單獨的關鍵步驟向 X/Y 相容於移動命令，限制為 30 秒。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # X/Y與現在的一致，所以沒有必要去。
    # z=20 被忽略，不會升到頂層。為此，您需要帶有真實點的 MoveXYZ
    # 樓梯。

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**參數與執行說明:**

- X/Y與現在的一致，所以沒有必要去。
- z=20 被忽略，不會升到頂層。為此，您需要帶有真實階梯點的 MoveXYZ。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
