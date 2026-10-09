# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在暫存清單中儲存具名值，例如拾取規則的 graphic 或處理計數。

## 完整語法

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## 參數

- `nameValue` — Any 會轉成文字，名稱不分大小寫：bandage 與 BANDAGE 為同一鍵。建議使用非空字串；空名稱也合法。
- `value` — Any 保留 BASIC 值及型別，例如 Integer graphic／計數或 String 模式。不會建立遊戲物品。

## 傳回值

Unit：不傳回值，單獨呼叫。

## 行為

- 清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。
- 新名稱附加至尾端；同名鍵會在原位置更新值及大小寫。讀取不會刪除。遍歷需要固定索引時，不要中途清空或加入項目。
- 本機操作，不傳送封包、不搜尋物品、不等待。Set/Get 逐一查找名稱；大型集合宜使用 Dictionary。本系列沒有單鍵刪除命令，Clear 刪除全部。

### 內部函式：從呼叫到結果

在暫存清單中儲存具名值，例如拾取規則的 graphic 或處理計數。

#### 1. GListSet

GListSet：名稱 ToString、FindIndex/OrdinalIgnoreCase，然後取代配對或 Add。

Unit：不傳回值，單獨呼叫。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GListSet`.

清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。


## 範例

### GListSet — 1

```vb
# GListSet — 1
#
# 在暫存清單中儲存具名值，例如拾取規則的 graphic 或處理計數。
#
# Unit：不傳回值，單獨呼叫。

SUB Main()
    # bandage/gold 為規則名稱，數字是 graphic。BANDAGE 取代第一項，不會增加第三項。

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

- bandage/gold 為規則名稱，數字是 graphic。BANDAGE 取代第一項，不會增加第三項。

### GListSet — 2

```vb
# GListSet — 2
#
# 在暫存清單中儲存具名值，例如拾取規則的 graphic 或處理計數。
#
# Unit：不傳回值，單獨呼叫。

SUB Main()
    # processed 從 0 經三次迴圈增至 3，沒有移動物品。

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**參數與執行說明:**

- processed 從 0 經三次迴圈增至 3，沒有移動物品。

### GListSet — 3

```vb
# GListSet — 3
#
# 在暫存清單中儲存具名值，例如拾取規則的 graphic 或處理計數。
#
# Unit：不傳回值，單獨呼叫。

SUB Main()
    # mode 是字串，limit 是數字 2；條件選擇分支，次數限制為兩次。

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**參數與執行說明:**

- mode 是字串，limit 是數字 2；條件選擇分支，次數限制為兩次。

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
