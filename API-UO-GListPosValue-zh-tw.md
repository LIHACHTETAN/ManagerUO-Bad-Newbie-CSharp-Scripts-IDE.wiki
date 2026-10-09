# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

依位置讀取值，例如預先記錄的 graphic。

## 完整語法

```text
UO.GListPosValue(index:Integer) -> Any
```

## 參數

- `index` — Integer，範圍為 0 至 GListSize()-1。不是 serial、graphic 或堆疊數量。

## 傳回值

Any：已儲存的型別值；無效索引傳回 Integer 0。真正的零也有效，需先檢查界限。

## 行為

- 清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。
- 新名稱附加至尾端；同名鍵會在原位置更新值及大小寫。讀取不會刪除。遍歷需要固定索引時，不要中途清空或加入項目。
- 本機操作，不傳送封包、不搜尋物品、不等待。Set/Get 逐一查找名稱；大型集合宜使用 Dictionary。本系列沒有單鍵刪除命令，Clear 刪除全部。

### 內部函式：從呼叫到結果

依位置讀取值，例如預先記錄的 graphic。

#### 1. GListPosValue

GListPosValue 檢查相同界限：Value，否則 InjectionValue.Zero。

Any：已儲存的型別值；無效索引傳回 Integer 0。真正的零也有效，需先檢查界限。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GListPosValue`.

清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。


## 範例

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# 依位置讀取值，例如預先記錄的 graphic。
#
# Any：已儲存的型別值；無效索引傳回 Integer 0。真正的零也有效，需先檢查界限。

SUB Main()
    # 索引 1 選擇第二條規則 gold；先檢查界限。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**參數與執行說明:**

- 索引 1 選擇第二條規則 gold；先檢查界限。

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# 依位置讀取值，例如預先記錄的 graphic。
#
# Any：已儲存的型別值；無效索引傳回 Integer 0。真正的零也有效，需先檢查界限。

SUB Main()
    # 迴圈在規則中找繃帶 graphic，不在遊戲世界搜尋，不傳送請求。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 迴圈在規則中找繃帶 graphic，不在遊戲世界搜尋，不傳送請求。

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# 依位置讀取值，例如預先記錄的 graphic。
#
# Any：已儲存的型別值；無效索引傳回 Integer 0。真正的零也有效，需先檢查界限。

SUB Main()
    # 索引 0 存在，因此零是合法計數，不能將其當作不存在。

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**參數與執行說明:**

- 索引 0 存在，因此零是合法計數，不能將其當作不存在。

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
