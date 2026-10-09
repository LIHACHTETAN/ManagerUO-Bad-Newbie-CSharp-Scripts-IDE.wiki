# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求切換自己的Gargoyle的航班：從地面到航班，從航班到地面。這是一個動作，UO.Flying()只檢查狀態。該命令在需要某種模式的路由之前很有用。

## 完整語法

```text
UO.ToggleFly() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。這不是 TRUE/FALSE 或伺服器確認。處理伺服器回應後，使用 UO.Flying() 檢查實際結果。

## 行為

- 唯一的形式是UO.ToggleFly()，沒有ID、座標和參數TRUE/FALSE。與你的個性有關；其他mobile的航班不可變更。
- 使用子命令 0x0032 發送請求 0xBF。呼叫本身不會檢查種族、協議版本、伺服器權限或當前模式；在具有飛行支援的伺服器上為您自己的 Gargoyle 選擇它。
- 伺服器可能會發生故障，狀態更新會稍後出現。不要在等待循環中呼叫ToggleFly：再次呼叫可能會取消先前的切換。發送一個請求，讀取Flying，直到逾時。
- Z的高度和飛行標誌的高度是不同的數據。 UO.Flying() 返回 Integer 1/TRUE 或 0/FALSE；如果沒有字元或舊協議，FALSE也是可以的。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

分支 togglefly 呼叫 bridge.ToggleFly。

立即返回Unit，無需等待模式確認。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

它透過 Invoke 發送遊戲串流。

不在本地分配新標誌 Flying。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

生成包 0xBF / 0x0032。

接受和新狀態由伺服器決定；API 不回傳確認。

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

下面的EnsureFlight是BASIC的完整功能：檢查初始模式，發送一個指令並等待狀態一段有限的時間。


## 範例

### 如有必要，啟用飛行並檢查結果

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**參數與執行說明:**

- 此範例適用於飛行支援伺服器上的 Gargoyle。如果觀察到飛行，則 EnsureFlight(timeoutMs) 返回 1/TRUE，否則返回 0/FALSE。 2000 — 等待限制（以毫秒為單位）；每 50 毫秒檢查一次。如果您已經在飛行，則不會呼叫 ToggleFly。最多發送一個請求，然後檢查回應狀態。腳本暫停/調度程序延遲可以增加即時性。

### 僅在飛行期間請求登機

```vb
SUB Main()
    # 如果飛行已經關閉或角色遺失，我們不會更改模式。
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 直到40等待50 ms，只有一個請求。 Connected 檢查可防止將關閉視為成功著陸。暫停腳本會增加實際時間。

### 熱鍵手動切換命令

```vb
SUB Main()
    # 有意識toggle：狀態向相反方向變化。
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**參數與執行說明:**

- 將 Main 指派給一個按鍵以進行一次切換請求。這不是 EnsureFlight：在航班請求著陸期間再次按下。一個按鍵重複或兩個並行腳本可以發送多個請求；這裡沒有安裝限制器。

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
