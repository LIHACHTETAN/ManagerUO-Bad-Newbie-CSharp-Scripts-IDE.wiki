# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーガンプとそのコントロールの整合したスナップショットを読み取ります。

## 正確な構文

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## パラメーター

- `GumpIndex` — 必須の Integer。0 から GetGumpsCount()-1 までのインデックスであり、serial や GumpID ではありません。負数や範囲外は無効です。ウィンドウの開閉や並べ替えでインデックスは変化します。

## 戻り値

Array — 5 要素の Array：[0] Integer の serial、[1] Integer の GumpID、[2] 空白だけではないテキストの Array<String>、[3] 通常ボタンの説明の Array<String>、[4] 入れ子を含む有効な全コントロールの説明の Array<String>。無効、終了済み、無視対象のガンプは [] を返します。最上位ビットがある ID は負の Integer になります。Hex でビット表現を表示できます。

## 動作

- 全データをゲームスレッドへの 1 回の要求でコピーします。その後の変更や終了は保存した配列を変えません。有効なサーバーガンプのみが対象で、ローカルのバックパック、マップ、設定ウィンドウは含みません。
- これは BASIC の配列であり、Pascal の TGumpInfo レコードや元のレイアウトパケットではありません。説明には種類、page、ID、X/Y、寸法があり、ボタンには ButtonID、action、toPage、画像、切り替え要素には checked と inactive/active が追加されます。テキストには空白や = が含まれる場合があります。ラジオボタンは [4] に含まれ、[3] には含まれません。
- AddGumpIgnoreByID/BySerial は現在のスクリプトでこの読み取り結果を非表示にし、ClearGumpsIgnore はフィルターを解除します。GetGumpsCount は変わりません。存在するガンプでもテキスト配列が空の場合があります。配列の長さには Len ではなく GetArrayLength を使います。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

単一サーバーガンプの識別子と要素の一貫したスナップショットを返します。この段階では、`GetGumpId`、`GetGumpSerial`、`GetGumpTextLines`、`GetGumpButtonsDescription`、`GetGumpFullLines`が呼び出されます。 `IgnoredGumpIds`、`IgnoredGumpSerials`のステータスを読み出しまたは変更します。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。スナップショット全体が 1 つのゲーム スレッド リクエストでコピーされます。戻った後にウィンドウを変更したり閉じたりしても、保存された配列は変更されません。これは、Pascal TGumpInfo ではなく、BASIC API プロジェクト形式です。Pascal 名前付きフィールドはサポートされていません。要素は、元のマークアップ パッケージではなく、現在のコントロールを説明する文字列によって表されます。コントロールの説明には、タイプ、ページ、ID、X/Y、寸法が示されています。ボタンにはさらに、ButtonID、action、toPage、graphic が含まれています。スイッチ - ID、checked、inactive/active。テキストにはスペースと =; を含めることができます。文字列はスペースによって無条件に解析できません。 AddGumpIgnoreByID/AddGumpIgnoreBySerial 現在のスクリプトでこの読み取りのみの結果を非表示にします。 ClearGumpsIgnore ではこれらのフィルターが削除されます。 GetGumpsCountは減りません。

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

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `StringArray`.

#### 3. StringArray

`StringArray` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `StringArray`.

#### 4. GetGumpId

`GetGumpId` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpId`.

#### 5. GetGumpSerial

`GetGumpSerial` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpSerial`.

#### 6. GetGumpTextLines

`GetGumpTextLines` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

`GetGumpButtonsDescription` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

`GetGumpFullLines` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpFullLines`.

外部コマンドの結果: Array - 正確に 5 つの要素: [0] Integer serial; [1] Integer GumpID; [2] Array<String> 空ではないテキスト。 [3] Array<String> 通常のボタンの説明。 [4] Array<String> ネストされた要素を含むすべての生きている要素の説明。このスクリプトによる無効なガンプ、閉じられたガンプ、または無視されたガンプは、空の配列 [] を生成します。最上位ビットの ID は負の Integer で表されます。空のテキスト配列自体は、ウィンドウがないことを意味しません。


## 使用例

### 両方の ID を読む

```vb
# 両方の ID を読む
#
# サーバーガンプとそのコントロールの整合したスナップショットを読み取ります。
#
# Array — 5 要素の Array：[0] Integer の serial、[1] Integer の GumpID、[2] 空白だけではないテキストの
# Array<String>、[3] 通常ボタンの説明の Array<String>、[4] 入れ子を含む有効な全コントロールの説明の
# Array<String>。無効、終了済み、無視対象のガンプは [] を返します。最上位ビットがある ID は負の Integer になります。Hex でビット表現を表示できます。

SUB Main()
    # 0 は最初のサーバーガンプです。要素を読む前に GetArrayLength(info)=5 を確認します。info[0] は serial、info[1] は同じスナップショットの
    # GumpID です。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 は最初のサーバーガンプです。要素を読む前に GetArrayLength(info)=5 を確認します。info[0] は serial、info[1] は同じスナップショットの GumpID です。

### 実際の ButtonID を列挙する

```vb
# 実際の ButtonID を列挙する
#
# サーバーガンプとそのコントロールの整合したスナップショットを読み取ります。
#
# Array — 5 要素の Array：[0] Integer の serial、[1] Integer の GumpID、[2] 空白だけではないテキストの
# Array<String>、[3] 通常ボタンの説明の Array<String>、[4] 入れ子を含む有効な全コントロールの説明の
# Array<String>。無効、終了済み、無視対象のガンプは [] を返します。最上位ビットがある ID は負の Integer になります。Hex でビット表現を表示できます。

SUB Main()
    # info[3] はボタンの説明です。i は行インデックスであり、応答に使う ID は説明内の ButtonID です。ラジオボタンは全コントロール一覧に含まれます。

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

**パラメーターと実行の説明:**

- info[3] はボタンの説明です。i は行インデックスであり、応答に使う ID は説明内の ButtonID です。ラジオボタンは全コントロール一覧に含まれます。

### 終了前にテキストを保存する

```vb
# 終了前にテキストを保存する
#
# サーバーガンプとそのコントロールの整合したスナップショットを読み取ります。
#
# Array — 5 要素の Array：[0] Integer の serial、[1] Integer の GumpID、[2] 空白だけではないテキストの
# Array<String>、[3] 通常ボタンの説明の Array<String>、[4] 入れ子を含む有効な全コントロールの説明の
# Array<String>。無効、終了済み、無視対象のガンプは [] を返します。最上位ビットがある ID は負の Integer になります。Hex でビット表現を表示できます。

SUB Main()
    # info[2] はテキストのコピーです。CloseSimpleGump(0) は NoClose がない場合だけローカルで閉じ、値を返しません。保存したテキストは残ります。texts[0]
    # の前に配列の長さを確認します。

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

**パラメーターと実行の説明:**

- info[2] はテキストのコピーです。CloseSimpleGump(0) は NoClose がない場合だけローカルで閉じ、値を返しません。保存したテキストは残ります。texts[0] の前に配列の長さを確認します。

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
