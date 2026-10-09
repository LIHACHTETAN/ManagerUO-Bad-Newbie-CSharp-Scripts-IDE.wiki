# UO.FixTalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印一則通知，表示不再需要舊版機客戶端補丁 FixTalk ClassicUO。

## 完整語法

```text
UO.FixTalk() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- ExecuteLegacyManualAlias分支僅呼叫SystemMessage。它不糾正運動、語音、容器或網路協定。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

列印一則通知，表示不再需要舊版機客戶端補丁 FixTalk ClassicUO。 ExecuteLegacyManualAlias分支僅呼叫SystemMessage。它不糾正運動、語音、容器或網路協定。

```csharp
case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 相容性聲明

```vb
# 相容性聲明
#
# 列印一則通知，表示不再需要舊版機客戶端補丁 FixTalk ClassicUO。
#
# Unit - 沒有回傳值。

SUB Main()
    # 該訊息描述了不需要舊補丁。

    # 該訊息描述了不需要舊補丁。
    UO.FixTalk()
END SUB
```

**參數與執行說明:**

- 該訊息描述了不需要舊補丁。

### 呼叫程式

```vb
# 呼叫程式
#
# 列印一則通知，表示不再需要舊版機客戶端補丁 FixTalk ClassicUO。
#
# Unit - 沒有回傳值。

SUB CompatibilityNotice()
    # 相容的調用僅列印一條訊息。
    UO.FixTalk()
END SUB

SUB Main()
    # 相容性程式不會改變遊戲世界。

    CompatibilityNotice()
END SUB
```

**參數與執行說明:**

- 相容性程式不會改變遊戲世界。

### 腳本的繼續

```vb
# 腳本的繼續
#
# 列印一則通知，表示不再需要舊版機客戶端補丁 FixTalk ClassicUO。
#
# Unit - 沒有回傳值。

SUB Main()
    # 診斷訊息出現後，繼續執行。

    # 診斷訊息出現後，繼續執行。
    UO.FixTalk()
    UO.Print('continued')
END SUB
```

**參數與執行說明:**

- 診斷訊息出現後，繼續執行。

---

[ru](API-UO-FixTalk) · [en](API-UO-FixTalk-en) · [uk](API-UO-FixTalk-uk) · [de](API-UO-FixTalk-de) · [fr](API-UO-FixTalk-fr) · [it](API-UO-FixTalk-it) · [es](API-UO-FixTalk-es) · [zh-tw](API-UO-FixTalk-zh-tw) · [ja](API-UO-FixTalk-ja) · [ko](API-UO-FixTalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
