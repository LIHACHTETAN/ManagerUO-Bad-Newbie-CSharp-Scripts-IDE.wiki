# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過查詢請求物件名稱 single-click。

## 完整語法

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `timeout` — 可選Integer，毫秒；預設0。負值不會增加預期。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.ReceiveObjectName 呼叫 Click(id)，然後等待 max(0,timeout) 直到 GetName(id) 為空；暫停不超過 25 ms。一個已經眾所周知的名字立即結束了等待。
- 沒有timeout，則僅執行Click。無回名：單獨讀取GetName；等待的結束可以指示timeout。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ReceiveObjectName

透過查詢請求物件名稱 single-click。

Bridge.ReceiveObjectName 呼叫 Click(id)，然後等待 max(0,timeout) 直到 GetName(id) 為空；暫停不超過 25 ms。一個已經眾所周知的名字立即結束了等待。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName 呼叫 Click(id)，然後等待 max(0,timeout) 直到 GetName(id) 為空；暫停不超過 25 ms。一個已經眾所周知的名字立即結束了等待。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ReceiveObjectName`.

沒有timeout，則僅執行Click。無回名：單獨讀取GetName；等待的結束可以指示timeout。


## 範例

### 直接來電

```vb
# 直接來電
#
# 透過查詢請求物件名稱 single-click。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 透過查詢請求物件名稱 single-click。

    # 透過查詢請求物件名稱 single-click。
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**參數與執行說明:**

- 透過查詢請求物件名稱 single-click。

### 顯式選項

```vb
# 顯式選項
#
# 透過查詢請求物件名稱 single-click。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.ReceiveObjectName 呼叫 Click(id)，然後等到 max(0,timeout) 直到 GetName(id)
    # 空；暫停不超過 25 ms。一個已經眾所周知的名字立即結束了等待。

    # Bridge.ReceiveObjectName 呼叫 Click(id)，然後等待 max(0,timeout) 直到 GetName(id) 為空；暫停不超過 25 ms。一個已經眾所周知的名字立即結束了等待。
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**參數與執行說明:**

- Bridge.ReceiveObjectName 呼叫 Click(id)，然後等待 max(0,timeout) 直到 GetName(id) 為空；暫停不超過 25 ms。一個已經眾所周知的名字立即結束了等待。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 透過查詢請求物件名稱 single-click。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 沒有timeout，則僅執行Click。無回名：單獨讀取GetName；
    # 等待的結束可以指示timeout。

    # 沒有timeout，則僅執行Click。無回名：單獨讀取GetName；等待的結束可以指示timeout。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**參數與執行說明:**

- 沒有timeout，則僅執行Click。無回名：單獨讀取GetName；等待的結束可以指示timeout。

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
