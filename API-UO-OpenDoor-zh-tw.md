# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求為角色打開門。

## 完整語法

```text
UO.OpenDoor() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受Serial門；搜尋和開啟規則屬於GameActions/伺服器。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求為角色打開門。

OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受Serial門；搜尋和開啟規則屬於GameActions/伺服器。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受Serial門；搜尋和開啟規則屬於GameActions/伺服器。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `OpenDoor`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求為角色打開門。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求為角色打開門。

    # 請求為角色打開門。
    UO.OpenDoor()
End Sub
```

**參數與執行說明:**

- 請求為角色打開門。

### 顯式選項

```vb
# 顯式選項
#
# 請求為角色打開門。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受Serial門；搜尋和
    # 開放規則屬於GameActions/伺服器。

    # OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受Serial門；搜尋和開啟規則屬於GameActions/伺服器。
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**參數與執行說明:**

- OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受Serial門；搜尋和開啟規則屬於GameActions/伺服器。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求為角色打開門。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
