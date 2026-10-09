# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶端的全域設定中讀取配置的伺服器位址。

## 完整語法

```text
UO.GameServerIPString() -> Any
```

## 參數

沒有參數。

## 傳回值

String - Settings.GlobalSettings.IP 或空字串（如果沒有值）。

## 行為

- 目前bridge中的GameServerAddress讀取全域設定IP。這不是DNS/網路請求，也不是檢查實際peer的位址；管理器會話可以有自己的連線參數。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

從客戶端的全域設定中讀取配置的伺服器位址。目前bridge中的GameServerAddress讀取全域設定IP。這不是DNS/網路請求，也不是檢查實際peer的位址；管理器會話可以有自己的連線參數。

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令的結果：String - Settings.GlobalSettings.IP 或如果沒有值則為空字串。


## 範例

### 讀取位址

```vb
# 讀取位址
#
# 從客戶端的全域設定中讀取配置的伺服器位址。
#
# String - Settings.GlobalSettings.IP 或空字串（如果沒有值）。

SUB Main()
    # 返回目前全域設定 IP。

    # 返回目前全域設定 IP。
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**參數與執行說明:**

- 返回目前全域設定 IP。

### 檢查空地址

```vb
# 檢查空地址
#
# 從客戶端的全域設定中讀取配置的伺服器位址。
#
# String - Settings.GlobalSettings.IP 或空字串（如果沒有值）。

SUB Main()
    # 空白值表示沒有配置，也不是測量到的網路故障。

    # 空白值表示沒有配置，也不是測量到的網路故障。
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**參數與執行說明:**

- 空白值表示沒有配置，也不是測量到的網路故障。

### 保存照片

```vb
# 保存照片
#
# 從客戶端的全域設定中讀取配置的伺服器位址。
#
# String - Settings.GlobalSettings.IP 或空字串（如果沒有值）。

SUB Main()
    # 該變數儲存第一次呼叫獲得的字串。

    # 該變數儲存第一次呼叫獲得的字串。
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**參數與執行說明:**

- 該變數儲存第一次呼叫獲得的字串。

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
