# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

第一次讀取或標記注意到的死亡。

## 完整語法

```text
UO.TicksDead() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer - UO.Timer 從 runtime 開始的十分之一秒內，最初是 0。不是死亡人數，也不是死亡持續時間。

## 行為

- 每次呼叫時，若 bridge.Dead()!=0 和 ticksDead==0，則儲存 Timer()。否則返回前一個 ticksDead。復活後，該欄位不會透過此方法重置。
- 這是觀察到的死亡時第一次 TicksDead 呼叫的時間戳，而不是伺服器事件的確切時間。在前十分之一秒內，0 的值可以被重置。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TicksDead

第一次讀取或標記注意到的死亡。

每次呼叫時，若 bridge.Dead()!=0 和 ticksDead==0，則儲存 Timer()。否則返回前一個 ticksDead。復活後，該欄位不會透過此方法重置。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TicksDead`.

#### 2. Timer

每次呼叫時，若 bridge.Dead()!=0 和 ticksDead==0，則儲存 Timer()。否則返回前一個 ticksDead。復活後，該欄位不會透過此方法重置。

Integer - UO.Timer 從 runtime 開始的十分之一秒內，最初是 0。不是死亡人數，也不是死亡持續時間。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Timer`.

這是觀察到的死亡時第一次 TicksDead 呼叫的時間戳，而不是伺服器事件的確切時間。在前十分之一秒內，0 的值可以被重置。


## 範例

### 直接來電

```vb
# 直接來電
#
# 第一次讀取或標記注意到的死亡。
#
# Integer - UO.Timer 從 runtime 開始的十分之一秒內，最初是 0。不是死亡人數，也不是
# 死亡持續時間。

Sub Main()
    # 第一次讀取或標記注意到的死亡。

    # 第一次讀取或標記注意到的死亡。
    UO.Print(UO.TicksDead())
End Sub
```

**參數與執行說明:**

- 第一次讀取或標記注意到的死亡。

### 顯式選項

```vb
# 顯式選項
#
# 第一次讀取或標記注意到的死亡。
#
# Integer - UO.Timer 從 runtime 開始的十分之一秒內，最初是 0。不是死亡人數，也不是
# 死亡持續時間。

Sub Main()
    # 每次呼叫時，若 bridge.Dead()!=0 和 ticksDead==0，則儲存 Timer()。否則返回
    # 前ticksDead。復活後，該欄位不會透過此方法重置。

    # 每次呼叫時，若 bridge.Dead()!=0 和 ticksDead==0，則儲存 Timer()。否則返回前一個 ticksDead。復活後，該欄位不會透過此方法重置。
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**參數與執行說明:**

- 每次呼叫時，若 bridge.Dead()!=0 和 ticksDead==0，則儲存 Timer()。否則返回前一個 ticksDead。復活後，該欄位不會透過此方法重置。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 第一次讀取或標記注意到的死亡。
#
# Integer - UO.Timer 從 runtime 開始的十分之一秒內，最初是 0。不是死亡人數，也不是
# 死亡持續時間。

Sub Main()
    # 這是觀察到的死亡時第一次呼叫TicksDead的標記，不是伺服器的確切時間
    # 事件。在前十分之一秒內，0 的值可以被重置。

    # 這是觀察到的死亡時第一次 TicksDead 呼叫的時間戳，而不是伺服器事件的確切時間。在前十分之一秒內，0 的值可以被重置。
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**參數與執行說明:**

- 這是觀察到的死亡時第一次 TicksDead 呼叫的時間戳，而不是伺服器事件的確切時間。在前十分之一秒內，0 的值可以被重置。

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
