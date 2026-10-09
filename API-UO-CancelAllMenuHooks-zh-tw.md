# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除所有已註冊的自動 hooks 舊客戶端伺服器選單。

## 完整語法

```text
UO.CancelAllMenuHooks() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 致電 ClearMenuHooks 經理。刪除一次性和持久選擇規則，包括 AutoMenu 和 WaitMenu。此指令不會關閉已經開啟的選單； CloseMenu 用於此目的。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除所有已註冊的自動 hooks 舊客戶端伺服器選單。此階段稱為`ClearMenuHooks`。致電 ClearMenuHooks 經理。刪除一次性和持久選擇規則，包括 AutoMenu 和 WaitMenu。此指令不會關閉已經開啟的選單； CloseMenu 用於此目的。

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

`ClearMenuHooks` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearMenuHooks`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 刪除所有hooks

```vb
# 刪除所有hooks
#
# 刪除所有已註冊的自動 hooks 舊客戶端伺服器選單。
#
# Unit - 沒有回傳值。

SUB Main()
    # 此刪除適用於整個客戶端集 menu hooks。

    # 此刪除適用於整個客戶端集 menu hooks。
    UO.CancelAllMenuHooks()
END SUB
```

**參數與執行說明:**

- 此刪除適用於整個客戶端集 menu hooks。

### 限制動作 AutoMenu

```vb
# 限制動作 AutoMenu
#
# 刪除所有已註冊的自動 hooks 舊客戶端伺服器選單。
#
# Unit - 沒有回傳值。

SUB Main()
    # Hook 立即刪除；不再自動選擇未來符合的選單。

    # Hook 立即刪除；不再自動選擇未來符合的選單。
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**參數與執行說明:**

- Hook 立即刪除；不再自動選擇未來符合的選單。

### 停止自動選擇並關閉選單

```vb
# 停止自動選擇並關閉選單
#
# 刪除所有已註冊的自動 hooks 舊客戶端伺服器選單。
#
# Unit - 沒有回傳值。

SUB Main()
    # 第一條指令刪除hooks；第二個單獨取消開啟舊選單。

    # 第一條指令刪除hooks；第二個單獨取消開啟舊選單。
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**參數與執行說明:**

- 第一條指令刪除hooks；第二個單獨取消開啟舊選單。

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
