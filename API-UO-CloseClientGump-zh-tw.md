# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器 gump。

## 完整語法

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## 參數

- `ID` — Integer/數位 ID gump 與 ServerSerial 比較。這不是列表索引，也不是 local serial。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 迭代 ServerGumpsUnsafe，拍攝所有符合的快照，並呼叫 Dispose。不將 0 按鈕或表單結果傳送到伺服器。如果沒有匹配項，則不會發生任何變化。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器 gump。此階段稱為`CloseClientGump`。迭代 ServerGumpsUnsafe，拍攝所有符合的快照，並呼叫 Dispose。不將 0 按鈕或表單結果傳送到伺服器。如果沒有匹配項，則不會發生任何變化。

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

`CloseClientGump` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CloseClientGump`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 透過 ID 關閉第一個 gump

```vb
# 透過 ID 關閉第一個 gump
#
# 刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器 gump。
#
# Unit - 沒有回傳值。

SUB Main()
    # GetGumpID提供server ID；CloseClientGump 刪除符合的本機視窗。

    # GetGumpID提供server ID；CloseClientGump 刪除符合的本機視窗。
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**參數與執行說明:**

- GetGumpID提供server ID；CloseClientGump 刪除符合的本機視窗。

### 來自變數的 ID

```vb
# 來自變數的 ID
#
# 刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器 gump。
#
# Unit - 沒有回傳值。

SUB Main()
    # 指定所需伺服器gump的ID；不接受任何符合。

    # 指定所需伺服器gump的ID；不接受任何符合。
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**參數與執行說明:**

- 指定所需伺服器gump的ID；不接受任何符合。

### 重合閘

```vb
# 重合閘
#
# 刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器 gump。
#
# Unit - 沒有回傳值。

SUB Main()
    # 第一次Dispose之後，第二次關閉通常不再找到視窗。

    # 第一次Dispose之後，第二次關閉通常不再找到視窗。
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**參數與執行說明:**

- 第一次Dispose之後，第二次關閉通常不再找到視窗。

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
