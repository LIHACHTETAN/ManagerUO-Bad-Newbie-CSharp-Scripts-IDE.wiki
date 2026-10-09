# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

依位置讀取項目名稱，以遍歷規則。

## 完整語法

```text
UO.GListPosName(index:Integer) -> String
```

## 參數

- `index` — Integer，範圍為 0 至 GListSize()-1。不是 serial、graphic 或堆疊數量。

## 傳回值

String：最後寫入的名稱大小寫。索引無效或鍵為空時傳回 ""。

## 行為

- 清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。
- 新名稱附加至尾端；同名鍵會在原位置更新值及大小寫。讀取不會刪除。遍歷需要固定索引時，不要中途清空或加入項目。
- 本機操作，不傳送封包、不搜尋物品、不等待。Set/Get 逐一查找名稱；大型集合宜使用 Dictionary。本系列沒有單鍵刪除命令，Clear 刪除全部。

### 內部函式：從呼叫到結果

依位置讀取項目名稱，以遍歷規則。

#### 1. GListPosName

GListPosName 檢查 0 <= index < Count：Key，否則 String.Empty。

String：最後寫入的名稱大小寫。索引無效或鍵為空時傳回 ""。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GListPosName`.

清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。


## 範例

### GListPosName — 1

```vb
# GListPosName — 1
#
# 依位置讀取項目名稱，以遍歷規則。
#
# String：最後寫入的名稱大小寫。索引無效或鍵為空時傳回 ""。

SUB Main()
    # 索引 0 為第一條規則，先檢查清單非空。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**參數與執行說明:**

- 索引 0 為第一條規則，先檢查清單非空。

### GListPosName — 2

```vb
# GListPosName — 2
#
# 依位置讀取項目名稱，以遍歷規則。
#
# String：最後寫入的名稱大小寫。索引無效或鍵為空時傳回 ""。

SUB Main()
    # HasEntry 對已記錄的零計數傳回 TRUE，對不存在的名稱傳回 FALSE。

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

- HasEntry 對已記錄的零計數傳回 TRUE，對不存在的名稱傳回 FALSE。

### GListPosName — 3

```vb
# GListPosName — 3
#
# 依位置讀取項目名稱，以遍歷規則。
#
# String：最後寫入的名稱大小寫。索引無效或鍵為空時傳回 ""。

SUB Main()
    # 第一項大小寫改為 BANDAGE，gold 仍是第二項。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 第一項大小寫改為 BANDAGE，gold 仍是第二項。

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
