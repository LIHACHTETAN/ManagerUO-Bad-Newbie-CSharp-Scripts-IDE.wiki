# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求安裝選定的安裝/項目。

## 完整語法

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## 參數

- `mount` — 可選的 serial 目標。如果沒有參數，則採用 LastTarget。這是 ID，而不是 graphic/type。必須載入並放置活動的 mobile 且位置不超過一個儲存格；該物品必須位於角色的物品欄中（例如，ethereal mount）。庫存中的任意物品都無法安裝：伺服器決定。

## 傳回值

Unit - 沒有回傳值。單獨一行調用，不與1/TRUE比較結果。伺服器回應後檢查25層。

## 行為

- 該命令發送請求以使用 UO (0x06) 協議對象，無需模擬滑鼠。它繞過通用介面處理程序 double-click：在 war mode 中，請求不會被攻擊取代。
- 從層 25 讀取安裝狀態。伺服器資料改變後；從指揮返回並不能確認著陸/卸載完成。
- 重複的 mount/dismount 請求會暫時合併：直到圖層變更、字元變更或 5 秒到期之前，不會傳送新請求。這可以防止腳本之間出現重複。
- 如果角色缺席、退出遊戲或角色死亡，則不會發送請求。所有權、可用性和座位的最終規則由伺服器決定。
- 如果角色已經掛載，目標是0/self，在指定條件下被破壞、死亡或不可用，則不會發送請求。地面上的物體被拒絕。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

分支Mount呼叫專用方法bridge.Mount。

常見的UseObject/GameActions.DoubleClick沒有使用。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

向通用BasicMountController傳輸遊戲串流請求。

控制器檢查玩家、圖層、目標和待處理的先前請求。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

對於有效的請求，請記住角色/當前層和時間。

將 serial 傳遞給 Send_DoubleClick - 0x06 套件函數的名稱。圖層本身不會改變。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

下面的等待範例是有時間限制的，並測試可觀察的狀態；伺服器可能會失敗。


## 範例

### 無參數登陸lasttarget

```vb
# 無參數登陸lasttarget
#
# 請求安裝選定的安裝/項目。
#
# Unit - 沒有回傳值。在單獨的線路上調用，不將結果與
# 1/TRUE。伺服器回應後檢查25層。

SUB Main()
    # 無參數：使用 LastTarget。 Print不確認伺服器的同意。

    # 首先，選擇你的坐騎作為遊戲target。
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**參數與執行說明:**

- 無參數：使用 LastTarget。 Print不確認伺服器的同意。

### 透過顯式 ID 和檢查層

```vb
# 透過顯式 ID 和檢查層
#
# 請求安裝選定的安裝/項目。
#
# Unit - 沒有回傳值。在單獨的線路上調用，不將結果與
# 1/TRUE。伺服器回應後檢查25層。

SUB Main()
    # mount=target，數字25指的是自己的字元層。如果已經騎行，新請求
    # 不需要。

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**參數與執行說明:**

- mount=target，數字25指的是自己的字元層。如果已經騎行，則無需提出新的請求。

### 功能齊全，等待有限

```vb
# 功能齊全，等待有限
#
# 請求安裝選定的安裝/項目。
#
# Unit - 沒有回傳值。在單獨的線路上調用，不將結果與
# 1/TRUE。伺服器回應後檢查25層。

SUB Main()
    # target - ID 目標。一個請求，然後等待20 50 ms。 TRUE/FALSE 返回我們的
    # helper、UO.Mount 本身回傳 Unit。
    # FALSE表示該層在此期間沒有出現；伺服器回應仍然可能較晚。

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**參數與執行說明:**

- target - ID 目標。一個請求，然後等待20 50 ms。 TRUE/FALSE 返回我們的 helper，UO.Mount 本身返回 Unit。
- FALSE表示該層在此期間沒有出現；伺服器回應仍然可能較晚。

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
