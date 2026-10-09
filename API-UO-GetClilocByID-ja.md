# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。

## 正確な構文

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## パラメーター

- `ClilocID` — 必須の Integer は、ローカライズされたメッセージの ID であり、オブジェクトの serial や graphic ではありません。たとえば、row[0] の結果は GetTooltipRec になります。
- `Params` — ~1_...~、~2_...~ の順序での必須の Array<String> 置換。 1 つのスカラー値が許可されます。これは 1 つの文字列の配列になります。パラメーターのないテンプレートの場合は、空の文字列を渡すことができます。要素 #number は別の cliloc を参照します。要素は文字列に変換されます。文字列を明示的に渡すことをお勧めします。

## 戻り値

String - Params からの置換を含む翻訳されたテンプレート。 cliloc ローダーがない場合は、空の文字列が返されます。 ID が不明な場合、ロードされた ClilocLoader は、この番号と置換されたパラメーターを含む診断テキスト MegaCliloc: missing を返します。 cliloc ID または成功サインを返しません。

## 動作

- ゲームファイルを読み取りますが、ネットワークリクエストは送信しません。 Paramsはタブで接続されClilocLoaderに送信されます。外部関数 DWScript には、Params のない追加の形式があります。この BASIC 登録では、両方の引数が必要です。
- オブジェクトのプロパティについては、まず GetTooltipRec(ObjID): メッセージ番号とオブジェクトが異なります ID。すべてのプロパティの完成テキストには、GetTooltip(ObjID) を使用します。
- プライマリディレクトリ: 

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。この段階で、`GetClilocById` が呼び出されます。ゲームファイルを読み取りますが、ネットワークリクエストは送信しません。 Paramsはタブで接続されClilocLoaderに送信されます。外部関数 DWScript には、Params のない追加の形式があります。この BASIC 登録では、両方の引数が必要です。オブジェクトのプロパティについては、まず GetTooltipRec(ObjID): メッセージ番号とオブジェクトが異なります ID。すべてのプロパティの完成テキストには、GetTooltip(ObjID) を使用します。主な参照先: 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

`GetClilocById` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetClilocById`.

外部コマンドの結果: String - Params からの置換を含む翻訳されたテンプレート。 cliloc ローダーがない場合は、空の文字列が返されます。 ID が不明な場合、ロードされた ClilocLoader は、この番号と置換されたパラメーターを含む診断テキスト MegaCliloc: missing を返します。 cliloc ID または成功サインを返しません。


## 使用例

### ワイルドカードを使用しないパターン

```vb
# ワイルドカードを使用しないパターン
#
# ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。
#
# String - Params からの置換を含む翻訳されたテンプレート。 cliloc ローダーがない場合は、空の文字列が返されます。 ID が不明な場合、ロードされた
# ClilocLoader は、この番号と置換されたパラメーターを含む診断テキスト MegaCliloc: missing を返します。 cliloc ID または成功サインを返しません。

SUB Main()
    # ClilocID=1042971 - 例の番号;必要なものと交換してください。 Params は、唯一の空の値として渡される空の文字列です。
    # ワイルドカード マーカーのないパターンの場合、パラメーターを空にしてもテキストは変更されません。テンプレートがデータを必要とする場合は、次の例のように配列を渡します。

    # ClilocID=1042971 - 例の番号;必要なものと交換してください。 Params は、唯一の空の値として渡される空の文字列です。
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**パラメーターと実行の説明:**

- ClilocID=1042971 - 例の番号;必要なものと交換してください。 Params は、唯一の空の値として渡される空の文字列です。
- ワイルドカード マーカーのないパターンの場合、パラメーターを空にしてもテキストは変更されません。テンプレートがデータを必要とする場合は、次の例のように配列を渡します。

### 2 つの値を渡す

```vb
# 2 つの値を渡す
#
# ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。
#
# String - Params からの置換を含む翻訳されたテンプレート。 cliloc ローダーがない場合は、空の文字列が返されます。 ID が不明な場合、ロードされた
# ClilocLoader は、この番号と置換されたパラメーターを含む診断テキスト MegaCliloc: missing を返します。 cliloc ID または成功サインを返しません。

SUB Main()
    # ClilocID=1042971 はテンプレートの例です。 args[0] および args[1] は、最初と 2 番目のパラメーターの位置を占めます。
    # インデックス DIM[1] は、0 から 1 までの 2 つの要素を作成します。適切なパラメータを必要とする ID テンプレートを使用します。

    # ClilocID=1042971 はテンプレートの例です。 args[0] および args[1] は、最初と 2 番目のパラメーターの位置を占めます。
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**パラメーターと実行の説明:**

- ClilocID=1042971 はテンプレートの例です。 args[0] および args[1] は、最初と 2 番目のパラメーターの位置を占めます。
- インデックス DIM[1] は、0 から 1 までの 2 つの要素を作成します。適切なパラメータを必要とする ID テンプレートを使用します。

### 最初の不動産を翻訳する

```vb
# 最初の不動産を翻訳する
#
# ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。
#
# String - Params からの置換を含む翻訳されたテンプレート。 cliloc ローダーがない場合は、空の文字列が返されます。 ID が不明な場合、ロードされた
# ClilocLoader は、この番号と置換されたパラメーターを含む診断テキスト MegaCliloc: missing を返します。 cliloc ID または成功サインを返しません。

SUB Main()
    # 最初の引数は clilocID プロパティです。 2 番目は完成した配列 Params です。
    # 少なくとも 1 つのレコードの存在がチェックされます。すべてのパラメータはサーバーから受信され、ID とともに送信されます。

    # 最初の引数は clilocID プロパティです。 2 番目は完成した配列 Params です。
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の引数は clilocID プロパティです。 2 番目は完成した配列 Params です。
- 少なくとも 1 つのレコードの存在がチェックされます。すべてのパラメータはサーバーから受信され、ID とともに送信されます。

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
