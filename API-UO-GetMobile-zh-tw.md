# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

收集一個 ID 的緊湊屬性記錄。

## 完整語法

```text
UO.GetMobile(ID:Any) -> Any
```

## 參數

- `ID` — Serial/ID 具體對象： Integer, 小數/hex-字串或設定別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type.

## 傳回值

Array 從 9 字段：[0] Integer serial, [1] String 姓名， [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 方向 0..7。對於未知的 ID 該數組還有 9 欄位：已傳輸 ID 已儲存，名稱為空，不可用的數字屬性等於 0。這並不完整 Pascal record TMobile.

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- 擁有九個欄位並不能確認角色的存在；使用Exists。指令本身並不會檢查 ID 是否屬於 Mobile。可能會傳回項目的名稱/座標和零字元屬性。
- 其他角色的HP/MaxHP取決於伺服器發送的比例。 Z－高度，不是一層設備。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

收集ID的屬性的緊湊記錄。此階段調用`GetName`、`GetX`、`GetY`、`GetZ`、`GetHP`、`GetMaxHP`、`GetNotoriety`、`GetDir`。讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。 Array 是一個包含 0 索引的陣列。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。擁有九個欄位並不能確認角色的存在；使用Exists。團隊本身並沒有檢查ID是否屬於Mobile。可能會傳回項目的名稱/座標和零字元屬性。其他字元的HP/MaxHP取決於伺服器發送的比例。 Z－高度，不是一層設備。

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

#### 3. GetX

`GetX` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 4. GetY

`GetY` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 5. GetZ

`GetZ` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

#### 6. GetHP

`GetHP` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetHP`.

#### 7. GetMaxHP

`GetMaxHP` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMaxHP`.

#### 8. GetNotoriety

`GetNotoriety` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetNotoriety`.

#### 9. GetDir

`GetDir` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetDir`.

外部命令總結： Array 從 9 字段：[0] Integer serial, [1] String 姓名， [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 方向 0..7。對於未知的 ID 該數組還有 9 欄位：已傳輸 ID 已儲存，名稱為空，不可用的數字屬性等於 0。這並不完整 Pascal record TMobile.


## 範例

### 讀取你的角色的名字和健康狀況

```vb
# 讀取你的角色的名字和健康狀況
#
# 收集一個 ID 的緊湊屬性記錄。
#
# Array 從 9 字段：[0] Integer serial, [1] String 姓名， [2] Integer X, [3] Integer Y, [4] Integer Z,
# [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 方向 0..7。對於未知的 ID 該數組還有 9
# 欄位：已傳輸 ID 已儲存，名稱為空，不可用的數字屬性等於 0。這並不完整 Pascal record TMobile.

SUB Main()
    # ID=self。 [1]是名稱，[5]/[6]是目前和最大的HP，而不是Mana。
    # 該數組有固定的九個欄位。在進入世界之前，空名和0/0是可能的。

    # ID=self。 [1]是名稱，[5]/[6]是目前和最大的HP，而不是Mana。
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**參數與執行說明:**

- ID=self。 [1]是名稱，[5]/[6]是目前和最大的HP，而不是Mana。
- 該數組有固定的九個欄位。在進入世界之前，空名和0/0是可能的。

### 讀取所選字符的座標

```vb
# 讀取所選字符的座標
#
# 收集一個 ID 的緊湊屬性記錄。
#
# Array 從 9 字段：[0] Integer serial, [1] String 姓名， [2] Integer X, [3] Integer Y, [4] Integer Z,
# [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 方向 0..7。對於未知的 ID 該數組還有 9
# 欄位：已傳輸 ID 已儲存，名稱為空，不可用的數字屬性等於 0。這並不完整 Pascal record TMobile.

SUB Main()
    # lasttarget 應該指向一個字元。 [2]/[3]/[4] - X/Y/Z 的世界。
    # 首先，檢查物體是否存在。如果 target 是袋子中的物品，則座標指的是其阿甘。

    # lasttarget 應該指向一個字元。 [2]/[3]/[4] - X/Y/Z 的世界。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**參數與執行說明:**

- lasttarget 應該指向一個字元。 [2]/[3]/[4] - X/Y/Z 的世界。
- 首先，檢查物體是否存在。如果 target 是袋子中的物品，則座標指的是其阿甘。

### 檢查所選Mobile的狀態

```vb
# 檢查所選Mobile的狀態
#
# 收集一個 ID 的緊湊屬性記錄。
#
# Array 從 9 字段：[0] Integer serial, [1] String 姓名， [2] Integer X, [3] Integer Y, [4] Integer Z,
# [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 方向 0..7。對於未知的 ID 該數組還有 9
# 欄位：已傳輸 ID 已儲存，名稱為空，不可用的數字屬性等於 0。這並不完整 Pascal record TMobile.

SUB Main()
    # [7]是notoriety的值，[8]是0..7的方向。沒有字段是 type。
    # 此指令讀取已知數據，不會指示角色或切換戰鬥模式。

    # [7]是notoriety的值，[8]是0..7的方向。沒有字段是 type。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**參數與執行說明:**

- [7]是notoriety的值，[8]是0..7的方向。沒有字段是 type。
- 此指令讀取已知數據，不會指示角色或切換戰鬥模式。

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
