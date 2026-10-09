# UO.GetCliloc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。

## 正確な構文

```text
UO.GetCliloc(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — 必須の serial/ID オブジェクト。type や cliloc ではありません。使用できるのは、Integer、10 進数/hex 文字列、self、backpack、lasttarget、finditem、または名前 AddObject です。 0 はオブジェクトがないことを意味します。

## 戻り値

String — 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。 ObjID=0の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc およびパラメータは GetTooltipRec によって返されます。

## 動作

- エントリが OPL にすでに存在する場合、そのテキストがすぐに返されます。エントリがない場合、プロパティ要求が送信され、応答は 200 ミリ秒までに返され、10 ミリ秒ごとにチェックされます。一時停止しても応答は保証されません。
- アクセス可能なオブジェクトと、サーバーによるプロパティのサポートが必要です。空の結果はオブジェクトが存在しないことを証明するものではありません。Exists を単独で使用してください。
- テキストにはサーバー マークアップが含まれる場合があります。行位置によって数値プロパティを解析しないでください。これには GetTooltipRec を使用します。
- プライマリディレクトリ: 

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。この段階で、`GetTooltip` が呼び出されます。エントリがすでに OPL に存在する場合、そのテキストがすぐに返されます。エントリがない場合は、プロパティ要求が送信され、応答は 200 ミリ秒までに返され、10 ミリ秒ごとにチェックされます。一時停止しても応答は保証されません。アクセス可能なオブジェクトと、サーバーによるプロパティのサポートが必要です。結果が空であっても、オブジェクトが存在しないという証拠にはなりません。Exists を単独で使用してください。テキストにはサーバー マークアップが含まれる場合があります。行位置によって数値プロパティを解析しないでください。これには GetTooltipRec を使用します。プライマリディレクトリ: 

```csharp
case "getcliloc":
                case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

`GetTooltip` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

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

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTooltip`.

外部コマンドの結果: String - 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。 ObjID=0の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc およびパラメータは GetTooltipRec によって返されます。


## 使用例

### バックパック内のアイテムのプロパティ

```vb
# バックパック内のアイテムのプロパティ
#
# 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
#
# String — 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。
# ObjID=0の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc およびパラメータは GetTooltipRec
# によって返されます。

SUB Main()
    # FindType: ゴールド 0x0EED、任意の hue=-1、backpack の直接のコンテンツ。 ObjID=item - serial が見つかりました。
    # getter の結果はテキストであり、ゴールドの量ではありません。数量には FindCount(item) を使用します。

    # FindType: ゴールド 0x0EED、任意の hue=-1、backpack の直接のコンテンツ。 ObjID=item - serial が見つかりました。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetCliloc(item))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindType: ゴールド 0x0EED、任意の hue=-1、backpack の直接のコンテンツ。 ObjID=item - serial が見つかりました。
- getter の結果はテキストであり、ゴールドの量ではありません。数量には FindCount(item) を使用します。

### 応答なしの処理

```vb
# 応答なしの処理
#
# 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
#
# String — 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。
# ObjID=0の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc およびパラメータは GetTooltipRec
# によって返されます。

SUB Main()
    # ObjID=lasttarget は目的のオブジェクトを指す必要があります。
    # 空の文字列は個別に処理されます。リクエストを無限ループで自動的に繰り返す必要はありません。

    # ObjID=lasttarget は目的のオブジェクトを指す必要があります。
    VAR text = UO.GetCliloc('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjID=lasttarget は目的のオブジェクトを指す必要があります。
- 空の文字列は個別に処理されます。リクエストを無限ループで自動的に繰り返す必要はありません。

### 次のアクションまでテキストを保存する

```vb
# 次のアクションまでテキストを保存する
#
# 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
#
# String — 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。
# ObjID=0の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc およびパラメータは GetTooltipRec
# によって返されます。

SUB Main()
    # id と saved は別個の変数です。オブジェクトの一意の ID とそのテキストのスナップショットです。
    # 後でサーバー上のプロパティが変更された場合、saved は自動的には変更されません。

    # id と saved は別個の変数です。オブジェクトの一意の ID とそのテキストのスナップショットです。
    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetCliloc(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**パラメーターと実行の説明:**

- id と saved は別個の変数です。オブジェクトの一意の ID とそのテキストのスナップショットです。
- 後でサーバー上のプロパティが変更された場合、saved は自動的には変更されません。

---

[ru](API-UO-GetCliloc) · [en](API-UO-GetCliloc-en) · [uk](API-UO-GetCliloc-uk) · [de](API-UO-GetCliloc-de) · [fr](API-UO-GetCliloc-fr) · [it](API-UO-GetCliloc-it) · [es](API-UO-GetCliloc-es) · [zh-tw](API-UO-GetCliloc-zh-tw) · [ja](API-UO-GetCliloc-ja) · [ko](API-UO-GetCliloc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
