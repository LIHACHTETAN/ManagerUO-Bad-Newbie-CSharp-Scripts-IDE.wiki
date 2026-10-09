# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取 _world.ServerMenus.Snapshot().Length != 0。

## 完整語法

```text
UO.WaitingMenu() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer Boolean：1 - ServerMenus 至少有一個菜單，0 沒有。這是有一個選單，而不是等待腳本。

## 行為

- 讀取 _world.ServerMenus.Snapshot().Length != 0。 Legacy server menus 與常用伺服器 gumps 和上下文選單分開。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitingMenu

讀取 _world.ServerMenus.Snapshot().Length != 0。

讀取 _world.ServerMenus.Snapshot().Length != 0。 Legacy server menus 與常用伺服器 gumps 和上下文選單分開。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitingMenu`.

#### 2. WaitingMenu

讀取 _world.ServerMenus.Snapshot().Length != 0。 Legacy server menus 與常用伺服器 gumps 和上下文選單分開。

Integer Boolean：1 - ServerMenus 至少有一個菜單，0 沒有。這是有一個選單，而不是等待腳本。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitingMenu`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取 _world.ServerMenus.Snapshot().Length != 0。
#
# Integer Boolean：1 - ServerMenus 至少有一個菜單，0 沒有。這是菜單的存在，而不是
# 等待劇本。

Sub Main()
    # 讀取 _world.ServerMenus.Snapshot().Length != 0。

    # 讀取 _world.ServerMenus.Snapshot().Length != 0。
    UO.Print(UO.WaitingMenu())
End Sub
```

**參數與執行說明:**

- 讀取 _world.ServerMenus.Snapshot().Length != 0。

### 顯式選項

```vb
# 顯式選項
#
# 讀取 _world.ServerMenus.Snapshot().Length != 0。
#
# Integer Boolean：1 - ServerMenus 至少有一個菜單，0 沒有。這是菜單的存在，而不是
# 等待劇本。

Sub Main()
    # 讀取 _world.ServerMenus.Snapshot().Length != 0。 Legacy server menus 與通常的分開
    # 伺服器 gumps 和上下文選單。

    # 讀取 _world.ServerMenus.Snapshot().Length != 0。 Legacy server menus 與常用伺服器 gumps 和上下文選單分開。
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**參數與執行說明:**

- 讀取 _world.ServerMenus.Snapshot().Length != 0。 Legacy server menus 與常用伺服器 gumps 和上下文選單分開。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取 _world.ServerMenus.Snapshot().Length != 0。
#
# Integer Boolean：1 - ServerMenus 至少有一個菜單，0 沒有。這是菜單的存在，而不是
# 等待劇本。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
