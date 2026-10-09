# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

簡短版本 GetGumpsCount：活動伺服器數量。

## 完整語法

```text
UO.GetGumpCount() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer >= 0 - 視窗數量，而不是最後一個視窗的索引。 0 - 列表為空。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetGumpCount

簡短版本 GetGumpsCount：活動伺服器數量。此階段稱為`GetGumpCount`。與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGumpCount`.

#### 2. GetGumpCount

`GetGumpCount` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpCount`.

外部指令的結果： Integer >= 0 - 視窗數，而不是最後一個視窗的索引。 0 - 列表為空。


## 範例

### 檢查是否有窗戶

```vb
# 檢查是否有窗戶
#
# 簡短版本 GetGumpsCount：活動伺服器數量。
#
# Integer >= 0 - 視窗數量，而不是最後一個視窗的索引。 0 - 列表為空。

SUB Main()
    # 沒有爭論。 count=0 表示目前清單中沒有伺服器視窗。

    # 沒有爭論。 count=0 表示目前清單中沒有伺服器視窗。
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**參數與執行說明:**

- 沒有爭論。 count=0 表示目前清單中沒有伺服器視窗。

### 列表 ID

```vb
# 列表 ID
#
# 簡短版本 GetGumpsCount：活動伺服器數量。
#
# Integer >= 0 - 視窗數量，而不是最後一個視窗的索引。 0 - 列表為空。

SUB Main()
    # i 是 0 的索引。產生的 ID 標識視窗類型，而不是清單中的位置。
    # 如果在行走過程中視窗發生變化，則需要重新讀取清單； count 不阻塞介面。

    # i 是 0 的索引。產生的 ID 標識視窗類型，而不是清單中的位置。
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- i 是 0 的索引。產生的 ID 標識視窗類型，而不是清單中的位置。
- 如果在行走過程中視窗發生變化，則需要重新讀取清單； count 不阻塞介面。

### 讀取列表的最後一個元素

```vb
# 讀取列表的最後一個元素
#
# 簡短版本 GetGumpsCount：活動伺服器數量。
#
# Integer >= 0 - 視窗數量，而不是最後一個視窗的索引。 0 - 列表為空。

SUB Main()
    # count-1 是目前清單的最後一個索引，不保證是最新的視窗。如果在讀取之前視窗消失，info 為空。

    # count-1 是目前清單的最後一個索引，不保證是最新的視窗。如果在讀取之前視窗消失，info 為空。
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**參數與執行說明:**

- count-1 是目前清單的最後一個索引，不保證是最新的視窗。如果在讀取之前視窗消失，info 為空。

---

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
