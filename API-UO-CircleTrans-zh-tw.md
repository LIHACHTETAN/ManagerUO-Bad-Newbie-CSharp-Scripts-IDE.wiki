# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取或更改活動設定檔的透明度圓設定。

## 完整語法

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## 參數

- `enabled` — Integer：0 停用，任何非零值啟用。如果沒有參數，則設定是唯讀的。

## 傳回值

不含參數 Integer 1/0；帶參數的形式傳回 Unit。

## 行為

- 在沒有設定檔的情況下讀取給予 0。沒有設定檔的條目會列印錯誤；如果有設定文件，則更改 UseCircleOfTransparency 並儲存設定檔。這是客戶端的視覺客製化。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. CircleTrans

讀取或更改活動設定檔的透明度圓設定。此階段稱為`CircleTrans`。在沒有設定檔的情況下讀取給予 0。沒有設定檔的條目會列印錯誤；如果有設定文件，則更改 UseCircleOfTransparency 並儲存設定檔。這是客戶端的視覺客製化。

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CircleTrans`.

#### 2. CircleTrans

`CircleTrans` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`CircleTrans`。

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CircleTrans`.

#### 3. CircleTrans

`CircleTrans` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CircleTrans`.

#### 4. CircleTrans

`CircleTrans` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CircleTrans`.

外部指令結果：不含參數 Integer 1/0；有參數的形式傳回 Unit。


## 範例

### 讀取設定

```vb
# 讀取設定
#
# 讀取或更改活動設定檔的透明度圓設定。
#
# 不含參數 Integer 1/0；帶參數的形式傳回 Unit。

SUB Main()
    # 閱讀不會改變個人資料。

    # 閱讀不會改變個人資料。
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**參數與執行說明:**

- 閱讀不會改變個人資料。

### 啟用透明度

```vb
# 啟用透明度
#
# 讀取或更改活動設定檔的透明度圓設定。
#
# 不含參數 Integer 1/0；帶參數的形式傳回 Unit。

SUB Main()
    # 錄音時透明圈保持開啟。

    # 錄音時透明圈保持開啟。
    UO.CircleTrans(1)
END SUB
```

**參數與執行說明:**

- 錄音時透明圈保持開啟。

### 恢復之前的值

```vb
# 恢復之前的值
#
# 讀取或更改活動設定檔的透明度圓設定。
#
# 不含參數 Integer 1/0；帶參數的形式傳回 Unit。

SUB Main()
    # 臨時更改設定後，將恢復已儲存的標誌。

    # 臨時更改設定後，將恢復已儲存的標誌。
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**參數與執行說明:**

- 臨時更改設定後，將恢復已儲存的標誌。

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
