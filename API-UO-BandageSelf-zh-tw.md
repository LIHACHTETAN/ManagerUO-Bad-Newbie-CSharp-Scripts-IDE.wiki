# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將角色放置為 wait-target 並使用從背包中選擇的 `0x0E21` 類型的繃帶。該操作由客戶端發送並由伺服器非同步執行。

## 完整語法

```text
UO.BandageSelf() -> Unit
```

## 參數

沒有參數。

## 傳回值

`Unit`。此方法不回到治療狀態，也不等待包紮完成。

## 行為

- Runtime 將目標設定為 `Self`，然後在背包中搜尋與任何 hue 最接近的 `0x0E21` 類型物品並使用它。如果未找到繃帶，搜尋會將其報告到系統日誌；搜尋結果不會返回呼叫腳本。治療的可能性和結果取決於角色的伺服器狀態。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BandageSelf

將角色放置為 wait-target 並使用從背包中選擇的 `0x0E21` 類型繃帶。該操作由客戶端發送並由伺服器非同步執行。 Runtime 將目標設定為 `Self`，然後在背包中搜尋與任何 hue 最接近的 `0x0E21` 類型物品並使用它。如果未找到繃帶，搜尋會將其報告到系統日誌；搜尋結果不會返回呼叫腳本。治療的可能性和結果取決於角色的伺服器狀態。

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BandageSelf`.

外部指令結果：`Unit`。此方法不回到治療狀態，也不等待包紮完成。


## 範例

### 使用背包中找到的繃帶為自己身上一次。

```vb
# 使用背包中找到的繃帶為自己身上一次。
#
# 將角色放置為 wait-target 並使用從背包中選擇的 `0x0E21` 類型的繃帶。該操作由客戶端發送並由伺服器非同步執行。
#
# `Unit`。此方法不回到治療狀態，也不等待包紮完成。

SUB Main()
    # 使用背包中找到的繃帶為自己身上一次。

    # 使用背包中找到的繃帶為自己身上一次。
    UO.BandageSelf()
END SUB
```

**參數與執行說明:**

- 使用背包中找到的繃帶為自己身上一次。

### 首先檢查連接，然後調度操作；呼叫不等待治療結束。

```vb
# 首先檢查連接，然後調度操作；呼叫不等待治療結束。
#
# 將角色放置為 wait-target 並使用從背包中選擇的 `0x0E21` 類型的繃帶。該操作由客戶端發送並由伺服器非同步執行。
#
# `Unit`。此方法不回到治療狀態，也不等待包紮完成。

SUB Main()
    # 首先檢查連接，然後調度操作；呼叫不等待治療結束。

    # 首先檢查連接，然後調度操作；呼叫不等待治療結束。
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**參數與執行說明:**

- 首先檢查連接，然後調度操作；呼叫不等待治療結束。

### 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。

```vb
# 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。
#
# 將角色放置為 wait-target 並使用從背包中選擇的 `0x0E21` 類型的繃帶。該操作由客戶端發送並由伺服器非同步執行。
#
# `Unit`。此方法不回到治療狀態，也不等待包紮完成。

SUB ApplyBandage()
    # 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。
    UO.BandageSelf()
END SUB

SUB Main()
    # 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。

    ApplyBandage()
END SUB
```

**參數與執行說明:**

- 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
