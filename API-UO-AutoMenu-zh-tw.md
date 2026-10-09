# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

註冊永久 menu hook：當出現具有適當簽署的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。

## 完整語法

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## 參數

- `prompt` — 伺服器菜單標題的子字串。
- `choice` — 選單項目簽署的子字串。

## 傳回值

`Unit`。此呼叫僅記錄 hook，不會報告是否找到選單或是否成功選擇該項目。

## 行為

- 每次更新客戶端時，hook都會尋找尚未關閉的伺服器選單，其標題包含`prompt`。如果找到簽章包含 `choice` 的項目，則用戶端選擇它。 Hook 在選擇後仍保持註冊狀態，因此它將在後續匹配選單中起作用。您可以透過 `UO.CancelMenu()` 刪除 hooks。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

註冊永久 menu hook：當出現具有適當簽署的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。此階段稱為`AddMenuHook`。每次客戶端更新時，hook都會尋找尚未關閉的伺服器選單，其標題包含`prompt`。如果找到簽章包含 `choice` 的項目，則用戶端選擇它。 Hook 在選擇後仍保持註冊狀態，因此它將在後續合適的選單中運作。您可以透過 `UO.CancelMenu()` 刪除 hooks。

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

`AddMenuHook` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`AddMenuHook`。

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AddMenuHook`.

外部指令結果：`Unit`。此呼叫僅記錄 hook，不會報告是否找到選單或是否成功選擇該項目。


## 範例

### 等待標題為 "Choose material" 的選單，然後選擇帶有文字 "Copper" 的項目。

```vb
# 等待標題為 "Choose material" 的選單，然後選擇帶有文字 "Copper" 的項目。
#
# 註冊永久 menu hook：當出現具有適當簽署的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。
#
# `Unit`。此呼叫僅記錄 hook，不會報告是否找到選單或是否成功選擇該項目。

SUB Main()
    # 等待標題為 "Choose material" 的選單，然後選擇帶有文字 "Copper" 的項目。

    # 等待標題為 "Choose material" 的選單，然後選擇帶有文字 "Copper" 的項目。
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**參數與執行說明:**

- 等待標題為 "Choose material" 的選單，然後選擇帶有文字 "Copper" 的項目。

### 子字串的比較不區分大小寫； hook 也適用於後續符合的選單。

```vb
# 子字串的比較不區分大小寫； hook 也適用於後續符合的選單。
#
# 註冊永久 menu hook：當出現具有適當簽署的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。
#
# `Unit`。此呼叫僅記錄 hook，不會報告是否找到選單或是否成功選擇該項目。

SUB Main()
    # 子字串的比較不區分大小寫； hook 也適用於後續符合的選單。

    # 子字串的比較不區分大小寫； hook 也適用於後續符合的選單。
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**參數與執行說明:**

- 子字串的比較不區分大小寫； hook 也適用於後續符合的選單。

### 在此任務期間註冊 hook，然後刪除該客戶端的所有 hooks。

```vb
# 在此任務期間註冊 hook，然後刪除該客戶端的所有 hooks。
#
# 註冊永久 menu hook：當出現具有適當簽署的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。
#
# `Unit`。此呼叫僅記錄 hook，不會報告是否找到選單或是否成功選擇該項目。

SUB Main()
    # 在此任務期間註冊 hook，然後刪除該客戶端的所有 hooks。
    # 在選單出現之前可以執行其他腳本操作。

    # 在此任務期間註冊 hook，然後刪除該客戶端的所有 hooks。
    UO.AutoMenu('Choose material', 'Iron')
    # 在選單出現之前可以執行其他腳本操作。
    UO.CancelMenu()
END SUB
```

**參數與執行說明:**

- 在此任務期間註冊 hook，然後刪除該客戶端的所有 hooks。
- 在選單出現之前可以執行其他腳本操作。

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
