# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回目前客戶端連線配置的四個欄位。

## 完整語法

```text
UO.ExtendedInfo() -> Any
```

## 參數

沒有參數。

## 傳回值

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## 行為

- 字段的順序是固定的。 ClientPath 和 CurrentProfilePath 是客戶端路徑。 GameServerAddress 和 GameServerPort 讀取全域 Settings.GlobalSettings.IP/Port：這是設定的位址，不檢查實際的 peer 管理器會話。此清單不包含密碼，也不提示伺服器輸入資訊。在選擇設定檔/連線之前可以使用空白值。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

傳回目前客戶端連線配置的四個欄位。字段的順序是固定的。 ClientPath 和 CurrentProfilePath 是客戶端路徑。 GameServerAddress 和 GameServerPort 讀取全域 Settings.GlobalSettings.IP/Port：這是設定的位址，不檢查實際的 peer 管理器會話。此清單不包含密碼，也不提示伺服器輸入資訊。在選擇設定檔/連線之前可以使用空白值。

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令結果：Array [ClientPath:String、CurrentProfilePath:String、GameServerAddress:String、GameServerPort:Integer]。


## 範例

### 輸出欄位

```vb
# 輸出欄位
#
# 傳回目前客戶端連線配置的四個欄位。
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 此陣列包含混合類型，因此使用 CStr。

    # 此陣列包含混合類型，因此使用 CStr。
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**參數與執行說明:**

- 此陣列包含混合類型，因此使用 CStr。

### 列印地址和連接埠

```vb
# 列印地址和連接埠
#
# 傳回目前客戶端連線配置的四個欄位。
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 索引 2 和 3 - 位址和連接埠。

    # 索引 2 和 3 - 位址和連接埠。
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**參數與執行說明:**

- 索引 2 和 3 - 位址和連接埠。

### 讀取設定檔路徑

```vb
# 讀取設定檔路徑
#
# 傳回目前客戶端連線配置的四個欄位。
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 1 索引是 CurrentProfilePath，而不是 ClientPath。

    # 1 索引是 CurrentProfilePath，而不是 ClientPath。
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**參數與執行說明:**

- 1 索引是 CurrentProfilePath，而不是 ClientPath。

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
