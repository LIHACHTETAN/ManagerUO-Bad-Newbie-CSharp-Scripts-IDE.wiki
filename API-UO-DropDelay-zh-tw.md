# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取或變更項目傳輸所使用的 GrabDelay runtime 延遲。

## 完整語法

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## 參數

- `value` — 可選擇毫秒延遲；bridge 限制為 50..10000。

## 傳回值

不含參數 Integer 與目前 GrabDelay。條目表單傳回 Unit，儘管兩個表單的元資料都包含 Any。

## 行為

- SetDropDelay和GetDropDelay使用State.GrabDelay。此設定指定客戶端傳輸延遲，而不是由伺服器確認傳輸完成。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取或變更項目傳輸所使用的 GrabDelay runtime 延遲。此階段呼叫`SetDropDelay`、`GetDropDelay`。 SetDropDelay和GetDropDelay使用State.GrabDelay。此設定指定客戶端傳輸延遲，而不是由伺服器確認傳輸完成。

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

`SetDropDelay` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `GrabDelay` 的狀態被讀取或改變。

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetDropDelay`.

#### 3. GetDropDelay

`GetDropDelay` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `GrabDelay` 的狀態被讀取或改變。

```csharp
public int GetDropDelay() => State.GrabDelay;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetDropDelay`.

外部指令的結果：不含參數 Integer，目前為 GrabDelay。條目表單傳回 Unit，儘管兩個表單的元資料都包含 Any。


## 範例

### 讀取延遲

```vb
# 讀取延遲
#
# 讀取或變更項目傳輸所使用的 GrabDelay runtime 延遲。
#
# 不含參數 Integer 與目前 GrabDelay。條目表單傳回 Unit，儘管兩個表單的元資料都包含 Any。

SUB Main()
    # 讀取返回毫秒。

    # 讀取返回毫秒。
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**參數與執行說明:**

- 讀取返回毫秒。

### 設定延遲

```vb
# 設定延遲
#
# 讀取或變更項目傳輸所使用的 GrabDelay runtime 延遲。
#
# 不含參數 Integer 與目前 GrabDelay。條目表單傳回 Unit，儘管兩個表單的元資料都包含 Any。

SUB Main()
    # 該條目設定 250 ms。

    # 該條目設定 250 ms。
    UO.DropDelay(250)
END SUB
```

**參數與執行說明:**

- 該條目設定 250 ms。

### 下邊框

```vb
# 下邊框
#
# 讀取或變更項目傳輸所使用的 GrabDelay runtime 延遲。
#
# 不含參數 Integer 與目前 GrabDelay。條目表單傳回 Unit，儘管兩個表單的元資料都包含 Any。

SUB Main()
    # 零限制為 50 ms，之後恢復先前的值。

    # 零限制為 50 ms，之後恢復先前的值。
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**參數與執行說明:**

- 零限制為 50 ms，之後恢復先前的值。

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
