# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除所有使用者 static runtime 條目和本機靜態管理器物件。

## 完整語法

```text
UO.ClearUserStatics() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- State.UserStatics 和管理器物件被清除。上傳的地圖檔案和真實伺服器項目不會被刪除。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除所有使用者 static runtime 條目和本機靜態管理器物件。此階段稱為`ClearUserStatics`。 `UserStatics` 的狀態被讀取或改變。 State.UserStatics 和管理器物件被清除。上傳的地圖檔案和真實伺服器項目不會被刪除。

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

`ClearUserStatics` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearUserStatics`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 刪除所有使用者 static runtime 條目和本機靜態管理器物件。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除所有使用者 static runtime 條目和本機靜態管理器物件。

    # 刪除所有使用者 static runtime 條目和本機靜態管理器物件。
    UO.ClearUserStatics()
END SUB
```

**參數與執行說明:**

- 刪除所有使用者 static runtime 條目和本機靜態管理器物件。

### 設定後清除

```vb
# 設定後清除
#
# 刪除所有使用者 static runtime 條目和本機靜態管理器物件。
#
# Unit - 沒有回傳值。

SUB Main()
    # 在目前儲存格上新增本機靜態，然後刪除所有自訂靜態。

    # 在目前儲存格上新增本機靜態，然後刪除所有自訂靜態。
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**參數與執行說明:**

- 在目前儲存格上新增本機靜態，然後刪除所有自訂靜態。

### 重新清洗

```vb
# 重新清洗
#
# 刪除所有使用者 static runtime 條目和本機靜態管理器物件。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
