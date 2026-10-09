# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取該物品的實際裝備層並將其轉換為層名稱Basic。

## 完整語法

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## 參數

- `id` — 特定物件的 Serial 或可解析的別名，例如 "self"、"backpack"、"lasttarget" 或儲存的名稱 AddObject。 Graphic/type這裡不傳輸。無參形式使用 self。

## 傳回值

String 是圖層的名稱，例如 "Rhand"、"Lhand"、"Hat"、"Bpack" 或 "Mount"。傳回層編號的第一個規範名稱，因此 Helmet 輸出為 "Hat"，Backpack 輸出為 "Bpack"。零層，未知物品或self給出"Invalid"。未知的非零數字的格式為 "0xNN"。這不是 serial，不是 graphic，也不是 Z 高度。

## 行為

- 此命令讀取客戶端的本機資料。它不發送target，也不更改伺服器上的物件。
- 數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性值。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetLayer

讀取該物品的實際裝備層並將其轉換為層名稱Basic。此命令讀取客戶端的本機資料。它不會發送 target 並且不會更改伺服器上的物件。數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性值。

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetLayer`.

#### 2. GetLayer

`GetLayer` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetLayer`。

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetLayer`.

#### 3. GetLayer

`GetLayer` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLayer`.

外部指令摘要：String 是圖層的名稱，例如 "Rhand"、"Lhand"、"Hat"、"Bpack" 或 "Mount"。傳回層編號的第一個規範名稱，因此 Helmet 輸出為 "Hat"，Backpack 輸出為 "Bpack"。零層，未知物品或self給出"Invalid"。未知的非零數字的格式為 "0xNN"。這不是 serial，不是 graphic，也不是 Z 高度。


## 範例

### 確定右手物體的圖層

```vb
# 確定右手物體的圖層
#
# 讀取該物品的實際裝備層並將其轉換為層名稱Basic。
#
# String 是圖層的名稱，例如 "Rhand"、"Lhand"、"Hat"、"Bpack" 或 "Mount"。傳回層編號的第一個規範名稱，因此 Helmet 輸出為
# "Hat"，Backpack 輸出為 "Bpack"。零層，未知物品或self給出"Invalid"。未知的非零數字的格式為 "0xNN"。這不是 serial，不是
# graphic，也不是 Z 高度。

SUB Main()
    # ObjAtLayer("Rhand") 選取右手上的一項；0 表示空槽。
    # GetLayer 接收找到的項目的 serial 並傳回字串 "Rhand"。

    # ObjAtLayer("Rhand") 選取右手上的一項；0 表示空槽。
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**參數與執行說明:**

- ObjAtLayer("Rhand") 選取右手上的一項；0 表示空槽。
- GetLayer 接收找到的項目的 serial 並傳回字串 "Rhand"。

### 檢查背包層名稱

```vb
# 檢查背包層名稱
#
# 讀取該物品的實際裝備層並將其轉換為層名稱Basic。
#
# String 是圖層的名稱，例如 "Rhand"、"Lhand"、"Hat"、"Bpack" 或 "Mount"。傳回層編號的第一個規範名稱，因此 Helmet 輸出為
# "Hat"，Backpack 輸出為 "Bpack"。零層，未知物品或self給出"Invalid"。未知的非零數字的格式為 "0xNN"。這不是 serial，不是
# graphic，也不是 Z 高度。

SUB Main()
    # id="backpack" — 目前角色背包的serial。
    # 檢查規範名稱 Bpack，而不是別名 Backpack。

    # id="backpack" — 目前角色背包的serial。
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**參數與執行說明:**

- id="backpack" — 目前角色背包的serial。
- 檢查規範名稱 Bpack，而不是別名 Backpack。

### 處理設備不足

```vb
# 處理設備不足
#
# 讀取該物品的實際裝備層並將其轉換為層名稱Basic。
#
# String 是圖層的名稱，例如 "Rhand"、"Lhand"、"Hat"、"Bpack" 或 "Mount"。傳回層編號的第一個規範名稱，因此 Helmet 輸出為
# "Hat"，Backpack 輸出為 "Bpack"。零層，未知物品或self給出"Invalid"。未知的非零數字的格式為 "0xNN"。這不是 serial，不是
# graphic，也不是 Z 高度。

SUB Main()
    # lastobject 必須是有效的專案別名。
    # Invalid表示零層。這本身並不能證明該物品遺失：包包裡的物品也沒有配備。

    # lastobject 必須是有效的專案別名。
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**參數與執行說明:**

- lastobject 必須是有效的專案別名。
- Invalid表示零層。這本身並不能證明該物品遺失：包包裡的物品也沒有配備。

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
