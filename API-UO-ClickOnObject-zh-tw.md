# UO.ClickOnObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 GameActions.SingleClick 發送對物件的點選。

## 完整語法

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```

## 參數

- `ObjID` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。

## 傳回值

Unit - 沒有回傳值。

## 行為

- Click 透過 ObjectChecked 解析連結。 ClickOnObject先將Arg用於serial並呼叫Click(int)。這是對物品簽名/資訊的請求，而不是 DoubleClick 或物品的使用。伺服器響應是異步的。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

透過 GameActions.SingleClick 發送對物件的點選。 Click透過ObjectChecked解析連結。 ClickOnObject先將Arg用於serial並呼叫Click(int)。這是對物品簽名/資訊的請求，而不是 DoubleClick 或物品的使用。伺服器響應是異步的。

```csharp
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Click

`Click` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Click`.

#### 3. Click

`Click` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Click`。

```csharp
public void Click(int id) => bridge.Click(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Click`.

#### 4. Click

`Click` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Click`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 點擊角色

```vb
# 點擊角色
#
# 透過 GameActions.SingleClick 發送對物件的點選。
#
# Unit - 沒有回傳值。

SUB Main()
    # 單擊即可發送至 self。

    # 單擊即可發送至 self。
    UO.ClickOnObject('self')
END SUB
```

**參數與執行說明:**

- 單擊即可發送至 self。

### 點擊最後一個目標

```vb
# 點擊最後一個目標
#
# 透過 GameActions.SingleClick 發送對物件的點選。
#
# Unit - 沒有回傳值。

SUB Main()
    # 在發送之前，會檢查目標的本地存在性。

    # 在發送之前，會檢查目標的本地存在性。
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClickOnObject(target)
    END IF
END SUB
```

**參數與執行說明:**

- 在發送之前，會檢查目標的本地存在性。

### 點擊背包

```vb
# 點擊背包
#
# 透過 GameActions.SingleClick 發送對物件的點選。
#
# Unit - 沒有回傳值。

SUB Main()
    # 點擊背包不會像雙擊那樣打開它。

    # 點擊背包不會像雙擊那樣打開它。
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.ClickOnObject(bag)
    END IF
END SUB
```

**參數與執行說明:**

- 點擊背包不會像雙擊那樣打開它。

---

[ru](API-UO-ClickOnObject) · [en](API-UO-ClickOnObject-en) · [uk](API-UO-ClickOnObject-uk) · [de](API-UO-ClickOnObject-de) · [fr](API-UO-ClickOnObject-fr) · [it](API-UO-ClickOnObject-it) · [es](API-UO-ClickOnObject-es) · [zh-tw](API-UO-ClickOnObject-zh-tw) · [ja](API-UO-ClickOnObject-ja) · [ko](API-UO-ClickOnObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
