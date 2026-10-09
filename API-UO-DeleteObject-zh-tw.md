# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從 runtime 表中刪除儲存的物件名稱。

## 完整語法

```text
UO.DeleteObject(name:String) -> Unit
```

## 參數

- `name` — 表Objects中的String名稱；僅刪除此條目。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 當找到名稱時，刪除該條目並列印確認訊息；如果名稱遺失，則列印訊息 not found。伺服器物件及其內容不會被刪除。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. DeleteObject

從 runtime 表中刪除儲存的物件名稱。此階段呼叫`TryGet`、`Remove`。當找到名稱時，刪除該條目並列印確認訊息；如果名稱遺失，則列印訊息 not found。伺服器物件及其內容不會被刪除。

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `DeleteObject`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 刪除已建立的名稱

```vb
# 刪除已建立的名稱
#
# 從 runtime 表中刪除儲存的物件名稱。
#
# Unit - 沒有回傳值。

SUB Main()
    # 僅刪除角色的 temporary 和 serial 之間的連接。

    # 僅刪除角色的 temporary 和 serial 之間的連接。
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**參數與執行說明:**

- 僅刪除角色的 temporary 和 serial 之間的連接。

### 缺少名字

```vb
# 缺少名字
#
# 從 runtime 表中刪除儲存的物件名稱。
#
# Unit - 沒有回傳值。

SUB Main()
    # 缺少名稱會導致出現診斷訊息。

    # 缺少名稱會導致出現診斷訊息。
    UO.DeleteObject('missing-example-name')
END SUB
```

**參數與執行說明:**

- 缺少名稱會導致出現診斷訊息。

### 將名稱儲存在變數中

```vb
# 將名稱儲存在變數中
#
# 從 runtime 表中刪除儲存的物件名稱。
#
# Unit - 沒有回傳值。

SUB Main()
    # String 變數指定要刪除的確切條目。

    # String 變數指定要刪除的確切條目。
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**參數與執行說明:**

- String 變數指定要刪除的確切條目。

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
