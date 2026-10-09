# UO.X

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端模型讀取座標 X。

## 完整語法

```text
UO.X() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer 是載入物件的 X 座標。對於角色/世界物品，這是世界單元格；對於袋子中的物品，這是容器內的座標。未知物體給出 0，但 X=0 也是可以接受的。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. RegisterCharacterGetterAliases

從客戶端模型讀取 X 座標。

報名表：
```text
UO.X() -> Integer
```

讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。

測試片段C#：
```csharp
            AddInteger(() => bridge.WorldNumber, "WorldNum", "GetWorldNum");
            AddInteger(() => bridge.GetX(bridge.Self), "X", "GetX");
            AddInteger(() => bridge.GetY(bridge.Self), "Y", "GetY");
            AddInteger(() => bridge.GetZ(bridge.Self), "Z", "GetZ");
            AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RegisterCharacterGetterAliases`.

#### 2. Dead

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Dead`.

#### 3. IsDead

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsDead`.

#### 4. GetHP

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetHP`.

#### 5. GetMaxHP

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMaxHP`.

#### 6. GetX

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 7. GetY

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 8. GetZ

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

#### 9. GetDir

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetDir`.

#### 10. GetNotoriety

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetNotoriety`.

#### 11. Exists

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Exists`.

#### 12. Hidden

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Hidden`.

#### 13. Poisoned

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Poisoned`.

#### 14. GetLocked

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLocked`.

#### 15. Flying

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Flying`.

#### 16. IsMoving

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsMoving`.

#### 17. IsOnline

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsOnline`.

#### 18. GetName

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

Integer 是載入物件的 X 座標。對於角色/世界物品，這是世界單元格；對於袋子中的物品，這是容器內的座標。未知物體給出 0，但 X=0 也是可以接受的。


## 範例

### 显示角色的当前值

```vb
# 显示角色的当前值
#
# 從客戶端模型讀取座標 X。
#
# Integer 是載入物件的 X 座標。對於世界中的角色/物件來說，這是一個世界單元，對於
# 袋子裡的物品 - 容器內的座標。未知物體給出 0，但也給 X=0
# 這麼說吧。

SUB Main()
    # 不帶參數的呼叫指的是self。座標x儲存在value中。
    # STR 轉換數位輸出，不改變結果的意義。

    VAR value = UO.X()
    UO.Print('X: ' + STR(value))
END SUB
```

**參數與執行說明:**

- 不帶參數的呼叫指的是self。座標x儲存在value中。
- STR 轉換數位輸出，不改變結果的意義。

### 應用程式驗證中的使用價值

```vb
# 應用程式驗證中的使用價值
#
# 從客戶端模型讀取座標 X。
#
# Integer 是載入物件的 X 座標。對於世界中的角色/物件來說，這是一個世界單元，對於
# 袋子裡的物品 - 容器內的座標。未知物體給出 0，但也給 X=0
# 這麼說吧。

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。 x 座標用於所示的計算或
    # 條件。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。字段保存服务器
    # 單位和限制如上所述。

    VAR value = UO.X()
    UO.Print('Two tiles east would be X=' + STR(value + 2))
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。 x 座標用於所示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 一秒见变化

```vb
# 一秒见变化
#
# 從客戶端模型讀取座標 X。
#
# Integer 是載入物件的 X 座標。對於世界中的角色/物件來說，這是一個世界單元，對於
# 袋子裡的物品 - 容器內的座標。未知物體給出 0，但也給 X=0
# 這麼說吧。

SUB Main()
    # 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 給出毫秒暫停
    # 圖片之間。
    # 比較的變化是座標X。榜樣不會改變世界上的任何事情，也不會無止盡地等待。
    # 這一秒鐘內的事件可能會被錯過。

    VAR before = UO.X()
    WAIT(1000)
    VAR after = UO.X()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
- 比較的變化是座標X。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

---

[ru](API-UO-X) · [en](API-UO-X-en) · [uk](API-UO-X-uk) · [de](API-UO-X-de) · [fr](API-UO-X-fr) · [it](API-UO-X-it) · [es](API-UO-X-es) · [zh-tw](API-UO-X-zh-tw) · [ja](API-UO-X-ja) · [ko](API-UO-X-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
