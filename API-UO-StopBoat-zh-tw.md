# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

要求船停止行駛。

## 完整語法

```text
UO.StopBoat() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- StopBoat 呼叫 BoatMovingManager.MoveRequest，方向為 Player.Direction（或 North，無 Player）且 speed=0。該請求不會返回船隻的伺服器位置。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

要求船停止行駛。

StopBoat 呼叫 BoatMovingManager.MoveRequest，方向為 Player.Direction（或 North，無 Player）且 speed=0。該請求不會返回船隻的伺服器位置。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat 呼叫 BoatMovingManager.MoveRequest，方向為 Player.Direction（或 North，無 Player）且 speed=0。該請求不會返回船隻的伺服器位置。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `StopBoat`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 要求船停止行駛。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 要求船停止行駛。

    # 要求船停止行駛。
    UO.StopBoat()
End Sub
```

**參數與執行說明:**

- 要求船停止行駛。

### 顯式選項

```vb
# 顯式選項
#
# 要求船停止行駛。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # StopBoat 呼叫 BoatMovingManager.MoveRequest，方向為 Player.Direction（或 North，不含方向）
    # Player) 且 speed=0。該請求不會返回船隻的伺服器位置。

    # StopBoat 呼叫 BoatMovingManager.MoveRequest，方向為 Player.Direction（或 North，無 Player）且 speed=0。該請求不會返回船隻的伺服器位置。
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**參數與執行說明:**

- StopBoat 呼叫 BoatMovingManager.MoveRequest，方向為 Player.Direction（或 North，無 Player）且 speed=0。該請求不會返回船隻的伺服器位置。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 要求船停止行駛。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
