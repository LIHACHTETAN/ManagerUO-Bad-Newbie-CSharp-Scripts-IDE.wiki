# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

根據最大差異 X/Y 測量單元格中的距離。這是沒有尋路的幾何估計。

## 完整語法

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## 參數

- `id` — 一個參數：serial 或載入物件的別名，也就是您想要取得的距離。
- `ObjID` — 一個參數：serial 或載入物件的別名，也就是您想要取得的距離。
- `x` — 兩個論點：世界目的地。開頭是GetX(self)、GetY(self)。
- `y` — 兩個論點：世界目的地。開頭是GetX(self)、GetY(self)。
- `id1` — 採用具有三個參數的形式 - serial/座標作為原點的物件的別名。
- `x1` — 在四參數形式中，原點座標。此形式不需要任何物件。
- `y1` — 在四參數形式中，原點座標。此形式不需要任何物件。
- `x2` — 在具有三/四個參數的表單中，結束座標。不要將它們與第二個物件的 serial 混淆。
- `y2` — 在具有三/四個參數的表單中，結束座標。不要將它們與第二個物件的 serial 混淆。

## 傳回值

Integer - max(abs(x2-x1)、abs(y2-y1))：水平、垂直和對角線到相鄰單元格的距離為 1。 Z 不考慮高度和障礙物。對於未知的 serial，單一參數形式傳回 0；對於沒有字元的現有物件 - 65535。對於未知的id1，三參數形式使用(0,0)，所以先檢查Exists(id1)。

## 行為

- 單物件形式使用目前範圍中心 World.RangeSize 和移動生物步隊列中的最後一個位置。行駛時，結果可能與 GetX/GetY 的計算結果不同。
- 座標表格與傳遞的數字一起使用。對於遊戲座標，請使用範圍 0..65535；不支援Integer極值和delta溢位座標。
- 團隊不承諾目標一定能夠達成。要移動，您需要 MoveXY/NewMoveXY 並檢查其結果；牆壁可以使實際路徑更長。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetDistance

根據最大差異 X/Y 測量單元格中的距離。這是沒有尋路的幾何估計。單物件形式使用目前範圍中心 World.RangeSize 和移動生物步隊列中的最後一個位置。在行駛過程中，結果可能與透過 GetX/GetY 計算的結果不同。座標表格與傳遞的數字一起使用。對於遊戲座標，請使用範圍 0..65535；極值Integer和差值溢位不支援座標。團隊不承諾目標一定能夠達成。移動需要 MoveXY/NewMoveXY 並檢查其結果；牆壁可以使實際路徑更長。

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDistance`.

#### 2. GetDistance

`GetDistance` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetDistance`。

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDistance`.

#### 3. GetDistance

`GetDistance` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetX`、`GetY`。

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDistance`.

#### 4. GetDistance

`GetDistance` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDistance`.

#### 5. GetDistance

`GetDistance` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetX`、`GetY`。

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDistance`.

#### 6. GetDistance

`GetDistance` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetHP`、`GetMaxHP`、`GetNotoriety`。

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDistance`.

#### 7. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetDistance`。

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 8. GetDistance

`GetDistance` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetDistance`.

#### 9. GetX

`GetX` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 10. GetY

`GetY` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 11. GetHP

`GetHP` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetHP`.

#### 12. GetMaxHP

`GetMaxHP` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMaxHP`.

#### 13. GetNotoriety

`GetNotoriety` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetNotoriety`.

外部命令總結： Integer — max(abs(x2-x1), abs(y2-y1)): 水平、垂直和對角線到相鄰單元格都有距離 1。高度 Z 且不考慮障礙物。對於未知的 serial 具有一個參數的形式傳回 0;對於沒有字元的現有物件 - 65535。對於未知的 id1 三參數形式使用 (0,0），所以首先檢查 Exists(id1).


## 範例

### 檢查目標範圍

```vb
# 檢查目標範圍
#
# 根據最大差異 X/Y 測量單元格中的距離。這是沒有尋路的幾何估計。
#
# Integer - max(abs(x2-x1)、abs(y2-y1))：水平、垂直和對角線到相鄰單元格的距離為 1。 Z 不考慮高度和障礙物。對於未知的 serial，單一參數形式傳回
# 0；對於沒有字元的現有物件 - 65535。對於未知的id1，三參數形式使用(0,0)，所以先檢查Exists(id1)。

SUB Main()
    # target - serial，而不是 type。 Exists 檢查可防止未知物體的零被誤認為是近距離目標。
    # distance<=2 根據 X/Y 檢查範圍。可見性和透過性分別進行檢查。

    # target - serial，而不是 type。 Exists 檢查可防止未知物體的零被誤認為是近距離目標。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- target - serial，而不是 type。 Exists 檢查可防止未知物體的零被誤認為是近距離目標。
- distance<=2 根據 X/Y 檢查範圍。可見性和透過性分別進行檢查。

### 兩點之間的距離

```vb
# 兩點之間的距離
#
# 根據最大差異 X/Y 測量單元格中的距離。這是沒有尋路的幾何估計。
#
# Integer - max(abs(x2-x1)、abs(y2-y1))：水平、垂直和對角線到相鄰單元格的距離為 1。 Z 不考慮高度和障礙物。對於未知的 serial，單一參數形式傳回
# 0；對於沒有字元的現有物件 - 65535。對於未知的id1，三參數形式使用(0,0)，所以先檢查Exists(id1)。

SUB Main()
    # x1=100、y1=200、x2=103、y2=204。區別是 3 和 4。
    # 結果是 4，而不是 7，也不是歐幾裡得 5。

    # x1=100、y1=200、x2=103、y2=204。區別是 3 和 4。
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**參數與執行說明:**

- x1=100、y1=200、x2=103、y2=204。區別是 3 和 4。
- 結果是 4，而不是 7，也不是歐幾裡得 5。

### 從物件和角色開始

```vb
# 從物件和角色開始
#
# 根據最大差異 X/Y 測量單元格中的距離。這是沒有尋路的幾何估計。
#
# Integer - max(abs(x2-x1)、abs(y2-y1))：水平、垂直和對角線到相鄰單元格的距離為 1。 Z 不考慮高度和障礙物。對於未知的 serial，單一參數形式傳回
# 0；對於沒有字元的現有物件 - 65535。對於未知的id1，三參數形式使用(0,0)，所以先檢查Exists(id1)。

SUB Main()
    # 兩個參數 x/y 使用 self 的目前位置。三個參數 id1/x2/y2 允許您明確指定起始物件。
    # 在位置恆定的情況下，兩個量都等於 3。座標必須保持在地圖邊界內。

    # 兩個參數 x/y 使用 self 的目前位置。三個參數 id1/x2/y2 允許您明確指定起始物件。
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**參數與執行說明:**

- 兩個參數 x/y 使用 self 的目前位置。三個參數 id1/x2/y2 允許您明確指定起始物件。
- 在位置恆定的情況下，兩個量都等於 3。座標必須保持在地圖邊界內。

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
