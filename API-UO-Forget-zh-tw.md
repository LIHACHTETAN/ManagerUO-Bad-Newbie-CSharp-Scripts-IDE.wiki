# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

如果沒有訊息，則從 runtime Objects 中刪除儲存的名稱。

## 完整語法

```text
UO.Forget(name:Any) -> Unit
```

## 參數

- `name` — 轉換為 String 的記錄名稱。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 該線程調用state.Objects.Remove。與 DeleteObject 不同，此表格不會列印確認資訊或報告缺失的姓名。遊戲世界物件不會被刪除。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

如果沒有訊息，則從 runtime Objects 中刪除儲存的名稱。 `Objects` 的狀態被讀取或改變。該線程調用state.Objects.Remove。與 DeleteObject 不同，此表格不會列印確認資訊或報告缺失的姓名。遊戲世界物件不會被刪除。

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 刪除臨時名稱

```vb
# 刪除臨時名稱
#
# 如果沒有訊息，則從 runtime Objects 中刪除儲存的名稱。
#
# Unit - 沒有回傳值。

SUB Main()
    # 僅刪除與 serial 的名稱關聯。

    # 僅刪除與 serial 的名稱關聯。
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**參數與執行說明:**

- 僅刪除與 serial 的名稱關聯。

### 缺少名字

```vb
# 缺少名字
#
# 如果沒有訊息，則從 runtime Objects 中刪除儲存的名稱。
#
# Unit - 沒有回傳值。

SUB Main()
    # 允許缺少名稱而不顯示訊息。

    # 允許缺少名稱而不顯示訊息。
    UO.Forget('missing-example-name')
END SUB
```

**參數與執行說明:**

- 允許缺少名稱而不顯示訊息。

### 變數的名稱

```vb
# 變數的名稱
#
# 如果沒有訊息，則從 runtime Objects 中刪除儲存的名稱。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除適用於確切的行 name。

    # 刪除適用於確切的行 name。
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**參數與執行說明:**

- 刪除適用於確切的行 name。

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
