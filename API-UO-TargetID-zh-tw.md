# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前目標遊標的ID。

## 完整語法

```text
UO.TargetID() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer是遊標的ID的32位，而不是最後一個物件的serial。如果沒有遊標，則傳回 0。若最高有效位元被置位，則 Integer為負；Int2Hex 儲存其位元。真實的 cursorID=0 和本地範圍也可以給出 0：檢查 TargetPresent 的活動。在此用戶端中，未使用零 ID 的特殊非零替換。

## 行為

- LastTarget/GetSerial("lasttarget") 指選定的對象，TargetID 指目標請求。這些值不能互相替換。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取目前目標遊標的ID。

報名表：
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") 指選定的對象，TargetID 指目標請求。這些值不能互相替換。

測試片段C#：
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

LastTarget/GetSerial("lasttarget") 指選定的對象，TargetID 指目標請求。這些值不能互相替換。

測試片段C#：
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTargetCursorId`.

Integer是遊標的ID的32位，而不是最後一個物件的serial。如果沒有遊標，則傳回 0。若最高有效位元被置位，則 Integer為負；Int2Hex 儲存其位元。真實的 cursorID=0 和本地範圍也可以給出 0：檢查 TargetPresent 的活動。在此用戶端中，未使用零 ID 的特殊非零替換。


## 範例

### 列印活動遊標的 ID

```vb
# 列印活動遊標的 ID
#
# 讀取目前目標遊標的ID。
#
# Integer是遊標的ID的32位，而不是最後一個物件的serial。當沒有遊標時
# 0回歸。若最高有效位元被置位，則 Integer為負；Int2Hex 儲存其位元。
# 真實的cursorID=0，本地視線也可以給0：檢查TargetPresent
# 活性測定。在此客戶端中，零 ID 的特殊非零替換不是
# 使用過。

SUB Main()
    # 沒有爭論。
    # Int2Hex 可讓您查看 ID 的所有位，包括最高有效位。

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- Int2Hex 可讓您查看 ID 的所有位，包括最高有效位。

### 區分兩種類型的ID

```vb
# 區分兩種類型的ID
#
# 讀取目前目標遊標的ID。
#
# Integer是遊標的ID的32位，而不是最後一個物件的serial。當沒有遊標時
# 0回歸。若最高有效位元被置位，則 Integer為負；Int2Hex 儲存其位元。
# 真實的cursorID=0，本地視線也可以給0：檢查TargetPresent
# 活性測定。在此客戶端中，零 ID 的特殊非零替換不是
# 使用過。

SUB Main()
    # cursor - ID 瞄準器，object - serial 物件。
    # 在TargetToObject中，傳輸的是object，而不是cursor。

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**參數與執行說明:**

- cursor - ID 瞄準器，object - serial 物件。
- 在TargetToObject中，傳輸的是object，而不是cursor。

### 等待後查看

```vb
# 等待後查看
#
# 讀取目前目標遊標的ID。
#
# Integer是遊標的ID的32位，而不是最後一個物件的serial。當沒有遊標時
# 0回歸。若最高有效位元被置位，則 Integer為負；Int2Hex 儲存其位元。
# 真實的cursorID=0，本地視線也可以給0：檢查TargetPresent
# 活性測定。在此客戶端中，零 ID 的特殊非零替換不是
# 使用過。

SUB Main()
    # 1000 — 等待逾時（以毫秒為單位）。
    # 發生的符號是結果WaitForTarget；不檢查 cursor 的符號。

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**參數與執行說明:**

- 1000 — 等待逾時（以毫秒為單位）。
- 發生的符號是結果WaitForTarget；不檢查 cursor 的符號。

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
