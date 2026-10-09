# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查記錄器 SetRec 為 UseRec 儲存的一項操作。

## 完整語法

```text
remain() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer Boolean：1 - 儲存的動作字串非空，0 - 沒有記錄。這不是隊列計數器、剩餘播放次數或時間。呼叫UseRec不消耗記錄：呼叫remain後，仍保留1。

## 行為

- SetRec 清除先前的條目並啟用下一個支援的 legacy 命令的捕獲。一次捕獲後，錄音將被停用；操作的名稱和類型參數將被保留。
- remain 只讀取一筆記錄的存在。目錄中沒有單獨的名稱UO.Remain：呼叫remain()。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Remain

檢查記錄器 SetRec 為 UseRec 儲存的一項操作。 SetRec 清除先前的條目並啟用下一個支援的 legacy 命令的捕獲。一次捕獲後，錄音將被停用；操作的名稱和類型參數將被保留。 remain 只讀取一筆記錄的存在。目錄中沒有單獨的名稱UO.Remain：呼叫remain()。

```csharp
public int Remain() => UO.RecordedActionRemain();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Remain`.

外部指令的結果：Integer Boolean：1 - 儲存的操作行不為空，0 - 沒有記錄。這不是隊列計數器、剩餘播放次數或時間。呼叫UseRec不消耗記錄：呼叫remain後，仍保留1。


## 範例

### 查看空房狀況

```vb
# 查看空房狀況
#
# 檢查記錄器 SetRec 為 UseRec 儲存的一項操作。
#
# Integer Boolean：1 - 儲存的動作字串非空，0 - 沒有記錄。這不是隊列計數器、剩餘播放次數或時間。呼叫UseRec不消耗記錄：呼叫remain後，仍保留1。

SUB Main()
    # 沒有爭論；檢查該 runtime 的已儲存動作。
    # 1 表示非空記錄，0 表示不存在。

    # 沒有爭論；檢查該 runtime 的已儲存動作。
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**參數與執行說明:**

- 沒有爭論；檢查該 runtime 的已儲存動作。
- 1 表示非空記錄，0 表示不存在。

### 記錄並重複本地物件名稱設置

```vb
# 記錄並重複本地物件名稱設置
#
# 檢查記錄器 SetRec 為 UseRec 儲存的一項操作。
#
# Integer Boolean：1 - 儲存的動作字串非空，0 - 沒有記錄。這不是隊列計數器、剩餘播放次數或時間。呼叫UseRec不消耗記錄：呼叫remain後，仍保留1。

SUB Main()
    # SetRec 先清除舊的動作。下一個 SetDefault 以名稱 saved_bag 和參數 backpack 儲存。
    # UseRec 重複儲存的 SetDefault。錄音仍然可用；這不是物件的轉移。

    # SetRec 先清除舊的動作。下一個 SetDefault 以名稱 saved_bag 和參數 backpack 儲存。
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**參數與執行說明:**

- SetRec 先清除舊的動作。下一個 SetDefault 以名稱 saved_bag 和參數 backpack 儲存。
- UseRec 重複儲存的 SetDefault。錄音仍然可用；這不是物件的轉移。

### 捕獲前重置記錄並檢查狀態

```vb
# 捕獲前重置記錄並檢查狀態
#
# 檢查記錄器 SetRec 為 UseRec 儲存的一項操作。
#
# Integer Boolean：1 - 儲存的動作字串非空，0 - 沒有記錄。這不是隊列計數器、剩餘播放次數或時間。呼叫UseRec不消耗記錄：呼叫remain後，仍保留1。

SUB Main()
    # 緊接著 SetRec 後，輸入行為空。
    # available 接收 0。記錄器保持開啟狀態，直到下一個相容的 legacy 指令；讀取remain本身並不會寫入任何內容。

    # 緊接著 SetRec 後，輸入行為空。
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**參數與執行說明:**

- 緊接著 SetRec 後，輸入行為空。
- available 接收 0。記錄器保持開啟狀態，直到下一個相容的 legacy 指令；讀取remain本身並不會寫入任何內容。

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
