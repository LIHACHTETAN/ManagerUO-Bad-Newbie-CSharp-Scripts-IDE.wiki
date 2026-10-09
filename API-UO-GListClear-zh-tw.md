# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

開始新一批處理前清空整個暫存清單。

## 完整語法

```text
UO.GListClear() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit：不傳回值；之後 Size 為 0。

## 行為

- 清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。
- 新名稱附加至尾端；同名鍵會在原位置更新值及大小寫。讀取不會刪除。遍歷需要固定索引時，不要中途清空或加入項目。
- 本機操作，不傳送封包、不搜尋物品、不等待。Set/Get 逐一查找名稱；大型集合宜使用 Dictionary。本系列沒有單鍵刪除命令，Clear 刪除全部。

### 內部函式：從呼叫到結果

開始新一批處理前清空整個暫存清單。

#### 1. GListClear

GListClear 呼叫私有 globalList 的 Clear。

Unit：不傳回值；之後 Size 為 0。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `GListClear`.

清單屬於單一 runtime 執行個體。不同腳本執行各有清單。這些命令不寫入檔案，也不屬於設定檔的儲存狀態；新的 runtime 從空清單開始。GList 與 VAR/Dim、UO.SetGlobal 不同。


## 範例

### GListClear — 1

```vb
# GListClear — 1
#
# 開始新一批處理前清空整個暫存清單。
#
# Unit：不傳回值；之後 Size 為 0。

SUB Main()
    # Clear 清除兩條規則，Size 確認為空；遊戲物品不變。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**參數與執行說明:**

- Clear 清除兩條規則，Size 確認為空；遊戲物品不變。

### GListClear — 2

```vb
# GListClear — 2
#
# 開始新一批處理前清空整個暫存清單。
#
# Unit：不傳回值；之後 Size 為 0。

SUB Main()
    # 清空後僅加入 ore，graphic 為 0x19B9。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- 清空後僅加入 ore，graphic 為 0x19B9。

### GListClear — 3

```vb
# GListClear — 3
#
# 開始新一批處理前清空整個暫存清單。
#
# Unit：不傳回值；之後 Size 為 0。

SUB Main()
    # 先複製至 retained 的整數仍可使用，清單本身已有 0 項。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**參數與執行說明:**

- 先複製至 retained 的整數仍可使用，清單本身已有 0 項。

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
