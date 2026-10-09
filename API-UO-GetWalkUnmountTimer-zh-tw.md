# UO.GetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

模式：徒步行走。讀取設定的每步間隔，單位為毫秒。暫時減速前可先保存這個值。

## 完整語法

```text
UO.GetWalkUnmountTimer() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer：400..2000 毫秒，預設 400。這是設定的延遲，不是 Boolean、ping、FPS、serial 或實測伺服器回應時間。不接受參數。

## 行為

- 只變更此模式，其他三種模式有各自的間隔。呼叫本身不移動角色、不上坐騎，也不選擇步行或奔跑。
- 此設定由本客戶端的手動移動、地圖路線與腳本共用。暫時修改前保存原值，結束後恢復；避免多個程序同時修改。
- 伺服器速度模式與飛行也會影響移動模式。障礙、轉向、伺服器確認與網路延遲可能增加實際時間。漏掉畫面更新不會造成加速補發移動封包。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函式：從呼叫到結果

模式：徒步行走。讀取設定的每步間隔，單位為毫秒。暫時減速前可先保存這個值。

#### 1. ExecuteClientApiCompatibility

state.WalkUnmountTimer

讀取相應狀態屬性，不發送封包也不等待。恢復保存的狀態時同樣強制套用下限。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

PlayerMobile.Walk 檢查間隔、佇列限制和下次允許請求的時間。提高 FPS 不會縮短間隔。設定指令本身不發送移動封包。


## 範例

### 讀取目前間隔

```vb
# 讀取目前間隔
#
# 模式：徒步行走。讀取設定的每步間隔，單位為毫秒。暫時減速前可先保存這個值。
#
# Integer：400..2000 毫秒，預設 400。這是設定的延遲，不是 Boolean、ping、FPS、serial 或實測伺服器回應時間。不接受參數。

SUB Main()
    # 沒有參數。delayMs 僅包含此模式的設定間隔。

    # 沒有參數。delayMs 僅包含此模式的設定間隔。
    VAR delayMs = UO.GetWalkUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**參數與執行說明:**

- 沒有參數。delayMs 僅包含此模式的設定間隔。

### 估算五步的延遲

```vb
# 估算五步的延遲
#
# 模式：徒步行走。讀取設定的每步間隔，單位為毫秒。暫時減速前可先保存這個值。
#
# Integer：400..2000 毫秒，預設 400。這是設定的延遲，不是 Boolean、ping、FPS、serial 或實測伺服器回應時間。不接受參數。

SUB Main()
    # steps=5 是範例的區域變數。乘積只估算間隔造成的延遲，不保證抵達時間，也不是路線逾時。

    # steps=5 是範例的區域變數。乘積只估算間隔造成的延遲，不保證抵達時間，也不是路線逾時。
    VAR steps = 5
    VAR delayMs = UO.GetWalkUnmountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**參數與執行說明:**

- steps=5 是範例的區域變數。乘積只估算間隔造成的延遲，不保證抵達時間，也不是路線逾時。

### 恢復標準速度

```vb
# 恢復標準速度
#
# 模式：徒步行走。讀取設定的每步間隔，單位為毫秒。暫時減速前可先保存這個值。
#
# Integer：400..2000 毫秒，預設 400。這是設定的延遲，不是 Boolean、ping、FPS、serial 或實測伺服器回應時間。不接受參數。

SUB Main()
    # Value=400 毫秒恢復此模式，不啟動路線，也不改變其他模式。

    # Value=400 毫秒恢復此模式，不啟動路線，也不改變其他模式。
    VAR previous = UO.GetWalkUnmountTimer()
    IF previous > 400 THEN
        UO.SetWalkUnmountTimer(400)
    END IF
END SUB
```

**參數與執行說明:**

- Value=400 毫秒恢復此模式，不啟動路線，也不改變其他模式。

---

[ru](API-UO-GetWalkUnmountTimer) · [en](API-UO-GetWalkUnmountTimer-en) · [uk](API-UO-GetWalkUnmountTimer-uk) · [de](API-UO-GetWalkUnmountTimer-de) · [fr](API-UO-GetWalkUnmountTimer-fr) · [it](API-UO-GetWalkUnmountTimer-it) · [es](API-UO-GetWalkUnmountTimer-es) · [zh-tw](API-UO-GetWalkUnmountTimer-zh-tw) · [ja](API-UO-GetWalkUnmountTimer-ja) · [ko](API-UO-GetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
