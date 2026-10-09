# UO.WorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端型號讀取目前卡號。

## 完整語法

```text
UO.WorldNum() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer — 客戶目前卡的索引，通常 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur。用戶伺服器可以使用不同的卡片組。 0 ——一張完整的地圖，沒有錯誤的跡象。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

從客戶端型號讀取目前卡號。

報名表：
```text
UO.WorldNum() -> Any
```

讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。

測試片段C#：
```csharp
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer — 客戶目前卡的索引，通常 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur。用戶伺服器可以使用不同的卡片組。 0 ——一張完整的地圖，沒有錯誤的跡象。


## 範例

### 显示角色的当前值

```vb
# 显示角色的当前值
#
# 從客戶端型號讀取目前卡號。
#
# Integer - 客戶端目前卡的索引，通常為0=Felucca、1=Trammel、2=Ilshenar、3=Malas、
# 4=Tokuno，5=Ter Mur。用戶伺服器可以使用不同的卡片組。 0—
# 完整的地圖，沒有錯誤的跡象。

SUB Main()
    # 不帶參數的呼叫指的是self。目前卡號儲存在value中。
    # STR 轉換數位輸出，不改變結果的意義。

    VAR value = UO.WorldNum()
    UO.Print('WorldNum: ' + STR(value))
END SUB
```

**參數與執行說明:**

- 不帶參數的呼叫指的是self。目前卡號儲存在value中。
- STR 轉換數位輸出，不改變結果的意義。

### 應用程式驗證中的使用價值

```vb
# 應用程式驗證中的使用價值
#
# 從客戶端型號讀取目前卡號。
#
# Integer - 客戶端目前卡的索引，通常為0=Felucca、1=Trammel、2=Ilshenar、3=Malas、
# 4=Tokuno，5=Ter Mur。用戶伺服器可以使用不同的卡片組。 0—
# 完整的地圖，沒有錯誤的跡象。

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。圖中顯示的是目前卡號
    # 计算或条件。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。字段保存服务器
    # 單位和限制如上所述。

    VAR value = UO.WorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。當前卡號用於所示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 一秒见变化

```vb
# 一秒见变化
#
# 從客戶端型號讀取目前卡號。
#
# Integer - 客戶端目前卡的索引，通常為0=Felucca、1=Trammel、2=Ilshenar、3=Malas、
# 4=Tokuno，5=Ter Mur。用戶伺服器可以使用不同的卡片組。 0—
# 完整的地圖，沒有錯誤的跡象。

SUB Main()
    # 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 給出毫秒暫停
    # 圖片之間。
    # 比較的變化就是目前卡的號碼。例子不會改變世界上的任何事情，也不會等待
    # 無限。這一秒鐘內的事件可能會被錯過。

    VAR before = UO.WorldNum()
    WAIT(1000)
    VAR after = UO.WorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
- 比較的變化就是目前卡的號碼。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

---

[ru](API-UO-WorldNum) · [en](API-UO-WorldNum-en) · [uk](API-UO-WorldNum-uk) · [de](API-UO-WorldNum-de) · [fr](API-UO-WorldNum-fr) · [it](API-UO-WorldNum-it) · [es](API-UO-WorldNum-es) · [zh-tw](API-UO-WorldNum-zh-tw) · [ja](API-UO-WorldNum-ja) · [ko](API-UO-WorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
