# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

兩個數字條件的邏輯異或。這不是位元 XOR 遮罩。

## 完整語法

```text
BasicXor(left:Any, right:Any) -> Integer
```

## 參數

- `left` — 數字 Integer/Decimal 或帶有有點和可選指數的數字字串，例如 "-1.25e2"。轉換與介面語言無關。無法辨識的字串 Unit、Array 和 Object 將轉換為 0。對於使用者輸入，首先檢查 IsNumeric。
- `right` — 數字 Integer/Decimal 或帶有有點和可選指數的數字字串，例如 "-1.25e2"。轉換與介面語言無關。無法辨識的字串 Unit、Array 和 Object 將轉換為 0。對於使用者輸入，首先檢查 IsNumeric。

## 傳回值

Integer 1 當兩個轉換後的參數之一恰好非零時。其他情況為0。 BasicXor(2,4)=0：兩個參數都為真，位元結果 6 不在這裡。

## 行為

- 它是在本地計算的，無需等待伺服器回應。
- Decimal 在該語言中儲存為 double：可能存在二進位算術錯誤。這不是十進制金融類型 .NET decimal。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BasicXor

兩個數字條件的邏輯異或。這不是位元 XOR 遮罩。它是在本地計算的，無需等待伺服器回應。 Decimal 在該語言中儲存為 double：可能存在二進位算術錯誤。這不是十進制金融類型 .NET decimal。

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicXor`.

當兩個轉換後的參數之一不為零時，外部指令的結果為：Integer 1。其他情況為0。 BasicXor(2,4)=0：兩個參數都為真，位元結果 6 不在這裡。


## 範例

### 一個真實的條件

```vb
# 一個真實的條件
#
# 兩個數字條件的邏輯異或。這不是位元 XOR 遮罩。
#
# Integer 1 當兩個轉換後的參數之一恰好非零時。其他情況為0。 BasicXor(2,4)=0：兩個參數都為真，位元結果 6 不在這裡。

SUB Main()
    # left=1 為真，right=0 為假。
    # 預期結果：1。 value 儲存回傳值；Print 只輸出它。

    # left=1 為真，right=0 為假。
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**參數與執行說明:**

- left=1 為真，right=0 為假。
- 預期結果：1。 value 儲存回傳值；Print 只輸出它。

### 兩個非零數

```vb
# 兩個非零數
#
# 兩個數字條件的邏輯異或。這不是位元 XOR 遮罩。
#
# Integer 1 當兩個轉換後的參數之一恰好非零時。其他情況為0。 BasicXor(2,4)=0：兩個參數都為真，位元結果 6 不在這裡。

SUB Main()
    # 這兩個值都被認為是正確的。
    # 預期結果：0。 value 儲存回傳值；Print 只輸出它。

    # 這兩個值都被認為是正確的。
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**參數與執行說明:**

- 這兩個值都被認為是正確的。
- 預期結果：0。 value 儲存回傳值；Print 只輸出它。

### 只允許一種模式

```vb
# 只允許一種模式
#
# 兩個數字條件的邏輯異或。這不是位元 XOR 遮罩。
#
# Integer 1 當兩個轉換後的參數之一恰好非零時。其他情況為0。 BasicXor(2,4)=0：兩個參數都為真，位元結果 6 不在這裡。

SUB Main()
    # left=buyMode 和 right=sellMode 是腳本標誌。
    # 兩個0或兩個非零落入ELSE；函數不會觸發買入或賣出。

    # left=buyMode 和 right=sellMode 是腳本標誌。
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**參數與執行說明:**

- left=buyMode 和 right=sellMode 是腳本標誌。
- 兩個0或兩個非零落入ELSE；函數不會觸發買入或賣出。

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
