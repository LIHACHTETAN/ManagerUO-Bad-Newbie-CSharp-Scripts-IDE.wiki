# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

立即使用圖塊座標回應已活動的伺服器目標。

## 完整語法

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## 參數

- `Tile` — Graphic/type 磁磚、0..65535，而不是 serial。零表示沒有指定圖形的座標目標。
- `X` — 目前地圖上的世界座標X，0..65535。這不是螢幕像素或阿甘座標。
- `x` — 目前地圖上的世界座標X，0..65535。這不是螢幕像素或阿甘座標。
- `Y` — 目前地圖上的世界座標Y，0..65535。
- `y` — 目前地圖上的世界座標Y，0..65535。
- `Z` — 遊戲點的高度，對於網路target使用-128..127。這不是地板或設備層。
- `z` — 遊戲點的高度，對於網路target使用-128..127。這不是地板或設備層。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用 WaitTargetObject/WaitTargetTile/WaitTargetXYZ。
- 本地 ClientRequest* 和其他 callback 瞄準器不由此指令處理。
- graphic=0 的目標需要十字準線；物體視線不接受地面。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

立即使用圖塊座標回應已活動的伺服器目標。

報名表：
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用 WaitTargetObject/WaitTargetTile/WaitTargetXYZ。

測試片段C#：
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

本地 ClientRequest* 和其他 callback 瞄準器不由此指令處理。

測試片段C#：
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TargetToTile`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 回覆 視野開闊

```vb
# 回覆 視野開闊
#
# 立即使用圖塊座標回應已活動的伺服器目標。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 這些參數設定了真實點的範例：將座標和 graphic 替換為所需值。
    # 沒有任何內容添加到未來範圍隊列中。

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**參數與執行說明:**

- 這些參數設定了真實點的範例：將座標和 graphic 替換為所需值。
- 沒有任何內容添加到未來範圍隊列中。

### 首先等待視線

```vb
# 首先等待視線
#
# 立即使用圖塊座標回應已活動的伺服器目標。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 3000 — 最長等待時間（以毫秒為單位）；必須執行視線所要求的動作
    # 早些時候。
    # 僅在視線出現後才調用命令；然後遊戲動作就可以結束
    # 伺服器故障。

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**參數與執行說明:**

- 3000 — 最長等待時間（以毫秒為單位）；請求視線的動作必須事先執行。
- 僅在視線出現後才呼叫命令；遊戲操作可能會因伺服器故障而結束。

### 檢查是否有延遲反應

```vb
# 檢查是否有延遲反應
#
# 立即使用圖塊座標回應已活動的伺服器目標。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # CancelTarget 關閉舊作用域並清除佇列。
    # 如果沒有新的範圍，挑戰就不會產生預期。如果不同則佇列輸出保持0
    # 劇本沒有改變它。

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**參數與執行說明:**

- CancelTarget 關閉舊作用域並清除佇列。
- 如果沒有新的範圍，挑戰就不會產生預期。佇列輸出保持為 0，除非另一個腳本已變更它。

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
