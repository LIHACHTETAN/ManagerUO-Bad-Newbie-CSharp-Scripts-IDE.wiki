# UO.LastAttack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最後一個攻擊目標的serial。

## 完整語法

```text
UO.LastAttack() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是 graphic/type；非零的 ID 可能不再存在於世界上。

## 行為

- 現場來源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取最後一個攻擊目標的serial。

Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是 graphic/type；非零的 ID 可能不再存在於世界上。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取最後一個攻擊目標的serial。
#
# Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是
# graphic/type；非零的 ID 可能不再存在於世界上。

Sub Main()
    # 讀取最後一個攻擊目標的serial。

    # 讀取最後一個攻擊目標的serial。
    Dim id = UO.LastAttack()
    UO.Print(Hex(id))
End Sub
```

**參數與執行說明:**

- 讀取最後一個攻擊目標的serial。

### 顯式選項

```vb
# 顯式選項
#
# 讀取最後一個攻擊目標的serial。
#
# Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是
# graphic/type；非零的 ID 可能不再存在於世界上。

Sub Main()
    # 現場來源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。

    # 現場來源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。
    Dim id = UO.LastAttack()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**參數與執行說明:**

- 現場來源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取最後一個攻擊目標的serial。
#
# Integer — 已儲存 serial；0表示未安裝serial。這不是 Boolean 也不是
# graphic/type；非零的 ID 可能不再存在於世界上。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.LastAttack()
    UO.Wait(500)
    Dim after = UO.LastAttack()
    UO.Print(before = after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-LastAttack) · [en](API-UO-LastAttack-en) · [uk](API-UO-LastAttack-uk) · [de](API-UO-LastAttack-de) · [fr](API-UO-LastAttack-fr) · [it](API-UO-LastAttack-it) · [es](API-UO-LastAttack-es) · [zh-tw](API-UO-LastAttack-zh-tw) · [ja](API-UO-LastAttack-ja) · [ko](API-UO-LastAttack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
