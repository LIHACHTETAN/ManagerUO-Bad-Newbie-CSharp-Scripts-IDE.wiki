# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

放置一個等待的物件目標並按名稱或編號 ID 發送咒語。

## 完整語法

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## 參數

- `SpellName` — String 與法術名稱，包括 underscore 而非空格，或 bridge.Cast 的數字 ID。
- `ObjID` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。

## 傳回值

Integer/邏輯結果1－客戶端接受了請求Cast；0 - 請求被拒絕。伺服器未確認該咒語是否成功。

## 行為

- 字串形式經過CastAtTarget；數字形式先是 WaitTargetObject，然後是 bridge.Cast。如果 Cast 失敗，則取消待處理的目標。接受後，ticksSpell 被更新。
- Bridge 拒絕非正 spellId、無連線和死字元。計時器標記發送，而不是發送結束；對物件的影響結果取決於伺服器。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

放置一個等待的物件目標並按名稱或編號 ID 發送咒語。此階段呼叫`Cast`、`CancelTarget`。字串形式經過CastAtTarget；數字形式先是 WaitTargetObject，然後是 bridge.Cast。如果 Cast 失敗，則取消待處理的目標。接受後，ticksSpell 被更新。 Bridge 拒絕非正 spellId、無連線和死字元。計時器標記發送，而不是發送結束；對物件的影響結果取決於伺服器。

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

`CastAtTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Cast`。

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CastAtTarget`.

#### 3. CastAtTarget

`CastAtTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`Cast`、`CancelTarget`。

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CastAtTarget`.

#### 4. Timer

`Timer` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Timer`.

#### 5. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 6. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`WaitTargetObject`。

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 7. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 8. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`WaitTargetObject`。

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 9. Cast

`Cast` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Cast`.

#### 10. CancelTarget

`CancelTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`ClearPendingTargets`。

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelTarget`.

#### 11. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`QueueTarget`。

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

#### 12. WaitTargetObject

`WaitTargetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`QueueTarget`。

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

外部命令的結果：Integer/邏輯結果1——客戶端接受了請求Cast；0 - 請求被拒絕。伺服器未確認該咒語是否成功。


## 範例

### 善待自己

```vb
# 善待自己
#
# 放置一個等待的物件目標並按名稱或編號 ID 發送咒語。
#
# Integer/邏輯結果1－客戶端接受了請求Cast；0 - 請求被拒絕。伺服器未確認該咒語是否成功。

SUB Main()
    # Heal 讓 self 成為下一個伺服器遊標的目標。

    # Heal 讓 self 成為下一個伺服器遊標的目標。
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**參數與執行說明:**

- Heal 讓 self 成為下一個伺服器遊標的目標。

### 數位 ID

```vb
# 數位 ID
#
# 放置一個等待的物件目標並按名稱或編號 ID 發送咒語。
#
# Integer/邏輯結果1－客戶端接受了請求Cast；0 - 請求被拒絕。伺服器未確認該咒語是否成功。

SUB Main()
    # 數位形式傳遞ID 4給客戶端；1表示發送請求。

    # 數位形式傳遞ID 4給客戶端；1表示發送請求。
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**參數與執行說明:**

- 數位形式傳遞ID 4給客戶端；1表示發送請求。

### 檢查選定的對象

```vb
# 檢查選定的對象
#
# 放置一個等待的物件目標並按名稱或編號 ID 發送咒語。
#
# Integer/邏輯結果1－客戶端接受了請求Cast；0 - 請求被拒絕。伺服器未確認該咒語是否成功。

SUB Main()
    # 本地存在檢查有助於避免使用遺失的 lasttarget。

    # 本地存在檢查有助於避免使用遺失的 lasttarget。
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**參數與執行說明:**

- 本地存在檢查有助於避免使用遺失的 lasttarget。

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
