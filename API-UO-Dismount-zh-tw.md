# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

如果角色目前已安裝，則要求卸載。

## 完整語法

```text
UO.Dismount() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。單獨一行調用，不與1/TRUE比較結果。伺服器回應後檢查25層。

## 行為

- 該命令發送請求以使用 UO (0x06) 協議對象，無需模擬滑鼠。它繞過通用介面處理程序 double-click：在 war mode 中，請求不會被攻擊取代。
- 從層 25 讀取安裝狀態。伺服器資料改變後；從指揮返回並不能確認著陸/卸載完成。
- 重複的 mount/dismount 請求會暫時合併：直到圖層變更、字元變更或 5 秒到期之前，不會傳送新請求。這可以防止腳本之間出現重複。
- 如果角色缺席、退出遊戲或角色死亡，則不會發送請求。所有權、可用性和座位的最終規則由伺服器決定。
- 如果層 25 為空，則沒有查詢，且 paperdoll 不會開啟。實用工具 boat item 和 graphic 0x3E96 不算是該團隊的普通坐騎。
- UO.Exec("dismount") 呼叫相同的處理程序並使用相同的重播保護。您無法在 dismount 行中傳遞參數：額外的參數會導致錯誤並且不會發送請求。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

分支Dismount呼叫專用方法bridge.Dismount。

常見的UseObject/GameActions.DoubleClick沒有使用。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

向通用BasicMountController傳輸遊戲串流請求。

控制器檢查玩家、圖層、目標和待處理的先前請求。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

對於有效的請求，請記住角色/當前層和時間。

將 serial 傳遞給 Send_DoubleClick - 0x06 套件函數的名稱。圖層本身不會改變。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

下面的等待範例是有時間限制的，並測試可觀察的狀態；伺服器可能會失敗。


## 範例

### 要求拆卸

```vb
# 要求拆卸
#
# 如果角色目前已安裝，則要求卸載。
#
# Unit - 沒有回傳值。單獨一行調用，不與1/TRUE比較結果。伺服器回應後檢查25層。

SUB Main()
    # 沒有參數。也沒有回傳值。

    # 如果 25 層為空，則該指令不傳送任何內容。
    UO.Dismount()
END SUB
```

**參數與執行說明:**

- 沒有參數。也沒有回傳值。

### 在請求之前檢查安裝項目的可用性

```vb
# 在請求之前檢查安裝項目的可用性
#
# 如果角色目前已安裝，則要求卸載。
#
# Unit - 沒有回傳值。單獨一行調用，不與1/TRUE比較結果。伺服器回應後檢查25層。

SUB Main()
    # ridden - 圖層項目的ID，不是再次呼叫Mount的目標。 Dismount 採用零參數。

    # ridden - 圖層項目的ID，不是再次呼叫Mount的目標。 Dismount 採用零參數。
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**參數與執行說明:**

- ridden - 圖層項目的ID，不是再次呼叫Mount的目標。 Dismount 採用零參數。

### 完成空層等待功能

```vb
# 完成空層等待功能
#
# 如果角色目前已安裝，則要求卸載。
#
# Unit - 沒有回傳值。單獨一行調用，不與1/TRUE比較結果。伺服器回應後檢查25層。

SUB Main()
    # 如果該層已為空或在預期內變為空，則 Helper 傳回 TRUE。它發送的請求不超過一個。
    # 這是伺服器回應後對客戶端狀態的檢查，而不是 UO.Dismount 的回傳值。

    # 如果該層已為空或在預期內變為空，則 Helper 傳回 TRUE。它發送的請求不超過一個。
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**參數與執行說明:**

- 如果該層已為空或在預期內變為空，則 Helper 傳回 TRUE。它發送的請求不超過一個。
- 這是伺服器回應後對客戶端狀態的檢查，而不是 UO.Dismount 的回傳值。

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
