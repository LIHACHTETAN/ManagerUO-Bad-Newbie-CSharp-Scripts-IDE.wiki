# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用轉移的著色項；使用第二個參數，預設物件 wait-target。

## 完整語法

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## 參數

- `dyeObject` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。
- `target` — 下一個目標的可選物件/serial。如果沒有第二個參數，就不會設定新目標。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 雙參數形式先呼叫 WaitTargetObject(target)，然後呼叫 UseObject(dyeObject)。單參數形式僅使用主詞。這是發送動作；顏色、著色權和總數由伺服器決定。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

使用轉移的著色項；使用第二個參數，預設物件 wait-target。此階段呼叫`WaitTargetObject`、`UseObject`、`GetLastObject`。雙參數形式先呼叫 WaitTargetObject(target)，然後呼叫 UseObject(dyeObject)。單參數形式僅使用主詞。這是發送動作；顏色、著色權和總數由伺服器決定。

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`QueueTarget`。

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

#### 3. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`QueueTarget`。

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

#### 4. UseObject

`UseObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

#### 5. GetLastObject

`GetLastObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLastObject`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 使用著色項目

```vb
# 使用著色項目
#
# 使用轉移的著色項；使用第二個參數，預設物件 wait-target。
#
# Unit - 沒有回傳值。

SUB Main()
    # 單參數呼叫不指定目標。

    # 單參數呼叫不指定目標。
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**參數與執行說明:**

- 單參數呼叫不指定目標。

### 為選定的目標著色

```vb
# 為選定的目標著色
#
# 使用轉移的著色項；使用第二個參數，預設物件 wait-target。
#
# Unit - 沒有回傳值。

SUB Main()
    # Target 放置在雙擊 dye 之前。

    # Target 放置在雙擊 dye 之前。
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**參數與執行說明:**

- Target 放置在雙擊 dye 之前。

### 已儲存的姓名

```vb
# 已儲存的姓名
#
# 使用轉移的著色項；使用第二個參數，預設物件 wait-target。
#
# Unit - 沒有回傳值。

SUB Main()
    # 此範例使用先前儲存的名稱 dye 和 cloth。

    # 此範例使用先前儲存的名稱 dye 和 cloth。
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**參數與執行說明:**

- 此範例使用先前儲存的名稱 dye 和 cloth。

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
