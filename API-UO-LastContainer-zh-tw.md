# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最後一個容器的 serial。

## 完整語法

```text
UO.LastContainer() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是 graphic/type；非零的 ID 可能不再存在於世界上。

## 行為

- 現場來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取最後一個容器的 serial。

現場來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

現場來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。

Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是 graphic/type；非零的 ID 可能不再存在於世界上。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLastContainer`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取最後一個容器的 serial。
#
# Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是
# graphic/type；非零的 ID 可能不再存在於世界上。

Sub Main()
    # 讀取最後一個容器的 serial。

    # 讀取最後一個容器的 serial。
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**參數與執行說明:**

- 讀取最後一個容器的 serial。

### 顯式選項

```vb
# 顯式選項
#
# 讀取最後一個容器的 serial。
#
# Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是
# graphic/type；非零的 ID 可能不再存在於世界上。

Sub Main()
    # 現場來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。

    # 現場來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**參數與執行說明:**

- 現場來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取最後一個容器的 serial。
#
# Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是
# graphic/type；非零的 ID 可能不再存在於世界上。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
