# UO.TicksUse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取已儲存的標記TicksUse。

## 完整語法

```text
UO.TicksUse() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer — 從 runtime 開始的十分之一秒內標記 UO.Timer。 0 - 標記尚未設定或事件發生在前十分之一秒內；它不是毫秒或日曆時間。

## 行為

- 返回字段 ticksUse。由UseObject更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。
- UO.Timer() - 標記以十分之一秒為單位計算年齡。不同runtime之間不進行分數比較。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TicksUse

讀取已儲存的標記TicksUse。

返回字段 ticksUse。由UseObject更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TicksUse`.

#### 2. Timer

返回字段 ticksUse。由UseObject更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。

Integer — 從 runtime 開始的十分之一秒內標記 UO.Timer。 0 - 標記尚未設定或事件發生在前十分之一秒內；它不是毫秒或日曆時間。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Timer`.

UO.Timer() - 標記以十分之一秒為單位計算年齡。不同runtime之間不進行分數比較。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取已儲存的標記TicksUse。
#
# Integer — 從 runtime 開始的十分之一秒內標記 UO.Timer。 0 - 尚未標記
# 設定或事件發生在前十分之一秒內；這不是毫秒，也不是日曆
# 時間。

Sub Main()
    # 讀取已儲存的標記TicksUse。

    # 讀取已儲存的標記TicksUse。
    Dim stamp = UO.TicksUse()
    UO.Print(stamp)
End Sub
```

**參數與執行說明:**

- 讀取已儲存的標記TicksUse。

### 顯式選項

```vb
# 顯式選項
#
# 讀取已儲存的標記TicksUse。
#
# Integer — 從 runtime 開始的十分之一秒內標記 UO.Timer。 0 - 尚未標記
# 設定或事件發生在前十分之一秒內；這不是毫秒，也不是日曆
# 時間。

Sub Main()
    # 返回字段 ticksUse。由UseObject更新；它不是對每個人的自動監視
    # 手動/伺服器操作。命令本身不會更改標記。

    # 返回字段 ticksUse。由UseObject更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。
    Dim stamp = UO.TicksUse()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**參數與執行說明:**

- 返回字段 ticksUse。由UseObject更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取已儲存的標記TicksUse。
#
# Integer — 從 runtime 開始的十分之一秒內標記 UO.Timer。 0 - 尚未標記
# 設定或事件發生在前十分之一秒內；這不是毫秒，也不是日曆
# 時間。

Sub Main()
    # UO.Timer() - 標記以十分之一秒為單位計算年齡。不同runtime之間沒有標記
    # 進行比較。

    # UO.Timer() - 標記以十分之一秒為單位計算年齡。不同runtime之間不進行分數比較。
    Dim before = UO.TicksUse()
    UO.Wait(250)
    Dim after = UO.TicksUse()
    UO.Print(before = after)
End Sub
```

**參數與執行說明:**

- UO.Timer() - 標記以十分之一秒為單位計算年齡。不同runtime之間不進行分數比較。

---

[ru](API-UO-TicksUse) · [en](API-UO-TicksUse-en) · [uk](API-UO-TicksUse-uk) · [de](API-UO-TicksUse-de) · [fr](API-UO-TicksUse-fr) · [it](API-UO-TicksUse-it) · [es](API-UO-TicksUse-es) · [zh-tw](API-UO-TicksUse-zh-tw) · [ja](API-UO-TicksUse-ja) · [ko](API-UO-TicksUse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
