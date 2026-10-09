# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端模型中讀取角色的聲譽。

## 完整語法

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## 參數

- `id` — 僅在指定單參數形式中的可選物件：serial 數字/hex 字串、"self"、"lasttarget" 或名稱 AddObject。這不是 graphic/type。不爭論，就讀出了自己的性格。在讀取另一個物件之前檢查UO.Exists；未知的名稱不會開啟範圍。
- `ObjID` — 僅在指定單參數形式中的可選物件：serial 數字/hex 字串、"self"、"lasttarget" 或名稱 AddObject。這不是 graphic/type。不爭論，就讀出了自己的性格。在讀取另一個物件之前檢查UO.Exists；未知的名稱不會開啟範圍。

## 傳回值

Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable。這是狀態碼，不是 hue, karma 或者 fame。未知 mobile 給出 0.

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. RegisterCharacterGetterAliases

從客戶端模型中讀取角色的聲譽。 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

`GetNotoriety` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetNotoriety`.

#### 3. GetNotoriety

`GetNotoriety` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetNotoriety`。

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetNotoriety`。

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

`GetNotoriety` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetNotoriety`.

外部命令總結： Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable。這是狀態碼，不是 hue, karma 或者 fame。未知 mobile 給出 0.


## 範例

### 顯示角色的目前值

```vb
# 顯示角色的目前值
#
# 從客戶端模型中讀取角色的聲譽。
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable。這是狀態碼，不是 hue, karma 或者 fame。未知 mobile 給出 0.

SUB Main()
    # 不帶參數的呼叫指的是self。角色的聲望保存在value中。
    # STR 轉換數位輸出，不改變結果的意義。

    # 不帶參數的呼叫指的是self。角色的聲望保存在value中。
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**參數與執行說明:**

- 不帶參數的呼叫指的是self。角色的聲望保存在value中。
- STR 轉換數位輸出，不改變結果的意義。

### 應用程式驗證中的使用價值

```vb
# 應用程式驗證中的使用價值
#
# 從客戶端模型中讀取角色的聲譽。
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable。這是狀態碼，不是 hue, karma 或者 fame。未知 mobile 給出 0.

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。角色的聲望用於顯示的計算或條件中。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

    # 該值在沒有任何參數的情況下被讀取一次。角色的聲望用於顯示的計算或條件中。
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。角色的聲望用於顯示的計算或條件中。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 讀取所選物件的屬性

```vb
# 讀取所選物件的屬性
#
# 從客戶端模型中讀取角色的聲譽。
#
# Integer — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable。這是狀態碼，不是 hue, karma 或者 fame。未知 mobile 給出 0.

SUB Main()
    # 單一參數選擇物件 lasttarget；客戶必須知道其 serial。 Graphic/type這裡不傳輸。
    # 即使 Exists 為正，另一個物件的資料也可能未知。對於包中物品的座標，獲取的是容器的位置，而不是世界點。

    # 單一參數選擇物件 lasttarget；客戶必須知道其 serial。 Graphic/type這裡不傳輸。
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**參數與執行說明:**

- 單一參數選擇物件 lasttarget；客戶必須知道其 serial。 Graphic/type這裡不傳輸。
- 即使 Exists 為正，另一個物件的資料也可能未知。對於包中物品的座標，獲取的是容器的位置，而不是世界點。

---

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
