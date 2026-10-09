# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除自動購買和出售活動設定檔的規則。

## 完整語法

```text
UO.ClearShopList() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 清除 BackNewbieAutoBuyRules 和 BackNewbieAutoSellRules，停用常規 AutoBuy/AutoSell，更新 OptionsGump 並儲存設定檔。戰利品清單不變；缺少設定檔會產生空操作。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除自動購買和出售活動設定檔的規則。此階段稱為`ClearAutoShopRules`。清除 BackNewbieAutoBuyRules 和 BackNewbieAutoSellRules，停用常規 AutoBuy/AutoSell，更新 OptionsGump 並儲存設定檔。戰利品清單不變；缺少設定檔會產生空操作。

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

`ClearAutoShopRules` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearAutoShopRules`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 刪除自動購買和出售活動設定檔的規則。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除自動購買和出售活動設定檔的規則。

    # 刪除自動購買和出售活動設定檔的規則。
    UO.ClearShopList()
END SUB
```

**參數與執行說明:**

- 刪除自動購買和出售活動設定檔的規則。

### 設定後清除

```vb
# 設定後清除
#
# 刪除自動購買和出售活動設定檔的規則。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除購買繃帶的規則以及其他交易規則。

    # 刪除購買繃帶的規則以及其他交易規則。
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**參數與執行說明:**

- 刪除購買繃帶的規則以及其他交易規則。

### 重新清洗

```vb
# 重新清洗
#
# 刪除自動購買和出售活動設定檔的規則。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
