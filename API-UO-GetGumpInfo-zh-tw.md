# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取伺服器 Gump 與其控制項的一致快照。

## 完整語法

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## 參數

- `GumpIndex` — 必要的 Integer：索引範圍為 0 到 GetGumpsCount()-1，不是 serial 或 GumpID。負數或超出範圍的索引無效。開啟、關閉或重新排列視窗可能改變索引。

## 傳回值

Array — 包含五個欄位的 Array：[0] Integer serial；[1] Integer GumpID；[2] 非空白文字的 Array<String>；[3] 一般按鈕描述的 Array<String>；[4] 包含巢狀項目的所有有效控制項描述 Array<String>。無效、已關閉或被忽略的 Gump 回傳 []。最高位元為 1 的 ID 會以負 Integer 表示；可用 Hex 顯示其位元。

## 行為

- 整份快照在一次遊戲執行緒請求中複製。之後的編輯或關閉不會改變已儲存的陣列。只包含有效的伺服器 Gump，不包含本機背包、地圖及設定視窗。
- 這是 BASIC 陣列，不是 Pascal TGumpInfo 記錄，也不是原始版面封包。描述包含類型、page、ID、X/Y 及尺寸；按鈕另有 ButtonID、action、toPage 和圖像；切換項目另有 checked 與 inactive/active。文字可能含空格及 =。單選按鈕位於 [4]，不在 [3]。
- AddGumpIgnoreByID/BySerial 會在目前腳本中隱藏此讀取結果；ClearGumpsIgnore 會清除篩選。GetGumpsCount 不變。存在的 Gump 也可能有空文字陣列。陣列長度應使用 GetArrayLength，而非 Len。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

傳回單一伺服器口令的識別碼和元素的一致快照。此階段調用`GetGumpId`、`GetGumpSerial`、`GetGumpTextLines`、`GetGumpButtonsDescription`、`GetGumpFullLines`。 `IgnoredGumpIds`、`IgnoredGumpSerials` 的狀態被讀取或改變。與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。整個快照在一個遊戲執行緒請求中複製。返回後更改/關閉視窗不會更改已儲存的陣列。這是 BASIC API 專案格式，而不是 Pascal TGumpInfo：不支援 Pascal 命名欄位。元素由描述目前控制項的字串表示，而不是由原始標記包表示。控制說明表示型號、頁碼、ID、X/Y、尺寸。按鈕還包含 ButtonID、action、toPage 和 graphic；開關 - ID、checked、inactive/active。文字可以包含空格和=；字串不能無條件地被空格解析。 AddGumpIgnoreByID/AddGumpIgnoreBySerial 在目前腳本中隱藏僅此一次讀取的結果；ClearGumpsIgnore 移除了這些濾波器。 GetGumpsCount不減。

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `StringArray`.

#### 3. StringArray

`StringArray` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `StringArray`.

#### 4. GetGumpId

`GetGumpId` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpId`.

#### 5. GetGumpSerial

`GetGumpSerial` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpSerial`.

#### 6. GetGumpTextLines

`GetGumpTextLines` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

`GetGumpButtonsDescription` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

`GetGumpFullLines` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpFullLines`.

外部命令總結： Array — 恰好五個元素：[0] Integer serial; [1] Integer GumpID; [2] Array<String> 非空白文本； [3] Array<String> 常規按鈕的說明； [4] Array<String> 所有生命元素的描述，包括巢狀元素。此腳本無效/關閉或忽略的 Gump 會產生一個空數組 []。 ID 最高有效位元表示為負數 Integer。空文本數組本身並不意味著沒有視窗。


## 範例

### 讀取兩個 ID

```vb
# 讀取兩個 ID
#
# 讀取伺服器 Gump 與其控制項的一致快照。
#
# Array — 包含五個欄位的 Array：[0] Integer serial；[1] Integer GumpID；[2] 非空白文字的 Array<String>；[3]
# 一般按鈕描述的 Array<String>；[4] 包含巢狀項目的所有有效控制項描述 Array<String>。無效、已關閉或被忽略的 Gump 回傳 []。最高位元為 1 的 ID
# 會以負 Integer 表示；可用 Hex 顯示其位元。

SUB Main()
    # 0 選擇第一個伺服器 Gump。存取欄位前檢查 GetArrayLength(info)=5。info[0] 是 serial，info[1] 是同一份快照的 GumpID。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**參數與執行說明:**

- 0 選擇第一個伺服器 Gump。存取欄位前檢查 GetArrayLength(info)=5。info[0] 是 serial，info[1] 是同一份快照的 GumpID。

### 列出實際 ButtonID

```vb
# 列出實際 ButtonID
#
# 讀取伺服器 Gump 與其控制項的一致快照。
#
# Array — 包含五個欄位的 Array：[0] Integer serial；[1] Integer GumpID；[2] 非空白文字的 Array<String>；[3]
# 一般按鈕描述的 Array<String>；[4] 包含巢狀項目的所有有效控制項描述 Array<String>。無效、已關閉或被忽略的 Gump 回傳 []。最高位元為 1 的 ID
# 會以負 Integer 表示；可用 Hex 顯示其位元。

SUB Main()
    # info[3] 包含按鈕描述。i 是列索引；回應要使用的是描述中的 ButtonID。單選按鈕屬於完整控制項清單。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**參數與執行說明:**

- info[3] 包含按鈕描述。i 是列索引；回應要使用的是描述中的 ButtonID。單選按鈕屬於完整控制項清單。

### 關閉前保留文字

```vb
# 關閉前保留文字
#
# 讀取伺服器 Gump 與其控制項的一致快照。
#
# Array — 包含五個欄位的 Array：[0] Integer serial；[1] Integer GumpID；[2] 非空白文字的 Array<String>；[3]
# 一般按鈕描述的 Array<String>；[4] 包含巢狀項目的所有有效控制項描述 Array<String>。無效、已關閉或被忽略的 Gump 回傳 []。最高位元為 1 的 ID
# 會以負 Integer 表示；可用 Hex 顯示其位元。

SUB Main()
    # info[2] 是文字副本。CloseSimpleGump(0) 只在沒有 NoClose 時於本機關閉，且不回傳值。儲存的文字仍保留；讀取 texts[0] 前應檢查陣列長度。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- info[2] 是文字副本。CloseSimpleGump(0) 只在沒有 NoClose 時於本機關閉，且不回傳值。儲存的文字仍保留；讀取 texts[0] 前應檢查陣列長度。

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
