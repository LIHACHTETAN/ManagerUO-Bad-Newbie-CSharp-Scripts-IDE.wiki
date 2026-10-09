# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將字串條目新增至 BASIC runtime 狀態的 legacy 清單 `AddDir` 中。在當前的實作中，這不是移動命令或字元方向的改變。

## 完整語法

```text
UO.AddDir(directions:Any) -> Unit
```

## 參數

- `directions` — 儲存在 legacy 清單中的字串。該值的含義和格式取決於使用它的兼容腳本。

## 傳回值

`Unit`。新增的條目並不是對變動的確認。

## 行為

- 該值被加入到目前狀態runtime的清單`AddDir`中。該呼叫本身不傳輸運動資料包，不移動角色，並且沒有記錄的公共 getter 用於讀取此列表。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將字串條目新增至 BASIC runtime 狀態的 legacy 清單 `AddDir` 中。在當前的實作中，這不是移動命令或字元方向的改變。該值被加入到目前狀態runtime的清單`AddDir`中。該呼叫本身不傳輸運動資料包，不移動角色，並且沒有記錄的公共 getter 用於讀取此列表。

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令結果：`Unit`。新增的條目並不是對變動的確認。


## 範例

### 將方向儲存為相容的 legacy 條目，而不移動角色。

```vb
# 將方向儲存為相容的 legacy 條目，而不移動角色。
#
# 將字串條目新增至 BASIC runtime 狀態的 legacy 清單 `AddDir` 中。在當前的實作中，這不是移動命令或字元方向的改變。
#
# `Unit`。新增的條目並不是對變動的確認。

SUB Main()
    # 將方向儲存為相容的 legacy 條目，而不移動角色。

    # 將方向儲存為相容的 legacy 條目，而不移動角色。
    UO.AddDir('E')
END SUB
```

**參數與執行說明:**

- 將方向儲存為相容的 legacy 條目，而不移動角色。

### 將變數中的值傳遞到 legacy 清單 AddDir。

```vb
# 將變數中的值傳遞到 legacy 清單 AddDir。
#
# 將字串條目新增至 BASIC runtime 狀態的 legacy 清單 `AddDir` 中。在當前的實作中，這不是移動命令或字元方向的改變。
#
# `Unit`。新增的條目並不是對變動的確認。

SUB Main()
    # 將變數中的值傳遞到 legacy 清單 AddDir。

    # 將變數中的值傳遞到 legacy 清單 AddDir。
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**參數與執行說明:**

- 將變數中的值傳遞到 legacy 清單 AddDir。

### 每次呼叫都會在 runtime 狀態中新增另一個字串條目。

```vb
# 每次呼叫都會在 runtime 狀態中新增另一個字串條目。
#
# 將字串條目新增至 BASIC runtime 狀態的 legacy 清單 `AddDir` 中。在當前的實作中，這不是移動命令或字元方向的改變。
#
# `Unit`。新增的條目並不是對變動的確認。

SUB AddLegacyDirection(entry AS String)
    # 每次呼叫都會在 runtime 狀態中新增另一個字串條目。
    UO.AddDir(entry)
END SUB

SUB Main()
    # 每次呼叫都會在 runtime 狀態中新增另一個字串條目。
    # 輔助程序也不發送運動命令。

    # 輔助程序也不發送運動命令。
    AddLegacyDirection('W')
END SUB
```

**參數與執行說明:**

- 每次呼叫都會在 runtime 狀態中新增另一個字串條目。
- 輔助程序也不發送運動命令。

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
