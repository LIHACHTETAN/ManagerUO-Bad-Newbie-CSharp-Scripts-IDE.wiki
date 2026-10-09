# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端模型讀取角色的種族。

## 完整語法

```text
UO.GetRace() -> Integer
```

## 參數

沒有參數。

## 傳回值

根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. RegisterCharacterGetterAliases

從客戶端模型讀取角色的種族。 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RegisterCharacterGetterAliases`.

#### 2. Invoke

從客戶端模型讀取角色的種族。 根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Invoke`.

外部指令的結果：根據客戶機型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。


## 範例

### 顯示角色的目前值

```vb
# 顯示角色的目前值
#
# 從客戶端模型讀取角色的種族。
#
# 根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。

SUB Main()
    # 不帶參數的呼叫指的是self。角色的種族保存在value中。
    # STR 轉換數位輸出，不改變結果的意義。

    # 不帶參數的呼叫指的是self。角色的種族保存在value中。
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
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
# 根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。

SUB Main()
    # 該值在沒有任何參數的情況下被讀取一次。角色的種族用於顯示的計算或條件。
    # 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

    # 該值在沒有任何參數的情況下被讀取一次。角色的種族用於顯示的計算或條件。
    VAR value = UO.GetRace()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**參數與執行說明:**

- 該值在沒有任何參數的情況下被讀取一次。角色的種族用於顯示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

### 一秒見變化

```vb
# 一秒見變化
#
# 從客戶端模型讀取角色的種族。
#
# 根據客戶型號，Integer - 1=human、2=elf、3=gargoyle。 0表示沒有載入字元。這不是 body/graphic 也不是 serial。

SUB Main()
    # 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
    # 變化比較：性格種族。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

    # 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 WAIT(1000) 在快照之間提供以毫秒為單位的暫停。
- 變化比較：性格種族。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
