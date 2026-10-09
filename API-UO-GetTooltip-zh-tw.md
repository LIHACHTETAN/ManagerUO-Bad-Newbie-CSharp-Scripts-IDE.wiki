# UO.GetTooltip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從 OPL 讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。

## 完整語法

```text
UO.GetTooltip(ObjID:Any) -> Any
```

## 參數

- `ObjID` — 強制 serial/ID 對象，不是 type 也不是 cliloc。允許為 Integer、十進位/hex 字串、self、backpack、lasttarget、finditem 或名稱 AddObject。 0表示沒有物體。

## 傳回值

String — 屬性的名稱和文本，以換行符號分隔，或僅非空部分。如果 ObjID=0 或未收到屬性，則為空字串。這是現成的文字；數位 ID cliloc 和參數由 GetTooltipRec 傳回。

## 行為

- 如果該條目已存在於 OPL 中，則立即傳回其文字。如果沒有條目，則會傳送屬性請求，並預期在 200 毫秒內收到回應，並每隔 10 毫秒檢查一次。暫停並不能保證得到回應。
- 我們需要一個可存取的物件並支援伺服器的屬性。空結果並不能證明物件不存在：單獨使用 Exists。
- 文字可能包含伺服器標記。請勿按行位置解析數字屬性；為此，請使用 GetTooltipRec。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

從 OPL 讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。

報名表：
```text
UO.GetTooltip(ObjID:Any) -> Any
```

如果該條目已存在於 OPL 中，則立即傳回其文字。如果沒有條目，則會傳送屬性請求，並預期在 200 毫秒內收到回應，並每隔 10 毫秒檢查一次。暫停並不能保證得到回應。

測試片段C#：
```csharp
case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

我們需要一個可存取的物件並支援伺服器的屬性。空結果並不能證明物件不存在：單獨使用 Exists。

測試片段C#：
```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTooltip`.

String — 屬性的名稱和文本，以換行符號分隔，或僅非空部分。如果 ObjID=0 或未收到屬性，則為空字串。這是現成的文字；數位 ID cliloc 和參數由 GetTooltipRec 傳回。


## 範例

### 背包中物品的屬性

```vb
# 背包中物品的屬性
#
# 從 OPL 讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。
#
# String — 屬性的名稱和文本，以換行符號分隔，或僅非空部分。空
# 當 ObjID=0 或未收到屬性時為字串。這是現成的文字；數字 ID cliloc 和
# 參數由GetTooltipRec傳回。

SUB Main()
    # FindType：黃金0x0EED，任hue=-1，直接含量為backpack。 ObjID=item - 找到
    # serial.
    # getter的結果是文字，而不是金幣數量。如需數量，請使用 FindCount(item)。

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetTooltip(item))
    END IF
END SUB
```

**參數與執行說明:**

- FindType：黃金0x0EED，任hue=-1，直接含量為backpack。 ObjID=item - 找到了 serial。
- getter的結果是文字，而不是金幣數量。如需數量，請使用 FindCount(item)。

### 處理無回應

```vb
# 處理無回應
#
# 從 OPL 讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。
#
# String — 屬性的名稱和文本，以換行符號分隔，或僅非空部分。空
# 當 ObjID=0 或未收到屬性時為字串。這是現成的文字；數字 ID cliloc 和
# 參數由GetTooltipRec傳回。

SUB Main()
    # ObjID=lasttarget 應指向所需的物件。
    # 空字串單獨處理；不自動無限循環地重複請求
    # 必要的。

    VAR text = UO.GetTooltip('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- ObjID=lasttarget 應指向所需的物件。
- 空字串單獨處理；不需要無限循環地自動重複請求。

### 儲存文字直到執行下一步操作

```vb
# 儲存文字直到執行下一步操作
#
# 從 OPL 讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。
#
# String — 屬性的名稱和文本，以換行符號分隔，或僅非空部分。空
# 當 ObjID=0 或未收到屬性時為字串。這是現成的文字；數字 ID cliloc 和
# 參數由GetTooltipRec傳回。

SUB Main()
    # id 和 saved 是單獨的變數：物件的唯一 ID 及其文字的快照。
    # 如果伺服器上的屬性稍後更改，saved 不會自動更改。

    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetTooltip(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**參數與執行說明:**

- id 和 saved 是單獨的變數：物件的唯一 ID 及其文字的快照。
- 如果伺服器上的屬性稍後更改，saved 不會自動更改。

---

[ru](API-UO-GetTooltip) · [en](API-UO-GetTooltip-en) · [uk](API-UO-GetTooltip-uk) · [de](API-UO-GetTooltip-de) · [fr](API-UO-GetTooltip-fr) · [it](API-UO-GetTooltip-it) · [es](API-UO-GetTooltip-es) · [zh-tw](API-UO-GetTooltip-zh-tw) · [ja](API-UO-GetTooltip-ja) · [ko](API-UO-GetTooltip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
