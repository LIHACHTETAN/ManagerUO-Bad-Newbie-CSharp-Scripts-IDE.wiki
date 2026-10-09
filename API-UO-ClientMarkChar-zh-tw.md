# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更新客戶端標籤 LastTarget 和/或 LastAttack。

## 完整語法

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## 參數

- `actionIndex` — Integer：1 - LastTarget; 2 - LastAttack; 3 - 兩者皆有。其他值列印錯誤。
- `id` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。

## 傳回值

Unit - 沒有回傳值。

## 行為

- ClientMarkChar 修改已儲存的目標，而不發送攻擊或回應伺服器 target。後續命令可以使用新標籤。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ClientMarkChar

更新客戶端標籤 LastTarget 和/或 LastAttack。此階段稱為`ClientMarkChar`。 ClientMarkChar 修改已儲存的目標，而不發送攻擊或回應伺服器 target。後續命令可以使用新標籤。

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ClientMarkChar`.

#### 2. ClientMarkChar

`ClientMarkChar` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClientMarkChar`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 更新LastTarget

```vb
# 更新LastTarget
#
# 更新客戶端標籤 LastTarget 和/或 LastAttack。
#
# Unit - 沒有回傳值。

SUB Main()
    # 保存的目標成為你自己的角色。

    # 保存的目標成為你自己的角色。
    UO.ClientMarkChar(1,'self')
END SUB
```

**參數與執行說明:**

- 保存的目標成為你自己的角色。

### 更新兩個標籤

```vb
# 更新兩個標籤
#
# 更新客戶端標籤 LastTarget 和/或 LastAttack。
#
# Unit - 沒有回傳值。

SUB Main()
    # 後一個目標用於兩個客戶端標記。

    # 後一個目標用於兩個客戶端標記。
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**參數與執行說明:**

- 後一個目標用於兩個客戶端標記。

### 錯誤動作

```vb
# 錯誤動作
#
# 更新客戶端標籤 LastTarget 和/或 LastAttack。
#
# Unit - 沒有回傳值。

SUB Main()
    # 零不是操作集的一部分，會導致錯誤訊息。

    # 零不是操作集的一部分，會導致錯誤訊息。
    UO.ClientMarkChar(0,'self')
END SUB
```

**參數與執行說明:**

- 零不是操作集的一部分，會導致錯誤訊息。

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
