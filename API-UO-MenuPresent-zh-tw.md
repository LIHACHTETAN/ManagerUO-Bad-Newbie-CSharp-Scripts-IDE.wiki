# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

MenuPresent直接呼叫WaitingMenu。

## 完整語法

```text
UO.MenuPresent() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer Boolean：1 - 是 server menu、0 - 否。

## 行為

- MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的 hooks。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

MenuPresent直接呼叫WaitingMenu。

MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的 hooks。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的 hooks。

Integer Boolean：1 - 是 server menu、0 - 否。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MenuPresent`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# MenuPresent直接呼叫WaitingMenu。
#
# Integer Boolean：1 - 是 server menu、0 - 否。

Sub Main()
    # MenuPresent直接呼叫WaitingMenu。

    # MenuPresent直接呼叫WaitingMenu。
    UO.Print(UO.MenuPresent())
End Sub
```

**參數與執行說明:**

- MenuPresent直接呼叫WaitingMenu。

### 顯式選項

```vb
# 顯式選項
#
# MenuPresent直接呼叫WaitingMenu。
#
# Integer Boolean：1 - 是 server menu、0 - 否。

Sub Main()
    # MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或
    # 註冊為hooks。

    # MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的 hooks。
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**參數與執行說明:**

- MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的 hooks。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# MenuPresent直接呼叫WaitingMenu。
#
# Integer Boolean：1 - 是 server menu、0 - 否。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
