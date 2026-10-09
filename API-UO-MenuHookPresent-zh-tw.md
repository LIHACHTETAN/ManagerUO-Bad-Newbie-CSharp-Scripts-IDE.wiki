# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取已註冊的 menu hooks 的存在。

## 完整語法

```text
UO.MenuHookPresent() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer Boolean：1 - _manager.HasMenuHooks、0 - hooks 號選單本身可能仍然遺失。

## 行為

- 讀取已註冊的 menu hooks 的存在。不等待選單，不檢查伺服器 gump 是否存在，也不消耗 hook。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取已註冊的 menu hooks 的存在。

讀取已註冊的 menu hooks 的存在。不等待選單，不檢查伺服器 gump 是否存在，也不消耗 hook。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

讀取已註冊的 menu hooks 的存在。不等待選單，不檢查伺服器 gump 是否存在，也不消耗 hook。

Integer Boolean：1 - _manager.HasMenuHooks、0 - hooks 號選單本身可能仍然遺失。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MenuHookPresent`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取已註冊的 menu hooks 的存在。
#
# Integer Boolean：1 - _manager.HasMenuHooks、0 - hooks 號選單本身可能仍然遺失。

Sub Main()
    # 讀取已註冊的 menu hooks 的存在。

    # 讀取已註冊的 menu hooks 的存在。
    UO.Print(UO.MenuHookPresent())
End Sub
```

**參數與執行說明:**

- 讀取已註冊的 menu hooks 的存在。

### 顯式選項

```vb
# 顯式選項
#
# 讀取已註冊的 menu hooks 的存在。
#
# Integer Boolean：1 - _manager.HasMenuHooks、0 - hooks 號選單本身可能仍然遺失。

Sub Main()
    # 讀取已註冊的 menu hooks 的存在。不等待選單，不檢查伺服器可用性
    # gump 且不消耗hook。

    # 讀取已註冊的 menu hooks 的存在。不等待選單，不檢查伺服器 gump 是否存在，也不消耗 hook。
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**參數與執行說明:**

- 讀取已註冊的 menu hooks 的存在。不等待選單，不檢查伺服器 gump 是否存在，也不消耗 hook。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取已註冊的 menu hooks 的存在。
#
# Integer Boolean：1 - _manager.HasMenuHooks、0 - hooks 號選單本身可能仍然遺失。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
