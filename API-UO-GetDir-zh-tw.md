# UO.GetDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端模型讀取字元方向。

## 完整語法

```text
UO.GetDir() -> Integer
UO.GetDir(id:Integer) -> Integer
UO.GetDir(id:String) -> Integer
```

## 參數

- `id` — 僅在指定單參數形式中的可選物件：serial 數字/hex 字串、"self"、"lasttarget" 或名稱 AddObject。這不是 graphic/type。不爭論，就讀出了自己的性格。在讀取另一個物件之前檢查UO.Exists；未知的名稱不會開啟範圍。

## 傳回值

Integer - 方向 mobile 沒有運行位： 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。對於未知的 mobile 回報 0，這也意味著北方。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetDir

從客戶端模型讀取字元方向。讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

```csharp
public int GetDir() => GetDir("self");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDir`.

#### 2. GetDir

`GetDir` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetDir(string id) => GetDir(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDir`.

#### 3. GetDir

`GetDir` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetDir`。

```csharp
public int GetDir(int id) => bridge.GetDir(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetDir`.

#### 4. GetDir

`GetDir` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetDir`.

外部命令總結： Integer - 方向 mobile 沒有運行位： 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。對於未知的 mobile 回報 0，這也意味著北方。


## 範例

### 顯示角色的目前值

```vb
# 顯示角色的目前值
#
# 從客戶端模型讀取字元方向。
#
# Integer - 方向 mobile 沒有運行位： 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。對於未知的 mobile 回報
# 0，這也意味著北方。

SUB Main()
    # 不帶參數的呼叫指的是self。角色的方向保存在 value 中。
    # STR 轉換數位輸出，不改變結果的意義。

    # 不帶參數的呼叫指的是self。角色的方向保存在 value 中。
    VAR value = UO.GetDir()
    UO.Print('GetDir: ' + STR(value))
END SUB
```

**參數與執行說明:**

- 不帶參數的呼叫指的是self。角色的方向保存在 value 中。
- STR 轉換數位輸出，不改變結果的意義。

### 應用程式驗證中的使用價值

```vb
# 應用程式驗證中的使用價值
#
# 從客戶端模型讀取字元方向。
#
# Integer - 方向 mobile 沒有運行位： 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。對於未知的 mobile 回報
# 0，這也意味著北方。

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。角色的方向用於所示的計算或條件。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

    # 該值在沒有任何參數的情況下被讀取一次。角色的方向用於所示的計算或條件。
    VAR value = UO.GetDir()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。角色的方向用於所示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 讀取所選物件的屬性

```vb
# 讀取所選物件的屬性
#
# 從客戶端模型讀取字元方向。
#
# Integer - 方向 mobile 沒有運行位： 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。對於未知的 mobile 回報
# 0，這也意味著北方。

SUB Main()
    # 單一參數選擇物件 lasttarget；客戶必須知道其 serial。 Graphic/type這裡不傳輸。
    # 即使 Exists 為正，另一個物件的資料也可能未知。對於包中物品的座標，獲取的是容器的位置，而不是世界點。

    # 單一參數選擇物件 lasttarget；客戶必須知道其 serial。 Graphic/type這裡不傳輸。
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDir('lasttarget')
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

[ru](API-UO-GetDir) · [en](API-UO-GetDir-en) · [uk](API-UO-GetDir-uk) · [de](API-UO-GetDir-de) · [fr](API-UO-GetDir-fr) · [it](API-UO-GetDir-it) · [es](API-UO-GetDir-es) · [zh-tw](API-UO-GetDir-zh-tw) · [ja](API-UO-GetDir-ja) · [ko](API-UO-GetDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
