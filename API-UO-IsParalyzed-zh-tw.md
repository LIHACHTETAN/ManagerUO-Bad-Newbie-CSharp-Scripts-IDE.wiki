# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取客戶端目前已知的角色麻痺旗標。

## 完整語法

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## 參數

- `ObjID` — 可省略的 mobile serial/ID：整數、十六進位字串、self、lasttarget、其他標準物件別名或 AddObject 名稱。這不是 graphic/type。省略時選擇 self；無法解析的別名變成 0，不會開啟目標游標。

## 傳回值

Integer Boolean：已載入的 mobile 具有 IsParalyzed 時傳回 1 = TRUE；旗標未設定、mobile 未知或已刪除、或物件是道具時傳回 0 = FALSE。這不是剩餘麻痺時間，0 也不保證能夠移動。

## 行為

- 使用 Paralyzed 檢查麻痺旗標。Is/Get 變體、GetParalisa、Frozen 與 GetLocked 都讀取同一旗標。
- 這是本機查詢，不會施加或解除麻痺、不會等待麻痺結束，也不會向伺服器要求更新。
- 對此判斷函式而言，value = TRUE、value = 1 與 IF value 等效。TRUE/FALSE 不加引號。結果是旗標，不是數量或 ID。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. RegisterCharacterGetterAliases

檢查客戶端已知的角色麻痺標誌。

報名表：
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

使用Paralyzed測試麻痺標誌。變體 Is/Get、GetParalisa、Frozen 和 GetLocked 讀取相同的標誌。

測試片段C#：
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

該命令僅讀取本地資料。它不會應用或刪除癱瘓，不會等待其結束，也不會向伺服器發送更新請求。

測試片段C#：
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 3. Dead

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Dead`.

#### 4. IsDead

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsDead`.

#### 5. GetHP

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetHP`.

#### 6. GetMaxHP

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMaxHP`.

#### 7. GetX

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 8. GetY

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 9. GetZ

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

#### 10. GetDir

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetDir`.

#### 11. GetNotoriety

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetNotoriety`.

#### 12. Exists

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Exists`.

#### 13. Hidden

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Hidden`.

#### 14. Poisoned

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Poisoned`.

#### 15. GetLocked

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLocked`.

#### 16. Flying

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Flying`.

#### 17. IsMoving

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsMoving`.

#### 18. IsOnline

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsOnline`.

#### 19. GetName

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於此檢查的結果，條件value = TRUE、value = 1 和IF value 是等效的。 TRUE/FALSE 的書寫方式不含引號。該值保留標誌的含義，而不是數量或 ID。

已驗證片段C#：
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

Integer Boolean：1 = TRUE - 載入的mobile具有IsParalyzed標誌；0 = FALSE - 無標誌，mobile 未知、已刪除或該物件是一個項目。這不是癱瘓時間，並且不保證 0 的結果能夠移動。


## 範例

### 以 TRUE 檢查自己

```vb
# 以 TRUE 檢查自己
#
# 讀取客戶端目前已知的角色麻痺旗標。
#
# Integer Boolean：已載入的 mobile 具有 IsParalyzed 時傳回 1 = TRUE；旗標未設定、mobile 未知或已刪除、或物件是道具時傳回 0 =
# FALSE。這不是剩餘麻痺時間，0 也不保證能夠移動。

SUB Main()
    # 空括號選擇 self。state 儲存一次旗標快照；TRUE 是數值常數 1。
    # FALSE 並不排除牆壁、體力不足或其他無法移動的原因。

    VAR state = UO.IsParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- 空括號選擇 self。state 儲存一次旗標快照；TRUE 是數值常數 1。
- FALSE 並不排除牆壁、體力不足或其他無法移動的原因。

### 檢查已選取的 mobile

```vb
# 檢查已選取的 mobile
#
# 讀取客戶端目前已知的角色麻痺旗標。
#
# Integer Boolean：已載入的 mobile 具有 IsParalyzed 時傳回 1 = TRUE；旗標未設定、mobile 未知或已刪除、或物件是道具時傳回 0 =
# FALSE。這不是剩餘麻痺時間，0 也不保證能夠移動。

SUB Main()
    # target 以十六進位字串儲存最後目標的 serial。IsNpc 檢查已載入的 mobile，也包括玩家。
    # 引數指定這個已儲存的 target，不會開啟游標或變更 lasttarget。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**參數與執行說明:**

- target 以十六進位字串儲存最後目標的 serial。IsNpc 檢查已載入的 mobile，也包括玩家。
- 引數指定這個已儲存的 target，不會開啟游標或變更 lasttarget。

### 有上限地等待麻痺解除

```vb
# 有上限地等待麻痺解除
#
# 讀取客戶端目前已知的角色麻痺旗標。
#
# Integer Boolean：已載入的 mobile 具有 IsParalyzed 時傳回 1 = TRUE；旗標未設定、mobile 未知或已刪除、或物件是道具時傳回 0 =
# FALSE。這不是剩餘麻痺時間，0 也不保證能夠移動。

SUB Main()
    # 最多等待十次，每次 100 毫秒。每個無引數呼叫都會重新讀取 self。
    # 迴圈結束後另行確認 self 是否仍可用。這只是約一秒加上程式執行時間的觀察，不保證解除麻痺。

    VAR attempts = 0
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- 最多等待十次，每次 100 毫秒。每個無引數呼叫都會重新讀取 self。
- 迴圈結束後另行確認 self 是否仍可用。這只是約一秒加上程式執行時間的觀察，不保證解除麻痺。

---

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
