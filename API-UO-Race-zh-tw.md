# UO.Race

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端模型讀取角色的種族。

## 完整語法

```text
UO.Race() -> Any
```

## 參數

沒有參數。

## 傳回值

根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

從客戶端模型讀取角色的種族。

報名表：
```text
UO.Race() -> Any
```

讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。

測試片段C#：
```csharp
case "race": return new InjectionValue(bridge.Race);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。


## 範例

### 显示角色的当前值

```vb
# 显示角色的当前值
#
# 從客戶端模型讀取角色的種族。
#
# Integer - 1=human、2=elf、3=gargoyle 根據客戶型號。 0表示無負載
# 性格。這不是 body/graphic 也不是 serial。

SUB Main()
    # 不帶參數的呼叫指的是self。角色的種族保存在value中。
    # STR 轉換數位輸出，不改變結果的意義。

    VAR value = UO.Race()
    UO.Print('Race: ' + STR(value))
END SUB
```

**參數與執行說明:**

- 不帶參數的呼叫指的是self。角色的種族保存在value中。
- STR 轉換數位輸出，不改變結果的意義。

### 應用程式驗證中的使用價值

```vb
# 應用程式驗證中的使用價值
#
# 從客戶端模型讀取角色的種族。
#
# Integer - 1=human、2=elf、3=gargoyle 根據客戶型號。 0表示無負載
# 性格。這不是 body/graphic 也不是 serial。

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。顯示的計算中使用了角色的種族
    # 或條件。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。字段保存服务器
    # 單位和限制如上所述。

    VAR value = UO.Race()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。角色的種族用於顯示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 一秒见变化

```vb
# 一秒见变化
#
# 從客戶端模型讀取角色的種族。
#
# Integer - 1=human、2=elf、3=gargoyle 根據客戶型號。 0表示無負載
# 性格。這不是 body/graphic 也不是 serial。

SUB Main()
    # 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 給出毫秒暫停
    # 圖片之間。
    # 變化比較：性格種族。榜樣不會改變世界上的任何事情，也不會無止盡地等待。
    # 這一秒鐘內的事件可能會被錯過。

    VAR before = UO.Race()
    WAIT(1000)
    VAR after = UO.Race()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
- 變化比較：性格種族。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

---

[ru](API-UO-Race) · [en](API-UO-Race-en) · [uk](API-UO-Race-uk) · [de](API-UO-Race-de) · [fr](API-UO-Race-fr) · [it](API-UO-Race-it) · [es](API-UO-Race-es) · [zh-tw](API-UO-Race-zh-tw) · [ja](API-UO-Race-ja) · [ko](API-UO-Race-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
