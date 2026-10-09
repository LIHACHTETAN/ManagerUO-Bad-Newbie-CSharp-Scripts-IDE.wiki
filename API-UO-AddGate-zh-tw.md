# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將傳遞的值加入BASIC runtime狀態的legacy列表`AddGate`中。在目前的實作中，呼叫不會打開門或觸發傳送。

## 完整語法

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## 參數

- `bookSerial` — 相容腳本儲存為 legacy 清單條目的識別碼值。在目前的runtime中，值被序列化為字串；此指令不會檢查世界中是否存在物件。

## 傳回值

`Unit`。該團隊未確認該書的可用性或遊戲入口網站的創建。

## 行為

- 該值被加入到目前狀態runtime的清單`AddGate`中。在ClassicUO中，這個compatibility-list不會觸發遊戲動作，也沒有記錄的公共getter可供讀取。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將傳遞的值加入BASIC runtime狀態的legacy列表`AddGate`中。在目前的實作中，呼叫不會打開門或觸發傳送。該值被加入到目前狀態runtime的清單`AddGate`中。在ClassicUO中，這個compatibility-list不會觸發遊戲動作，也沒有記錄的公共getter可供閱讀。

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令結果：`Unit`。該團隊未確認該書的可用性或遊戲入口網站的創建。


## 範例

### 將ID儲存為legacy數據，無需開門。

```vb
# 將ID儲存為legacy數據，無需開門。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddGate`中。在目前的實作中，呼叫不會打開門或觸發傳送。
#
# `Unit`。該團隊未確認該書的可用性或遊戲入口網站的創建。

SUB Main()
    # 將ID儲存為legacy數據，無需開門。

    # 將ID儲存為legacy數據，無需開門。
    UO.AddGate('0x40012345')
END SUB
```

**參數與執行說明:**

- 將ID儲存為legacy數據，無需開門。

### 使用傳遞給相容腳本的字串中的值。

```vb
# 使用傳遞給相容腳本的字串中的值。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddGate`中。在目前的實作中，呼叫不會打開門或觸發傳送。
#
# `Unit`。該團隊未確認該書的可用性或遊戲入口網站的創建。

SUB Main()
    # 使用傳遞給相容腳本的字串中的值。

    # 使用傳遞給相容腳本的字串中的值。
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**參數與執行說明:**

- 使用傳遞給相容腳本的字串中的值。

### 將值寫入 runtime 清單 AddGate。

```vb
# 將值寫入 runtime 清單 AddGate。
#
# 將傳遞的值加入BASIC runtime狀態的legacy列表`AddGate`中。在目前的實作中，呼叫不會打開門或觸發傳送。
#
# `Unit`。該團隊未確認該書的可用性或遊戲入口網站的創建。

SUB RememberGateBook(bookSerial AS String)
    # 將值寫入 runtime 清單 AddGate。
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # 將值寫入 runtime 清單 AddGate。
    # 呼叫儲存compatibility資料；他在世界上不使用這本書。

    # 呼叫儲存compatibility資料；他在世界上不使用這本書。
    RememberGateBook('0x40012345')
END SUB
```

**參數與執行說明:**

- 將值寫入 runtime 清單 AddGate。
- 呼叫儲存compatibility資料；他在世界上不使用這本書。

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
