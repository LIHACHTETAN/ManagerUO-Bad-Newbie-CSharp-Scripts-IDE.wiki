# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取角色的本機隱形偏移計數器。

## 完整語法

```text
UO.StealthCnt() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer — IsHidden 呼叫之間 max(abs(deltaX),abs(deltaY)) 的累計金額。這不是 stealth 伺服器步驟的保證數量或剩餘限制。

## 行為

- 無Player或Player未隱藏時，重設count=0並儲存目前X/Y（或-1）。隱身時，與先前儲存的X/Y進行比較，增加偏移量並更新座標。
- 計數器在讀取時發生變化。可以跳過通話之間的來回移動；在沒有 X/Y 的情況下更改 Z 不會增加計數器。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. StealthCnt

讀取角色的本機隱形偏移計數器。

Integer — IsHidden 呼叫之間 max(abs(deltaX),abs(deltaY)) 的累計金額。這不是 stealth 伺服器步驟的保證數量或剩餘限制。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `StealthCnt`.

計數器在讀取時發生變化。可以跳過通話之間的來回移動；在沒有 X/Y 的情況下更改 Z 不會增加計數器。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取角色的本機隱形偏移計數器。
#
# Integer — IsHidden 呼叫之間 max(abs(deltaX),abs(deltaY)) 的累計金額。這不是
# 保證伺服器 stealth 步數且沒有剩餘限制。

Sub Main()
    # 讀取角色的本機隱形偏移計數器。

    # 讀取角色的本機隱形偏移計數器。
    UO.Print(UO.StealthCnt())
End Sub
```

**參數與執行說明:**

- 讀取角色的本機隱形偏移計數器。

### 顯式選項

```vb
# 顯式選項
#
# 讀取角色的本機隱形偏移計數器。
#
# Integer — IsHidden 呼叫之間 max(abs(deltaX),abs(deltaY)) 的累計金額。這不是
# 保證伺服器 stealth 步數且沒有剩餘限制。

Sub Main()
    # 無Player或Player未隱藏時，重置count=0並儲存目前X/Y（或-1）。
    # 隱身時，與先前儲存的X/Y進行比較，加入偏移量並更新
    # 座標。

    # 無Player或Player未隱藏時，重設count=0並儲存目前X/Y（或-1）。隱身時，與先前儲存的X/Y進行比較，增加偏移量並更新座標。
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**參數與執行說明:**

- 無Player或Player未隱藏時，重設count=0並儲存目前X/Y（或-1）。隱身時，與先前儲存的X/Y進行比較，增加偏移量並更新座標。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取角色的本機隱形偏移計數器。
#
# Integer — IsHidden 呼叫之間 max(abs(deltaX),abs(deltaY)) 的累計金額。這不是
# 保證伺服器 stealth 步數且沒有剩餘限制。

Sub Main()
    # 計數器在讀取時發生變化。可以跳過通話之間的來回移動；
    # 在沒有 X/Y 的情況下更改 Z 不會增加計數器。

    # 計數器在讀取時發生變化。可以跳過通話之間的來回移動；在沒有 X/Y 的情況下更改 Z 不會增加計數器。
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**參數與執行說明:**

- 計數器在讀取時發生變化。可以跳過通話之間的來回移動；在沒有 X/Y 的情況下更改 Z 不會增加計數器。

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
