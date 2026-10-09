# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取有關正在運行的客戶端的簡要資訊。

## 完整語法

```text
UO.ClientInfo() -> Array
```

## 參數

沒有參數。

## 傳回值

三個String中的Array：[0] - 產品名稱，[1] - 運行客戶端的版本，[2] - 客戶端目錄。索引以 0 開頭。這不是字串 JSON 或字典。

## 行為

- 資料從 RuntimeProductName、RuntimeProductVersion 和 ClientPath 讀取。該命令不會更改任何內容，也不會將任何內容傳送到伺服器。
- 在通用輔助函數中進行索引之前使用 GetArrayLength。不要將客戶端資訊與角色統計資料或伺服器版本混淆。
- 讀取目前客戶端ClassicUO的資訊。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

按給定順序讀取 bridge 的三個屬性。

建立一個包含三個字串 InjectionValue 的新陣列。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

此函數不會列出已安裝的插件、電腦硬體或可用的腳本。


## 範例

### 讀取所有三個字段

```vb
# 讀取所有三個字段
#
# 讀取有關正在運行的客戶端的簡要資訊。
#
# 三個String中的Array：[0] - 產品名稱，[1] - 運行客戶端的版本，[2] - 客戶端目錄。索引以 0 開頭。這不是字串 JSON 或字典。

SUB Main()
    # 0 - 產品，1 - 版本，2 - 目錄。啟動時取得版本值；在範例中它不是固定的。

    # 0 - 產品，1 - 版本，2 - 目錄。啟動時取得版本值；在範例中它不是固定的。
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**參數與執行說明:**

- 0 - 產品，1 - 版本，2 - 目錄。啟動時取得版本值；在範例中它不是固定的。

### 循環遍歷數組

```vb
# 循環遍歷數組
#
# 讀取有關正在運行的客戶端的簡要資訊。
#
# 三個String中的Array：[0] - 產品名稱，[1] - 運行客戶端的版本，[2] - 客戶端目錄。索引以 0 開頭。這不是字串 JSON 或字典。

SUB Main()
    # GetArrayLength 傳回欄位數。最後一個有效索引等於長度減去1。

    # GetArrayLength 傳回欄位數。最後一個有效索引等於長度減去1。
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- GetArrayLength 傳回欄位數。最後一個有效索引等於長度減去1。

### 取得客戶端簽名的完整功能

```vb
# 取得客戶端簽名的完整功能
#
# 讀取有關正在運行的客戶端的簡要資訊。
#
# 三個String中的Array：[0] - 產品名稱，[1] - 運行客戶端的版本，[2] - 客戶端目錄。索引以 0 開頭。這不是字串 JSON 或字典。

SUB Main()
    # ClientCaption 傳回標題和版本的字串。原來的數組沒有改變。

    # ClientCaption 傳回標題和版本的字串。原來的數組沒有改變。
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**參數與執行說明:**

- ClientCaption 傳回標題和版本的字串。原來的數組沒有改變。

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
