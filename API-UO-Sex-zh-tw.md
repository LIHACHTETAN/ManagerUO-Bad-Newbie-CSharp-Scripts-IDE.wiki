# UO.Sex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端模型中讀取性別和種族代碼。

## 完整語法

```text
UO.Sex() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer - 相容代碼： 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female。也沒有人物 0，所以檢查可用性 Exists(self）。這並不容易 Boolean female.

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

從客戶端模型中讀取性別和種族代碼。

報名表：
```text
UO.Sex() -> Any
```

讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。

測試片段C#：
```csharp
case "sex": return new InjectionValue(bridge.Sex);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer - 相容代碼： 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female。也沒有人物 0，所以檢查可用性 Exists(self）。這並不容易 Boolean female.


## 範例

### 显示角色的当前值

```vb
# 显示角色的当前值
#
# 從客戶端模型中讀取性別和種族代碼。
#
# Integer - 相容代碼： 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male，5=gargoyle female。沒有字元也為 0，因此請檢查 Exists(self) 的可用性。
# 這不是簡單的Boolean female。

SUB Main()
    # 不帶參數的呼叫指的是self。性別和種族代碼儲存在 value 中。
    # STR 轉換數位輸出，不改變結果的意義。

    VAR value = UO.Sex()
    UO.Print('Sex: ' + STR(value))
END SUB
```

**參數與執行說明:**

- 不帶參數的呼叫指的是self。性別和種族代碼儲存在 value 中。
- STR 轉換數位輸出，不改變結果的意義。

### 應用程式驗證中的使用價值

```vb
# 應用程式驗證中的使用價值
#
# 從客戶端模型中讀取性別和種族代碼。
#
# Integer - 相容代碼： 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male，5=gargoyle female。沒有字元也為 0，因此請檢查 Exists(self) 的可用性。
# 這不是簡單的Boolean female。

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。顯示計算中使用的性別和種族代碼
    # 或條件。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。字段保存服务器
    # 單位和限制如上所述。

    VAR value = UO.Sex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。性別和種族代碼用於所示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 一秒见变化

```vb
# 一秒见变化
#
# 從客戶端模型中讀取性別和種族代碼。
#
# Integer - 相容代碼： 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male，5=gargoyle female。沒有字元也為 0，因此請檢查 Exists(self) 的可用性。
# 這不是簡單的Boolean female。

SUB Main()
    # 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 給出毫秒暫停
    # 圖片之間。
    # 變化比較：性別和種族代碼。例子不會改變世界上的任何事情，也不會等待
    # 無限。這一秒鐘內的事件可能會被錯過。

    VAR before = UO.Sex()
    WAIT(1000)
    VAR after = UO.Sex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
- 變化比較：性別和種族代碼。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

---

[ru](API-UO-Sex) · [en](API-UO-Sex-en) · [uk](API-UO-Sex-uk) · [de](API-UO-Sex-de) · [fr](API-UO-Sex-fr) · [it](API-UO-Sex-it) · [es](API-UO-Sex-es) · [zh-tw](API-UO-Sex-zh-tw) · [ja](API-UO-Sex-ja) · [ko](API-UO-Sex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
