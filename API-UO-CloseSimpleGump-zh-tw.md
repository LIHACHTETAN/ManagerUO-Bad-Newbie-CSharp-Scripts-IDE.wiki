# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

本地關閉允許透過嚴格索引關閉的伺服器口令。

## 完整語法

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## 參數

- `GumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。

## 傳回值

Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 無效索引和 NoClose 不會改變任何內容。該命令不會將按鈕回應傳送到伺服器。對於此答案，請使用 SendGumpSelect。
- 關閉會修改清單和索引。若要批次關閉，請從最後一個索引遍歷清單到第一個索引。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

本地關閉允許透過嚴格索引關閉的伺服器口令。此階段稱為`CloseSimpleGump`。與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。無效索引和 NoClose 不會改變任何內容。該命令不會將按鈕回應傳送到伺服器。對於此答案，請使用 SendGumpSelect。關閉會修改清單和索引。若要批次關閉，請從最後一個索引遍歷清單到第一個索引。

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CloseSimpleGump

`CloseSimpleGump` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CloseSimpleGump`.

外部指令的結果：Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。


## 範例

### 關閉第一個視窗

```vb
# 關閉第一個視窗
#
# 本地關閉允許透過嚴格索引關閉的伺服器口令。
#
# Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。

SUB Main()
    # 0 是索引，而不是 ID。如果視窗禁止關閉，它將保持開啟。

    # 0 是索引，而不是 ID。如果視窗禁止關閉，它將保持開啟。
    UO.CloseSimpleGump(0)
END SUB
```

**參數與執行說明:**

- 0 是索引，而不是 ID。如果視窗禁止關閉，它將保持開啟。

### 關閉所有啟用的視窗

```vb
# 關閉所有啟用的視窗
#
# 本地關閉允許透過嚴格索引關閉的伺服器口令。
#
# Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。

SUB Main()
    # 反向遍歷減少了收盤後指數變化的影響。並行開啟新視窗時，請再次檢查清單。

    # 反向遍歷減少了收盤後指數變化的影響。並行開啟新視窗時，請再次檢查清單。
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**參數與執行說明:**

- 反向遍歷減少了收盤後指數變化的影響。並行開啟新視窗時，請再次檢查清單。

### 關閉前保存訊息

```vb
# 關閉前保存訊息
#
# 本地關閉允許透過嚴格索引關閉的伺服器口令。
#
# Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。

SUB Main()
    # info[1] - 儲存 GumpID。該操作不傳回任何內容，因此結果不會指派給變數。

    # info[1] - 儲存 GumpID。該操作不傳回任何內容，因此結果不會指派給變數。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**參數與執行說明:**

- info[1] - 儲存 GumpID。該操作不傳回任何內容，因此結果不會指派給變數。

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
