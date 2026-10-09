# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將物件名稱解析為其 serial 並將 serial 格式化為 hex 字串。

## 完整語法

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## 參數

- `id` — 可選字串：標準別名、名稱 AddObject 或數字文字（十進位/hex）。如果沒有參數，則使用目前字元的 serial。

## 傳回值

"0x40001234" 形式的 String 是唯一的 serial/ID 對象，0x 後面有 8 個 hex 數字。未解析的名稱由 "0x00000000" 給出。這不是type。即使沒有載入此類對象，數位文字也會被格式化；GetSerial 本身不檢查 Exists。

## 行為

- 別名是從目前的腳本/客戶端狀態讀取。如果別名隨後指向不同的對象，則儲存的字串 serial 不會自動變更。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetSerial

將物件名稱解析為其 serial 並將 serial 格式化為 hex 字串。別名是從目前的腳本/客戶端狀態讀取。如果別名隨後指向另一個對象，則儲存的字串 serial 不會自動變更。

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetSerial`.

#### 2. GetSerial

`GetSerial` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetSerial`.

外部指令的結果："0x40001234" 形式的 String - 唯一的 serial/ID 對象，0x 後八個 hex 數字。未解析的名稱由 "0x00000000" 給出。這不是type。即使沒有載入此類對象，數位文字也會被格式化；GetSerial 本身不檢查 Exists。


## 範例

### 取得 ID 你的角色

```vb
# 取得 ID 你的角色
#
# 將物件名稱解析為其 serial 並將 serial 格式化為 hex 字串。
#
# "0x40001234" 形式的 String 是唯一的 serial/ID 對象，0x 後面有 8 個 hex 數字。未解析的名稱由 "0x00000000"
# 給出。這不是type。即使沒有載入此類對象，數位文字也會被格式化；GetSerial 本身不檢查 Exists。

SUB Main()
    # 沒有參數，選擇self。
    # serial - hex-字串。值 0x00000000 表示缺少 serial 字元。

    # 沒有參數，選擇self。
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**參數與執行說明:**

- 沒有參數，選擇self。
- serial - hex-字串。值 0x00000000 表示缺少 serial 字元。

### 使用您選擇的姓氏是安全的

```vb
# 使用您選擇的姓氏是安全的
#
# 將物件名稱解析為其 serial 並將 serial 格式化為 hex 字串。
#
# "0x40001234" 形式的 String 是唯一的 serial/ID 對象，0x 後面有 8 個 hex 數字。未解析的名稱由 "0x00000000"
# 給出。這不是type。即使沒有載入此類對象，數位文字也會被格式化；GetSerial 本身不檢查 Exists。

SUB Main()
    # id="lasttarget" 解析為最後一個目標的 serial。
    # Exists 檢查物件是否存在，GetName 讀取客戶端已知的名稱。

    # id="lasttarget" 解析為最後一個目標的 serial。
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**參數與執行說明:**

- id="lasttarget" 解析為最後一個目標的 serial。
- Exists 檢查物件是否存在，GetName 讀取客戶端已知的名稱。

### 比較數字表示

```vb
# 比較數字表示
#
# 將物件名稱解析為其 serial 並將 serial 格式化為 hex 字串。
#
# "0x40001234" 形式的 String 是唯一的 serial/ID 對象，0x 後面有 8 個 hex 數字。未解析的名稱由 "0x00000000"
# 給出。這不是type。即使沒有載入此類對象，數位文字也會被格式化；GetSerial 本身不檢查 Exists。

SUB Main()
    # id 是十進位 serial 1073746484 的字串。
    # 結果 0x40001234 顯示格式。這是一個數字的例子，它不會創造一個對象，也不保證它的存在。

    # id 是十進位 serial 1073746484 的字串。
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**參數與執行說明:**

- id 是十進位 serial 1073746484 的字串。
- 結果 0x40001234 顯示格式。這是一個數字的例子，它不會創造一個對象，也不保證它的存在。

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
