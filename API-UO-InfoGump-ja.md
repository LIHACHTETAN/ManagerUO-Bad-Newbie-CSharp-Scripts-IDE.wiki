# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーガンプの詳細なテキストインスペクターを開きます。

## 正確な構文

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

## パラメーター

- `gump` — オプションのウィンドウセレクター。 Integer または数値文字列: 最初に GumpID/serial の完全一致を検索し、次に 0 のインデックスを検索します。 -1 は、このスクリプトによって選択されたガンプであり、存在しない場合は、現在のリストの最後のガンプになります。その他の負の Integer は、32 ビット ID を保持します。これは、NumGump* の厳密な GumpIndex とは対照的に、セレクターです。

## 戻り値

Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- インスペクターには、serial/GumpID、位置、寸法、ページ、ボタンとその ButtonID、スイッチ、入力フィールド、およびコントロール ツリーが表示されます。テキストを選択してコピーすることができます。
- 引数なしの InfoGump は、選択された/最後のウィンドウを使用します。引数なしの InfoGumps は、すべてのウィンドウのインデックス テーブルと ID を表示します。両方のコマンドの引数により、1 つのウィンドウの詳細なインスペクターが開きます。
- 詳細インスペクタを開くと、検査対象のガンプが SendGumpSelect(buttonId) として選択されます。ウィンドウがない場合は、メッセージが表示されます。これは Boolean を返しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. InfoGump

サーバーガンプの詳細なテキストインスペクターを開きます。

登録フォーム:
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InfoGump`.

#### 2. InfoGump

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

インスペクターには、serial/GumpID、位置、寸法、ページ、ボタンとその ButtonID、スイッチ、入力フィールド、およびコントロール ツリーが表示されます。テキストを選択してコピーすることができます。

テストされたフラグメント C#:
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InfoGump`.

#### 3. ShowGumpInspector

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

引数なしの InfoGump は、選択された/最後のウィンドウを使用します。引数なしの InfoGumps は、すべてのウィンドウのインデックス テーブルと ID を表示します。両方のコマンドの引数により、1 つのウィンドウの詳細なインスペクターが開きます。

テストされたフラグメント C#:
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ShowGumpInspector`.

Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。


## 使用例

### インスペクタを開く

```vb
# インスペクタを開く
#
# サーバーガンプの詳細なテキストインスペクターを開きます。
#
# Unit - 何も返しません。結果はサーバーからの確認として解釈できません。
# Boolean.

SUB Main()
    # 引数なし: InfoGump は選択された/最後のウィンドウを表示し、InfoGumps はウィンドウのリストを表示します。

    UO.InfoGump()
END SUB
```

**パラメーターと実行の説明:**

- 引数なし: InfoGump は選択された/最後のウィンドウを表示し、InfoGumps はウィンドウのリストを表示します。

### 研究固有の ID

```vb
# 研究固有の ID
#
# サーバーガンプの詳細なテキストインスペクターを開きます。
#
# Unit - 何も返しません。結果はサーバーからの確認として解釈できません。
# Boolean.

SUB Main()
    # 0x87654321 は、最上位ビットを含む ID の例です。正確に比較され、最後のものと置き換えられません。
    # 窓。

    UO.InfoGump(0x87654321)
END SUB
```

**パラメーターと実行の説明:**

- 0x87654321 は、最上位ビットを含む ID の例です。正確に比較され、最後のウィンドウに置き換えられることはありません。

### リストを表示し、次に特定のウィンドウを表示します

```vb
# リストを表示し、次に特定のウィンドウを表示します
#
# サーバーガンプの詳細なテキストインスペクターを開きます。
#
# Unit - 何も返しません。結果はサーバーからの確認として解釈できません。
# Boolean.

SUB Main()
    # 最初の呼び出しではリストが表示されます。次に、最初のウィンドウの GumpID が読み取られ、詳細が表示されます。
    # 検査官。 ID が同じ場合、最初に一致したものが選択されます。

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の呼び出しではリストが表示されます。次に、最初のウィンドウの GumpID が読み取られ、詳細インスペクタが開きます。 ID が同じ場合、最初に一致したものが選択されます。

---

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
