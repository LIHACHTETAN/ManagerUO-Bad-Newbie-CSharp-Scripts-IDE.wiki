# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

計算具名項目數，用於判斷空清單或限制遍歷。

## 完整語法

```text
UO.GListSize() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer >= 0：唯一名稱數，不是物品數或堆疊單位數。

## 行為

- 清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。
- 新名稱附加至尾端；同名鍵會在原位置更新值及大小寫。讀取不會刪除。遍歷需要固定索引時，不要中途清空或加入項目。
- 本機操作，不傳送封包、不搜尋物品、不等待。Set/Get 逐一查找名稱；大型集合宜使用 Dictionary。本系列沒有單鍵刪除命令，Clear 刪除全部。

### 內部函式：從呼叫到結果

計算具名項目數，用於判斷空清單或限制遍歷。

#### 1. GListSize

GListSize 讀取 globalList.Count。

Integer >= 0：唯一名稱數，不是物品數或堆疊單位數。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GListSize`.

清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。


## 範例

### GListSize — 1

```vb
# GListSize — 1
#
# 計算具名項目數，用於判斷空清單或限制遍歷。
#
# Integer >= 0：唯一名稱數，不是物品數或堆疊單位數。

SUB Main()
    # 空清單在處理規則前結束程序。

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**參數與執行說明:**

- 空清單在處理規則前結束程序。

### GListSize — 2

```vb
# GListSize — 2
#
# 計算具名項目數，用於判斷空清單或限制遍歷。
#
# Integer >= 0：唯一名稱數，不是物品數或堆疊單位數。

SUB Main()
    # 合法索引為 0、1；i < Size 避免讀取索引 2。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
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

- 合法索引為 0、1；i < Size 避免讀取索引 2。

### GListSize — 3

```vb
# GListSize — 3
#
# 計算具名項目數，用於判斷空清單或限制遍歷。
#
# Integer >= 0：唯一名稱數，不是物品數或堆疊單位數。

SUB Main()
    # 取代 BANDAGE 後 Size 仍為 2。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**參數與執行說明:**

- 取代 BANDAGE 後 Size 仍為 2。

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
