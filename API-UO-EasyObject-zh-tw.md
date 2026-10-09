# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

儲存物件名稱，無需互動式查詢 target。

## 完整語法

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## 參數

- `name` — 記錄名稱為 runtime Objects，轉換為 String。
- `object` — 可選serial/連結。如果沒有它，則儲存 GetLastObject。

## 傳回值

Unit - 沒有回傳值。

## 行為

- State.Objects.Set 替換名稱條目。單參數形式使用最後使用的物件而不是 LastTarget。該分支不會單獨檢查世界上物件的存在。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

儲存物件名稱，無需互動式查詢 target。此階段稱為`GetLastObject`。 `Objects` 的狀態被讀取或改變。 State.Objects.Set 替換名稱條目。單參數形式使用最後使用的物件而不是 LastTarget。該分支不會單獨檢查世界上物件的存在。

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

`GetLastObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLastObject`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 儲存最後一個對象

```vb
# 儲存最後一個對象
#
# 儲存物件名稱，無需互動式查詢 target。
#
# Unit - 沒有回傳值。

SUB Main()
    # 該名稱賦予目前的 LastObject。

    # 該名稱賦予目前的 LastObject。
    UO.EasyObject('last-used')
END SUB
```

**參數與執行說明:**

- 該名稱賦予目前的 LastObject。

### 拯救自己

```vb
# 拯救自己
#
# 儲存物件名稱，無需互動式查詢 target。
#
# Unit - 沒有回傳值。

SUB Main()
    # 兩個參數的形式保留了傳遞的 serial。

    # 兩個參數的形式保留了傳遞的 serial。
    UO.EasyObject('me',UO.Self())
END SUB
```

**參數與執行說明:**

- 兩個參數的形式保留了傳遞的 serial。

### 刪除臨時條目

```vb
# 刪除臨時條目
#
# 儲存物件名稱，無需互動式查詢 target。
#
# Unit - 沒有回傳值。

SUB Main()
    # Forget 僅刪除已儲存的名稱關聯。

    # Forget 僅刪除已儲存的名稱關聯。
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**參數與執行說明:**

- Forget 僅刪除已儲存的名稱關聯。

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
