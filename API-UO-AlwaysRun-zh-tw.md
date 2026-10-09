# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取或變更目前設定檔 ClassicUO 的恆定運作設定。

## 完整語法

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## 參數

- `enabled` — `0` 禁止恆速運轉；任何非零值都會開啟。

## 傳回值

如果啟用該設置，則不帶參數的形式返回 `1`，否則返回 `0`。帶參數的形式傳回 `Unit`。

## 行為

- 該值是從目前設定檔中讀取的。安裝更改 `AlwaysRun` 並儲存目前設定檔。如果沒有活動設定文件，getter 將傳回 `0`，而 setter 會向用戶端日誌報告錯誤，並且不會變更設定。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. AlwaysRun

讀取或變更目前 ClassicUO 設定檔的恆定運作設定。此階段稱為`AlwaysRun`。該值是從目前設定檔中讀取的。安裝會變更 `AlwaysRun` 並儲存目前設定檔。如果沒有活動設定文件，getter 將傳回 `0`，而 setter 會向用戶端日誌報告錯誤，並且不會變更設定。

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `AlwaysRun`.

#### 2. AlwaysRun

`AlwaysRun` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`AlwaysRun`。

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `AlwaysRun`.

#### 3. AlwaysRun

`AlwaysRun` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AlwaysRun`.

#### 4. AlwaysRun

`AlwaysRun` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AlwaysRun`.

外部指令摘要：若設定啟用，不帶參數的形式傳回 `1`，否則回傳 `0`。帶參數的形式傳回 `Unit`。


## 範例

### 讀取設定； 1 表示恆速運轉。

```vb
# 讀取設定； 1 表示恆速運轉。
#
# 讀取或變更目前設定檔 ClassicUO 的恆定運作設定。
#
# 如果啟用該設置，則不帶參數的形式返回 `1`，否則返回 `0`。帶參數的形式傳回 `Unit`。

SUB Main()
    # 讀取設定； 1 表示恆速運轉。

    # 讀取設定； 1 表示恆速運轉。
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**參數與執行說明:**

- 讀取設定； 1 表示恆速運轉。

### 啟用持續運行並儲存目前設定檔設定。

```vb
# 啟用持續運行並儲存目前設定檔設定。
#
# 讀取或變更目前設定檔 ClassicUO 的恆定運作設定。
#
# 如果啟用該設置，則不帶參數的形式返回 `1`，否則返回 `0`。帶參數的形式傳回 `Unit`。

SUB Main()
    # 啟用持續運行並儲存目前設定檔設定。

    # 啟用持續運行並儲存目前設定檔設定。
    UO.AlwaysRun(1)
END SUB
```

**參數與執行說明:**

- 啟用持續運行並儲存目前設定檔設定。

### 僅在當前啟用時才停用持續運行。

```vb
# 僅在當前啟用時才停用持續運行。
#
# 讀取或變更目前設定檔 ClassicUO 的恆定運作設定。
#
# 如果啟用該設置，則不帶參數的形式返回 `1`，否則返回 `0`。帶參數的形式傳回 `Unit`。

SUB Main()
    # 僅在當前啟用時才停用持續運行。

    # 僅在當前啟用時才停用持續運行。
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**參數與執行說明:**

- 僅在當前啟用時才停用持續運行。

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
