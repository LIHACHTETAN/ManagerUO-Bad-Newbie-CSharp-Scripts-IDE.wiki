# UO.ClientProfilePath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回目前客戶端設定檔目錄。

## 完整語法

```text
UO.ClientProfilePath() -> String
```

## 參數

沒有參數。

## 傳回值

String — 目錄的路徑。這不是 Boolean，不是數組，也不是 ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

## 行為

- 讀取ProfileManager.ProfilePath；如果尚未選擇配置文件，則傳回空字串。通話本身不會建立設定文件，也不會傳輸設定。
- 此命令僅讀取路徑，不開啟、建立或儲存任何內容。不應假定尾部分隔符號；例如 helper 如果需要的話添加它。
- 名稱為遊戲/客戶端 API，拼寫為 UO。 ClientPath 傳回客戶端目錄，ClientProfilePath 返回活動設定檔目錄。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

選擇分支 ClientProfilePath 並讀取 bridge.CurrentProfilePath。

將路徑包裹在 InjectionValue 中，值為 String；沒有網路請求。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

讀取ProfileManager.ProfilePath；如果尚未選擇配置文件，則傳回空字串。通話本身不會建立設定文件，也不會傳輸設定。


## 範例

### 讀取路徑

```vb
# 讀取路徑
#
# 傳回目前客戶端設定檔目錄。
#
# String — 目錄的路徑。這不是 Boolean，不是數組，也不是 ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

SUB Main()
    # 沒有爭論。 folder - 字串；空值單獨處理。

    # 沒有爭論。 folder - 字串；空值單獨處理。
    VAR folder = UO.ClientProfilePath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**參數與執行說明:**

- 沒有爭論。 folder - 字串；空值單獨處理。

### 將客戶端資料夾與設定檔資料夾進行比較

```vb
# 將客戶端資料夾與設定檔資料夾進行比較
#
# 傳回目前客戶端設定檔目錄。
#
# String — 目錄的路徑。這不是 Boolean，不是數組，也不是 ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

SUB Main()
    # 這些資料夾有不同的用途。該腳本輸出這兩行，而不更改配置或設定檔。

    # 這些資料夾有不同的用途。該腳本輸出這兩行，而不更改配置或設定檔。
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**參數與執行說明:**

- 這些資料夾有不同的用途。該腳本輸出這兩行，而不更改配置或設定檔。

### 建構文件路徑的完整功能

```vb
# 建構文件路徑的完整功能
#
# 傳回目前客戶端設定檔目錄。
#
# String — 目錄的路徑。這不是 Boolean，不是數組，也不是 ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

SUB Main()
    # ChildPath 完整顯示：folder 是結果目錄，leaf 是檔案名稱。這是給定名稱的字串串聯，而不是通用路徑規範化器。
    # 檔案未被建立或讀取；首先，您可以檢查結果字串。

    VAR folder = UO.ClientProfilePath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # 僅您自己的檔名，例如 sample.json。
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**參數與執行說明:**

- ChildPath 完整顯示：folder 是結果目錄，leaf 是檔案名稱。這是給定名稱的字串串聯，而不是通用路徑規範化器。
- 檔案未被建立或讀取；首先，您可以檢查結果字串。

---

[ru](API-UO-ClientProfilePath) · [en](API-UO-ClientProfilePath-en) · [uk](API-UO-ClientProfilePath-uk) · [de](API-UO-ClientProfilePath-de) · [fr](API-UO-ClientProfilePath-fr) · [it](API-UO-ClientProfilePath-it) · [es](API-UO-ClientProfilePath-es) · [zh-tw](API-UO-ClientProfilePath-zh-tw) · [ja](API-UO-ClientProfilePath-ja) · [ko](API-UO-ClientProfilePath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
