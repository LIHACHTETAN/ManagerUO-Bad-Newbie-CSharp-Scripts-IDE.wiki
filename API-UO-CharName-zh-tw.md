# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀出角色的名字。

## 完整語法

```text
UO.CharName() -> Any
```

## 參數

沒有參數。

## 傳回值

String 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀出角色的名字。此階段稱為`GetName`。讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetName`.

外部指令的結果：String 是客戶端已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。


## 範例

### 登入後顯示文字

```vb
# 登入後顯示文字
#
# 讀出角色的名字。
#
# String 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。

SUB Main()
    # 沒有參數：讀取self。
    # 空字串被明確處理；這不是文字 "0"。

    # 沒有參數：讀取self。
    VAR text = UO.CharName()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- 沒有參數：讀取self。
- 空字串被明確處理；這不是文字 "0"。

### 新增文字到日誌訊息

```vb
# 新增文字到日誌訊息
#
# 讀出角色的名字。
#
# String 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。

SUB Main()
    # 您的字元被讀取，值被儲存為一行。
    # + 運算子連接字串；此結果不需要 STR。

    # 您的字元被讀取，值被儲存為一行。
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**參數與執行說明:**

- 您的字元被讀取，值被儲存為一行。
- + 運算子連接字串；此結果不需要 STR。

### 比較兩張照片

```vb
# 比較兩張照片
#
# 讀出角色的名字。
#
# String 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 也不是設定檔路徑。遊戲名稱/標題不是根據IDE語言翻譯的。

SUB Main()
    # 兩個呼叫均指 self；WAIT 設定暫停 1000 毫秒。
    # 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

    # 兩個呼叫均指 self；WAIT 設定暫停 1000 毫秒。
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**參數與執行說明:**

- 兩個呼叫均指 self；WAIT 設定暫停 1000 毫秒。
- 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
