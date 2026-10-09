# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

啟用或停用客戶端天氣過濾器。

## 完整語法

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
```

## 參數

- `enabled` — 可選值：不含參數，則啟用過濾器； 0 關閉，非零 Integer 開啟。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 將標準化標誌寫入 runtime state 並將其傳遞給管理器。過濾器影響客戶端的處理；伺服器事件和其他日誌設定保持獨立。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

啟用或停用客戶端天氣過濾器。此階段稱為`SetWeatherFilter`。 `WeatherFilter` 的狀態被讀取或改變。將標準化標誌寫入 runtime state 並將其傳遞給管理器。過濾器影響客戶端的處理；伺服器事件和其他日誌設定保持獨立。

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

`SetWeatherFilter` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`SetWeatherFilter`。

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetWeatherFilter`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 不含參數啟用

```vb
# 不含參數啟用
#
# 啟用或停用客戶端天氣過濾器。
#
# Unit - 沒有回傳值。

SUB Main()
    # 零個參數意味著包含，而不是讀取。

    # 零個參數意味著包含，而不是讀取。
    UO.FilterWeather()
END SUB
```

**參數與執行說明:**

- 零個參數意味著包含，而不是讀取。

### 關閉

```vb
# 關閉
#
# 啟用或停用客戶端天氣過濾器。
#
# Unit - 沒有回傳值。

SUB Main()
    # 明確 0 關閉客戶端過濾器。

    # 明確 0 關閉客戶端過濾器。
    UO.FilterWeather(0)
END SUB
```

**參數與執行說明:**

- 明確 0 關閉客戶端過濾器。

### 打開然後關閉

```vb
# 打開然後關閉
#
# 啟用或停用客戶端天氣過濾器。
#
# Unit - 沒有回傳值。

SUB Main()
    # 過濾器開啟並明顯返回到關閉狀態。

    # 過濾器開啟並明顯返回到關閉狀態。
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**參數與執行說明:**

- 過濾器開啟並明顯返回到關閉狀態。

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
