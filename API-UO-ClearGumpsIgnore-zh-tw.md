# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除兩組被忽略的 gump、ID 和 gump、serial、runtime。

## 完整語法

```text
UO.ClearGumpsIgnore() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 不關窗戶。清除後，GetGumpInfo 可以再次傳回先前忽略的 gump 的快照。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

清除兩組被忽略的 gump ID 和 gump serial runtime。 `IgnoredGumpIds`、`IgnoredGumpSerials` 的狀態被讀取或改變。不關窗戶。清除後，GetGumpInfo 可以再次傳回先前忽略的 gump 的快照。

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 清除兩組被忽略的 gump、ID 和 gump、serial、runtime。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除兩組被忽略的 gump、ID 和 gump、serial、runtime。

    # 清除兩組被忽略的 gump、ID 和 gump、serial、runtime。
    UO.ClearGumpsIgnore()
END SUB
```

**參數與執行說明:**

- 清除兩組被忽略的 gump、ID 和 gump、serial、runtime。

### 設定後清除

```vb
# 設定後清除
#
# 清除兩組被忽略的 gump、ID 和 gump、serial、runtime。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除已新增的忽略規則。

    # 刪除已新增的忽略規則。
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**參數與執行說明:**

- 刪除已新增的忽略規則。

### 重新清洗

```vb
# 重新清洗
#
# 清除兩組被忽略的 gump、ID 和 gump、serial、runtime。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
