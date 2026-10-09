# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將傳遞的值加入BASIC runtime狀態的legacy列表`AddRecall`中。在當前的實作中，呼叫不使用書籍，也不會觸發瞬移。

## 完整語法

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## 參數

- `bookSerial` — 相容腳本儲存為 legacy 清單條目的識別碼值。 Runtime 將傳遞的值序列化為字串。

## 傳回值

`Unit`。該呼叫不會傳回結果，也不會確認該書是否存在。

## 行為

- 該值被加入到目前狀態runtime的清單`AddRecall`中。在ClassicUO中，這個compatibility-list本身不發送遊戲指令，也沒有文件公開的getter可供讀取。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將傳遞的值加入BASIC runtime狀態的legacy列表`AddRecall`中。在當前的實作中，呼叫不使用書籍，也不會觸發瞬移。該值被加入到目前狀態runtime的清單`AddRecall`中。在ClassicUO中，這個compatibility-list本身並不會發送遊戲指令，也沒有記錄的公共getter可供讀取。

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令結果：`Unit`。該呼叫不會傳回結果，也不會確認該書是否存在。


## 範例

### 將值儲存為compatibility數據，不運行Recall。

```vb
# 將值儲存為compatibility數據，不運行Recall。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddRecall`中。在當前的實作中，呼叫不使用書籍，也不會觸發瞬移。
#
# `Unit`。該呼叫不會傳回結果，也不會確認該書是否存在。

SUB Main()
    # 將值儲存為compatibility數據，不運行Recall。

    # 將值儲存為compatibility數據，不運行Recall。
    UO.AddRecall('0x40012345')
END SUB
```

**參數與執行說明:**

- 將值儲存為compatibility數據，不運行Recall。

### 透過字串變數傳遞標識符。

```vb
# 透過字串變數傳遞標識符。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddRecall`中。在當前的實作中，呼叫不使用書籍，也不會觸發瞬移。
#
# `Unit`。該呼叫不會傳回結果，也不會確認該書是否存在。

SUB Main()
    # 透過字串變數傳遞標識符。

    # 透過字串變數傳遞標識符。
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**參數與執行說明:**

- 透過字串變數傳遞標識符。

### 每次呼叫都會為目前 runtime 的 AddRecall 新增一個單獨的條目。

```vb
# 每次呼叫都會為目前 runtime 的 AddRecall 新增一個單獨的條目。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddRecall`中。在當前的實作中，呼叫不使用書籍，也不會觸發瞬移。
#
# `Unit`。該呼叫不會傳回結果，也不會確認該書是否存在。

SUB Main()
    # 每次呼叫都會為目前 runtime 的 AddRecall 新增一個單獨的條目。

    # 每次呼叫都會為目前 runtime 的 AddRecall 新增一個單獨的條目。
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**參數與執行說明:**

- 每次呼叫都會為目前 runtime 的 AddRecall 新增一個單獨的條目。

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
