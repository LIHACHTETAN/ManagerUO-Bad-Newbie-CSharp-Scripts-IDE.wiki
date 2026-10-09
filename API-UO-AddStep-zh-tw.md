# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將傳遞的值加入BASIC runtime狀態的legacy列表`AddStep`中。在目前的實作中，呼叫不會移動角色或改變方向。

## 完整語法

```text
UO.AddStep(directions:Any) -> Unit
```

## 參數

- `directions` — runtime 轉換為文字並新增至 compatibility 清單 `AddStep` 的值。方向本身是不可解釋的。

## 傳回值

`Unit`。該呼叫不傳回值，也不確認移動。

## 行為

- 每次呼叫都會將參數的字串表示形式加入到目前狀態 runtime 的清單 `AddStep` 中。此legacy條目不發送運動命令，且在目前實作中沒有公共getter。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將傳遞的值加入BASIC runtime狀態的legacy列表`AddStep`中。在目前的實作中，呼叫不會移動角色或改變方向。每次呼叫都會將參數的字串表示形式加入到目前狀態 runtime 的清單 `AddStep` 中。此legacy條目不發送運動命令，且在目前實作中沒有公共getter。

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令結果：`Unit`。該呼叫不傳回值，也不確認移動。


## 範例

### 將值寫入legacy清單；角色不動。

```vb
# 將值寫入legacy清單；角色不動。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddStep`中。在目前的實作中，呼叫不會移動角色或改變方向。
#
# `Unit`。該呼叫不傳回值，也不確認移動。

SUB Main()
    # 將值寫入legacy清單；角色不動。

    # 將值寫入legacy清單；角色不動。
    UO.AddStep(2)
END SUB
```

**參數與執行說明:**

- 將值寫入legacy清單；角色不動。

### 傳遞文字值：它儲存為記錄而不是作為指令執行。

```vb
# 傳遞文字值：它儲存為記錄而不是作為指令執行。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddStep`中。在目前的實作中，呼叫不會移動角色或改變方向。
#
# `Unit`。該呼叫不傳回值，也不確認移動。

SUB Main()
    # 傳遞文字值：它儲存為記錄而不是作為指令執行。

    # 傳遞文字值：它儲存為記錄而不是作為指令執行。
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**參數與執行說明:**

- 傳遞文字值：它儲存為記錄而不是作為指令執行。

### 每次呼叫都會為目前 runtime 的 AddStep 新增一個單獨的條目。

```vb
# 每次呼叫都會為目前 runtime 的 AddStep 新增一個單獨的條目。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddStep`中。在目前的實作中，呼叫不會移動角色或改變方向。
#
# `Unit`。該呼叫不傳回值，也不確認移動。

SUB Main()
    # 每次呼叫都會為目前 runtime 的 AddStep 新增一個單獨的條目。

    # 每次呼叫都會為目前 runtime 的 AddStep 新增一個單獨的條目。
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**參數與執行說明:**

- 每次呼叫都會為目前 runtime 的 AddStep 新增一個單獨的條目。

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
