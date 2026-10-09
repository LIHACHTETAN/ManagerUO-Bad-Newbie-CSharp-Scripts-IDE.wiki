# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。

## 正確な構文

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## パラメーター

- `gumpId` — (gumpId、identifier) および (gumpId、identifier、key) 形式のオプションの最初の Integer。 Integer または数値文字列: 最初に GumpID/serial の完全一致を検索し、次に 0 のインデックスを検索します。 -1 は、このスクリプトによって選択されたガンプであり、存在しない場合は、現在のリストの最後のガンプになります。その他の負の Integer は、32 ビット ID を保持します。これは、NumGump* の厳密な GumpIndex とは対照的に、セレクターです。
- `identifier` — String では大文字と小文字が区別されません。サポートされているすべての値と結果の型は「戻り値」セクションにリストされています。不明な名前は空の文字列を返します。
- `key` — オプションの Integer、デフォルトは -1。 button/text/object/command の場合は 0 のインデックス。これはIDコントロールではありません。負のインデックスと範囲外になると、button の場合は 0、テキスト フィールドの場合は空の文字列が返されます。 identifier の残りの部分は key を使用しません。

## 戻り値

結果のタイプは identifier によって異なります。 Integer: buttonlen — 通常のボタンの数。 button - ButtonID (インデックス key による) textlen — 使用可能なテキスト要素の数。 injid - 現在のウィンドウ インデックス。 replyed ～ 0 (応答履歴は保存されません); inclient — 見つかったライブ ウィンドウの場合は 1、存在しない場合は 0。 objectcount — ネストされたコントロールを含むライブ コントロールの数。 String: serial および gumpid - hex-文字列 0xXXXXXXXX; text — インデックス key の要素テキスト。 object — コントロールのタイプ名。 command - コントロールの説明 (タイプ、page、ID、座標、寸法、サポートされるフィールド)。ウィンドウがない場合、数値 identifier は 0、文字列 - 空の文字列を与えます。 injid=0 も有効な最初のインデックスです。0 自体は、ウィンドウが存在しないことを証明しません。これはArrayでもPascalでもTGumpInfoでもありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- SelectGump/InfoGump は、現在の runtime でのみ選択されているウィンドウを指定します。選択したウィンドウが閉じている場合は、現在のリストの最後の項目が使用されますが、これは必ずしも最新の項目であるとは限りません。
- textlen/text は、サーバー パッケージの元の文字列プールではなく、使用可能なテキスト コントロールを指します。 object/command は、ライブ コントロールのツリー全体を指します。異なるリストのインデックスを混合することはできません。
- 各呼び出しは現在の状態を個別に読み取ります。一致する serial、GumpID およびリストの場合は、GetGumpInfo を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetGump

選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。 SelectGump/InfoGump は、現在の runtime でのみ選択されているウィンドウを指定します。選択したウィンドウが閉じている場合は、現在のリストの最後の項目が使用されますが、これは必ずしも最新の項目であるとは限りません。 textlen/text は、サーバー パッケージの元の文字列プールではなく、使用可能なテキスト コントロールを指します。 object/command は、ライブ コントロールのツリー全体を指します。異なるリストのインデックスを混合することはできません。各呼び出しは現在の状態を個別に読み取ります。一致する serial、GumpID およびリストの場合は、GetGumpInfo を使用します。

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGump`.

#### 2. GetGump

`GetGump` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGump`.

#### 3. GetGump

`GetGump` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGump`.

#### 4. GetGump

`GetGump` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetGumpValue` が呼び出されます。

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGump`.

#### 5. GetGumpValue

`GetGumpValue` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpValue`.

外部コマンドの結果: 結果のタイプは identifier によって異なります。 Integer: buttonlen — 通常のボタンの数。 button - ButtonID (インデックス key による) textlen — 使用可能なテキスト要素の数。 injid - 現在のウィンドウ インデックス。 replyed ～ 0 (応答履歴は保存されません); inclient — 見つかったライブ ウィンドウの場合は 1、存在しない場合は 0。 objectcount — ネストされたコントロールを含むライブ コントロールの数。 String: serial および gumpid - hex-文字列 0xXXXXXXXX; text — インデックス key の要素テキスト。 object — コントロールのタイプ名。 command - コントロールの説明 (タイプ、page、ID、座標、寸法、サポートされるフィールド)。ウィンドウがない場合、数値 identifier は 0、文字列 - 空の文字列を与えます。 injid=0 も有効な最初のインデックスです。0 自体は、ウィンドウが存在しないことを証明しません。これはArrayでもPascalでもTGumpInfoでもありません。


## 使用例

### 選択したウィンドウのIDを読み取ります

```vb
# 選択したウィンドウのIDを読み取ります
#
# 選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。
#
# 結果のタイプは identifier によって異なります。 Integer: buttonlen — 通常のボタンの数。 button - ButtonID (インデックス key
# による) textlen — 使用可能なテキスト要素の数。 injid - 現在のウィンドウ インデックス。 replyed ～ 0 (応答履歴は保存されません); inclient —
# 見つかったライブ ウィンドウの場合は 1、存在しない場合は 0。 objectcount — ネストされたコントロールを含むライブ コントロールの数。 String: serial および
# gumpid - hex-文字列 0xXXXXXXXX; text — インデックス key の要素テキスト。 object — コントロールのタイプ名。 command -
# コントロールの説明 (タイプ、page、ID、座標、寸法、サポートされるフィールド)。ウィンドウがない場合、数値 identifier は 0、文字列 - 空の文字列を与えます。
# injid=0 も有効な最初のインデックスです。0 自体は、ウィンドウが存在しないことを証明しません。これはArrayでもPascalでもTGumpInfoでもありません。

SUB Main()
    # gumpid および serial は、hex ですでにフォーマットされている行を返します。追加のHexは必要ありません。空行は、読み取り時にウィンドウがないことを意味します。

    # gumpid および serial は、hex ですでにフォーマットされている行を返します。追加のHexは必要ありません。空行は、読み取り時にウィンドウがないことを意味します。
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**パラメーターと実行の説明:**

- gumpid および serial は、hex ですでにフォーマットされている行を返します。追加のHexは必要ありません。空行は、読み取り時にウィンドウがないことを意味します。

### リスト ButtonID

```vb
# リスト ButtonID
#
# 選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。
#
# 結果のタイプは identifier によって異なります。 Integer: buttonlen — 通常のボタンの数。 button - ButtonID (インデックス key
# による) textlen — 使用可能なテキスト要素の数。 injid - 現在のウィンドウ インデックス。 replyed ～ 0 (応答履歴は保存されません); inclient —
# 見つかったライブ ウィンドウの場合は 1、存在しない場合は 0。 objectcount — ネストされたコントロールを含むライブ コントロールの数。 String: serial および
# gumpid - hex-文字列 0xXXXXXXXX; text — インデックス key の要素テキスト。 object — コントロールのタイプ名。 command -
# コントロールの説明 (タイプ、page、ID、座標、寸法、サポートされるフィールド)。ウィンドウがない場合、数値 identifier は 0、文字列 - 空の文字列を与えます。
# injid=0 も有効な最初のインデックスです。0 自体は、ウィンドウが存在しないことを証明しません。これはArrayでもPascalでもTGumpInfoでもありません。

SUB Main()
    # buttonlen — ボタンの数; i - からの行インデックス 0 に count-1. button — ID
    # グラフィックやインデックスではなく、答えを求めてください。ウィンドウを変更するときは、リストを再読み込みしてください。

    # buttonlen — ボタンの数; i - からの行インデックス 0 に count-1. button — ID グラフィックやインデックスではなく、答えを求めてください。ウィンドウを変更するときは、リストを再読み込みしてください。
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- buttonlen — ボタンの数; i - からの行インデックス 0 に count-1. button — ID グラフィックやインデックスではなく、答えを求めてください。ウィンドウを変更するときは、リストを再読み込みしてください。

### 選択後にテキストを読む

```vb
# 選択後にテキストを読む
#
# 選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。
#
# 結果のタイプは identifier によって異なります。 Integer: buttonlen — 通常のボタンの数。 button - ButtonID (インデックス key
# による) textlen — 使用可能なテキスト要素の数。 injid - 現在のウィンドウ インデックス。 replyed ～ 0 (応答履歴は保存されません); inclient —
# 見つかったライブ ウィンドウの場合は 1、存在しない場合は 0。 objectcount — ネストされたコントロールを含むライブ コントロールの数。 String: serial および
# gumpid - hex-文字列 0xXXXXXXXX; text — インデックス key の要素テキスト。 object — コントロールのタイプ名。 command -
# コントロールの説明 (タイプ、page、ID、座標、寸法、サポートされるフィールド)。ウィンドウがない場合、数値 identifier は 0、文字列 - 空の文字列を与えます。
# injid=0 も有効な最初のインデックスです。0 自体は、ウィンドウが存在しないことを証明しません。これはArrayでもPascalでもTGumpInfoでもありません。

SUB Main()
    # 0x12345678 - GumpID/serial の例。ID を目的の形状に置き換えます。 text と key=0 は、最初に使用可能なテキスト コントロールを読み取ります。これは
    # button とは異なるリストです。
    # SelectGump は、指定されたウィンドウが存在しないことを報告しますが、後続の読み取りはブロックしません。必要に応じて、返された gumpid を個別に確認してください。

    # 0x12345678 - GumpID/serial の例。ID を目的の形状に置き換えます。 text と key=0 は、最初に使用可能なテキスト コントロールを読み取ります。これは button とは異なるリストです。
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x12345678 - GumpID/serial の例。ID を目的の形状に置き換えます。 text と key=0 は、最初に使用可能なテキスト コントロールを読み取ります。これは button とは異なるリストです。
- SelectGump は、指定されたウィンドウが存在しないことを報告しますが、後続の読み取りはブロックしません。必要に応じて、返された gumpid を個別に確認してください。

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
