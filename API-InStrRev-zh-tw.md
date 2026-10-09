# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找文字最後一次出現的位置，方便分開路徑與檔名、副檔名或類別的最後部分。

## 完整語法

```text
InStrRev(value:String, search:String) -> Integer
```

## 參數

- `value` — 輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。
- `search` — 要找的子字串，可為 ""。若要忽略大小寫，可先對兩字串使用 LCase；這不是函式的模式。

## 傳回值

Integer：最後符合位置，從 1 起；不存在為 0。空搜尋傳回 Len(value)+1，空文字也傳回 1。僅兩參數，沒有獨立起始位置。請檢查 result > 0，不要比較是否等於 True。

## 行為

- 本機文字處理，不傳封包或執行遊戲動作，也不修改輸入。位置和長度按 UTF-16 單位計算；emoji 可能占兩個單位，不等於 UTF-8 位元組或可見字元數。搜尋區分大小寫且精確比對，沒有額外比較或正規表示式參數。
- [InStr](API-InStr-zh-tw) · [InStrRev](API-InStrRev-zh-tw) · [mid](API-mid-zh-tw)

### 內部函式：從呼叫到結果

本機文字處理，不傳封包或執行遊戲動作，也不修改輸入。位置和長度按 UTF-16 單位計算；emoji 可能占兩個單位，不等於 UTF-8 位元組或可見字元數。搜尋區分大小寫且精確比對，沒有額外比較或正規表示式參數。

#### 1. BasicInStrRev

輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。 要找的子字串，可為 ""。若要忽略大小寫，可先對兩字串使用 LCase；這不是函式的模式。

Integer：最後符合位置，從 1 起；不存在為 0。空搜尋傳回 Len(value)+1，空文字也傳回 1。僅兩參數，沒有獨立起始位置。請檢查 result > 0，不要比較是否等於 True。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `BasicInStrRev`.




## 範例

### InStrRev — 1

```vb
# InStrRev — 1
#
# 尋找文字最後一次出現的位置，方便分開路徑與檔名、副檔名或類別的最後部分。
#
# Integer：最後符合位置，從 1 起；不存在為 0。空搜尋傳回 Len(value)+1，空文字也傳回 1。僅兩參數，沒有獨立起始位置。請檢查 result > 0，不要比較是否等於
# True。

SUB Main()
    # FileName 收到 "Scripts/harvest.sc"，比較最後 / 和反斜線 Chr(92) 的位置，取較後者之後的文字：harvest.sc。無分隔符則全取，結尾分隔符則為
    # ""。不開啟檔案。

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**參數與執行說明:**

- FileName 收到 "Scripts/harvest.sc"，比較最後 / 和反斜線 Chr(92) 的位置，取較後者之後的文字：harvest.sc。無分隔符則全取，結尾分隔符則為 ""。不開啟檔案。

### InStrRev — 2

```vb
# InStrRev — 2
#
# 尋找文字最後一次出現的位置，方便分開路徑與檔名、副檔名或類別的最後部分。
#
# Integer：最後符合位置，從 1 起；不存在為 0。空搜尋傳回 Len(value)+1，空文字也傳回 1。僅兩參數，沒有獨立起始位置。請檢查 result > 0，不要比較是否等於
# True。

SUB Main()
    # FileStem 僅收到檔名 "harvest.logs.sc"，不含路徑。最後的點分開副檔名，結果 harvest.logs。無點保留原名；唯一的點在開頭時主檔名為空。不重新命名檔案。

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**參數與執行說明:**

- FileStem 僅收到檔名 "harvest.logs.sc"，不含路徑。最後的點分開副檔名，結果 harvest.logs。無點保留原名；唯一的點在開頭時主檔名為空。不重新命名檔案。

### InStrRev — 3

```vb
# InStrRev — 3
#
# 尋找文字最後一次出現的位置，方便分開路徑與檔名、副檔名或類別的最後部分。
#
# Integer：最後符合位置，從 1 起；不存在為 0。空搜尋傳回 Len(value)+1，空文字也傳回 1。僅兩參數，沒有獨立起始位置。請檢查 result > 0，不要比較是否等於
# True。

SUB Main()
    # ParentCategory 收到 "craft/mining/logs"。最後 / 位於 13，Left(text,p-1) 傳回 craft/mining。無 / 時傳回
    # ""。不修改群組。

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**參數與執行說明:**

- ParentCategory 收到 "craft/mining/logs"。最後 / 位於 13，Left(text,p-1) 傳回 craft/mining。無 / 時傳回 ""。不修改群組。

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
