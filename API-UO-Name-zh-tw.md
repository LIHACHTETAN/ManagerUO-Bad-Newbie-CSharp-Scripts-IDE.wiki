# UO.Name

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀出角色的名字。

## 完整語法

```text
UO.Name() -> String
```

## 參數

沒有參數。

## 傳回值

String 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. RegisterCharacterGetterAliases

讀出角色的名字。

報名表：
```text
UO.Name() -> String
```

讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。

測試片段C#：
```csharp
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");

            foreach (string name in new[] { "UO.GetResist" })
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

String 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。


## 範例

### 登入後顯示文字

```vb
# 登入後顯示文字
#
# 讀出角色的名字。
#
# String 是客戶已知的名稱。空字串表示空/未知值或
# 沒有對象。這不是 serial 也不是設定檔路徑。遊戲名稱/標題未按語言翻譯
# IDE.

SUB Main()
    # 沒有參數：讀取self。
    # 空字串被明確處理；這不是文字 "0"。

    VAR text = UO.Name()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- 沒有參數：讀取self。
- 空字串被明確處理；這不是文字 "0"。

### 新增文字到日誌訊息

```vb
# 新增文字到日誌訊息
#
# 讀出角色的名字。
#
# String 是客戶已知的名稱。空字串表示空/未知值或
# 沒有對象。這不是 serial 也不是設定檔路徑。遊戲名稱/標題未按語言翻譯
# IDE.

SUB Main()
    # 您的字元被讀取，值被儲存為一行。
    # + 運算子連接字串；此結果不需要 STR。

    VAR text = UO.Name()
    UO.Print('Player имя: ' + text)
END SUB
```

**參數與執行說明:**

- 您的字元被讀取，值被儲存為一行。
- + 運算子連接字串；此結果不需要 STR。

### 比較兩張照片

```vb
# 比較兩張照片
#
# 讀出角色的名字。
#
# String 是客戶已知的名稱。空字串表示空/未知值或
# 沒有對象。這不是 serial 也不是設定檔路徑。遊戲名稱/標題未按語言翻譯
# IDE.

SUB Main()
    # 兩個呼叫均指 self；WAIT 設定暫停 1000 毫秒。
    # 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

    VAR previous = UO.Name()
    WAIT(1000)
    VAR current = UO.Name()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**參數與執行說明:**

- 兩個呼叫均指 self；WAIT 設定暫停 1000 毫秒。
- 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

---

[ru](API-UO-Name) · [en](API-UO-Name-en) · [uk](API-UO-Name-uk) · [de](API-UO-Name-de) · [fr](API-UO-Name-fr) · [it](API-UO-Name-it) · [es](API-UO-Name-es) · [zh-tw](API-UO-Name-zh-tw) · [ja](API-UO-Name-ja) · [ko](API-UO-Name-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
