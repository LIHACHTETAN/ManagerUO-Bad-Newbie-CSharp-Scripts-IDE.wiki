# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

立即回應已經活動的伺服器目標 serial。

## 完整語法

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## 參數

- `ObjID` — 項目或字元的 Serial/ID、數字或 hex/十進位字串、self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是type。在對命名物件進行操作之前，請檢查 Exists；未解析的別名給出 serial 0。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用 WaitTargetObject/WaitTargetTile/WaitTargetXYZ。
- 本地 ClientRequest* 和其他 callback 瞄準器不由此指令處理。
- 伺服器判斷目標是否有效。對於不在記憶體中的 serial，ID 與零圖形/座標欄位一起傳送。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

立即回應已經活動的伺服器目標 serial。

報名表：
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用 WaitTargetObject/WaitTargetTile/WaitTargetXYZ。

測試片段C#：
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

本地 ClientRequest* 和其他 callback 瞄準器不由此指令處理。

測試片段C#：
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TargetToObject`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 回覆 視野開闊

```vb
# 回覆 視野開闊
#
# 立即回應已經活動的伺服器目標 serial。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 參數定義角色本身。
    # 沒有任何內容添加到未來範圍隊列中。

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**參數與執行說明:**

- 參數定義角色本身。
- 沒有任何內容添加到未來範圍隊列中。

### 首先等待視線

```vb
# 首先等待視線
#
# 立即回應已經活動的伺服器目標 serial。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 3000 — 最長等待時間（以毫秒為單位）；必須執行視線所要求的動作
    # 早些時候。
    # 僅在視線出現後才調用命令；然後遊戲動作就可以結束
    # 伺服器故障。

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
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
# 立即回應已經活動的伺服器目標 serial。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # CancelTarget 關閉舊作用域並清除佇列。
    # 如果沒有新的範圍，挑戰就不會產生預期。如果不同則佇列輸出保持0
    # 劇本沒有改變它。

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**參數與執行說明:**

- CancelTarget 關閉舊作用域並清除佇列。
- 如果沒有新的範圍，挑戰就不會產生預期。佇列輸出保持為 0，除非另一個腳本已變更它。

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
