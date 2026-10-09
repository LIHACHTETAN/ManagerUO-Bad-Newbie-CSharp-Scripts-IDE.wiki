# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

引数を指定しないと、アクティブなサーバーガンプのリストが開きます。引数付き - 選択されたガンプの詳細なインスペクター。

## 正確な構文

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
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

#### 1. InfoGumps

引数を指定しないと、アクティブなサーバーガンプのリストが開きます。引数付き - 選択されたガンプの詳細なインスペクター。

登録フォーム:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InfoGumps`.

#### 2. InfoGumps

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

インスペクターには、serial/GumpID、位置、寸法、ページ、ボタンとその ButtonID、スイッチ、入力フィールド、およびコントロール ツリーが表示されます。テキストを選択してコピーすることができます。

テストされたフラグメント C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InfoGumps`.

#### 3. ShowGumpListInspector

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

引数なしの InfoGump は、選択された/最後のウィンドウを使用します。引数なしの InfoGumps は、すべてのウィンドウのインデックス テーブルと ID を表示します。両方のコマンドの引数により、1 つのウィンドウの詳細なインスペクターが開きます。

テストされたフラグメント C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ShowGumpListInspector`.

Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。


## 使用例

### インスペクタを開く

```vb
# インスペクタを開く
#
# 引数を指定しないと、アクティブなサーバーガンプのリストが開きます。引数付き - 詳細インスペクタ
# 選んだガンプ。
#
# Unit - 何も返しません。結果はサーバーからの確認として解釈できません。
# Boolean.

SUB Main()
    # 引数なし: InfoGump は選択された/最後のウィンドウを表示し、InfoGumps はウィンドウのリストを表示します。

    UO.InfoGumps()
END SUB
```

**パラメーターと実行の説明:**

- 引数なし: InfoGump は選択された/最後のウィンドウを表示し、InfoGumps はウィンドウのリストを表示します。

### 研究固有の ID

```vb
# 研究固有の ID
#
# 引数を指定しないと、アクティブなサーバーガンプのリストが開きます。引数付き - 詳細インスペクタ
# 選んだガンプ。
#
# Unit - 何も返しません。結果はサーバーからの確認として解釈できません。
# Boolean.

SUB Main()
    # 0x87654321 は、最上位ビットを含む ID の例です。正確に比較され、最後のものと置き換えられません。
    # 窓。

    UO.InfoGumps(0x87654321)
END SUB
```

**パラメーターと実行の説明:**

- 0x87654321 は、最上位ビットを含む ID の例です。正確に比較され、最後のウィンドウに置き換えられることはありません。

### リストを表示し、次に特定のウィンドウを表示します

```vb
# リストを表示し、次に特定のウィンドウを表示します
#
# 引数を指定しないと、アクティブなサーバーガンプのリストが開きます。引数付き - 詳細インスペクタ
# 選んだガンプ。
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

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
