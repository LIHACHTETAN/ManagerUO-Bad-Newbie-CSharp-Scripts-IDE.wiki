# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。

## 完整語法

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## 參數

- `name` — 物件在 runtime 中可用的非空名稱。
- `objectRawId` — serial 或已儲存的物件名稱。單參數重載不接受此參數，而是請求選擇一個物件。

## 傳回值

`Unit`。透過按名稱讀取物件來檢查已儲存的綁定；此呼叫不會傳回 serial。

## 行為

- 給定兩個參數，runtime 解析 `objectRawId` 並將 serial 儲存在 `name` 下。透過一個參數，客戶端請求物件選擇：選擇項目或 mobile，但不選擇地圖單元格。選擇前，先刪除先前的同名綁定；取消/遺失遊標不會恢復它。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. AddObject

儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。給定兩個參數，runtime 解析 `objectRawId` 並將 serial 儲存在 `name` 下。透過一個參數，客戶端請求物件選擇：選擇項目或 mobile，但不選擇地圖單元格。選擇前，先刪除先前的同名綁定；取消/遺失遊標不會恢復它。

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `AddObject`.

#### 2. AddObject

`AddObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Set`。

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `AddObject`.

#### 3. AddObject

`AddObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`AddObject`。

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `AddObject`.

#### 4. AddObject

`AddObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `Objects` 的狀態被讀取或改變。

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AddObject`.

外部指令結果：`Unit`。透過按名稱讀取物件來檢查已儲存的綁定；此呼叫不會傳回 serial。


## 範例

### 將已知項目的 serial 保存在方便的名稱下。

```vb
# 將已知項目的 serial 保存在方便的名稱下。
#
# 儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。
#
# `Unit`。透過按名稱讀取物件來檢查已儲存的綁定；此呼叫不會傳回 serial。

SUB Main()
    # 將已知項目的 serial 保存在方便的名稱下。

    # 將已知項目的 serial 保存在方便的名稱下。
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**參數與執行說明:**

- 將已知項目的 serial 保存在方便的名稱下。

### 請求用遊標選擇一個項目或mobile，並將其命名為target。

```vb
# 請求用遊標選擇一個項目或mobile，並將其命名為target。
#
# 儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。
#
# `Unit`。透過按名稱讀取物件來檢查已儲存的綁定；此呼叫不會傳回 serial。

SUB Main()
    # 請求用遊標選擇一個項目或mobile，並將其命名為target。

    # 請求用遊標選擇一個項目或mobile，並將其命名為target。
    UO.AddObject('target')
END SUB
```

**參數與執行說明:**

- 請求用遊標選擇一個項目或mobile，並將其命名為target。

### 再次儲存名稱會將綁定替換為新的 serial。

```vb
# 再次儲存名稱會將綁定替換為新的 serial。
#
# 儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。
#
# `Unit`。透過按名稱讀取物件來檢查已儲存的綁定；此呼叫不會傳回 serial。

SUB Main()
    # 再次儲存名稱會將綁定替換為新的 serial。

    # 再次儲存名稱會將綁定替換為新的 serial。
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**參數與執行說明:**

- 再次儲存名稱會將綁定替換為新的 serial。

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
