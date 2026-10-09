# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

依名稱讀取暫存規則或計數。

## 完整語法

```text
UO.GListGet(nameValue:Any) -> Any
```

## 參數

- `nameValue` — Any 會轉成文字，名稱不分大小寫：bandage 與 BANDAGE 為同一鍵。建議使用非空字串；空名稱也合法。

## 傳回值

Any：已儲存的值及型別。缺少鍵時為 Integer 0；單憑結果無法區分已儲存的零。

## 行為

- 清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。
- 新名稱附加至尾端；同名鍵會在原位置更新值及大小寫。讀取不會刪除。遍歷需要固定索引時，不要中途清空或加入項目。
- 本機操作，不傳送封包、不搜尋物品、不等待。Set/Get 逐一查找名稱；大型集合宜使用 Dictionary。本系列沒有單鍵刪除命令，Clear 刪除全部。

### 內部函式：從呼叫到結果

依名稱讀取暫存規則或計數。

#### 1. GListGet

GListGet：查找名稱，傳回 Value 或 InjectionValue.Zero。

Any：已儲存的值及型別。缺少鍵時為 Integer 0；單憑結果無法區分已儲存的零。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GListGet`.

清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。


## 範例

### GListGet — 1

```vb
# GListGet — 1
#
# 依名稱讀取暫存規則或計數。
#
# Any：已儲存的值及型別。缺少鍵時為 Integer 0；單憑結果無法區分已儲存的零。

SUB Main()
    # BANDAGE 找到 bandage；0x0E21 是繃帶 graphic，不是 serial。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**參數與執行說明:**

- BANDAGE 找到 bandage；0x0E21 是繃帶 graphic，不是 serial。

### GListGet — 2

```vb
# GListGet — 2
#
# 依名稱讀取暫存規則或計數。
#
# Any：已儲存的值及型別。缺少鍵時為 Integer 0；單憑結果無法區分已儲存的零。

SUB Main()
    # 完整 HasEntry 函式遍歷 ASCII 名稱，區分已儲存零與不存在。

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**參數與執行說明:**

- 完整 HasEntry 函式遍歷 ASCII 名稱，區分已儲存零與不存在。

### GListGet — 3

```vb
# GListGet — 3
#
# 依名稱讀取暫存規則或計數。
#
# Any：已儲存的值及型別。缺少鍵時為 Integer 0；單憑結果無法區分已儲存的零。

SUB Main()
    # delay 為毫秒。檢查 50–5000 範圍後執行 WAIT(350)。

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**參數與執行說明:**

- delay 為毫秒。檢查 50–5000 範圍後執行 WAIT(350)。

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
