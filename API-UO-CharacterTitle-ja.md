# UO.CharacterTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターのタイトルを読み上げます。

## 正確な構文

```text
UO.CharacterTitle() -> String
```

## パラメーター

引数はありません。

## 戻り値

String はクライアントに既知のタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. RegisterCharacterGetterAliases

キャラクターのタイトルを読み上げます。 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。 これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddText(Func<string> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. Invoke

キャラクターのタイトルを読み上げます。 String はクライアントに既知のタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

```csharp
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Invoke`.

外部チームの結果: String はクライアントに既知のタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。


## 使用例

### ログイン後にテキストを表示する

```vb
# ログイン後にテキストを表示する
#
# キャラクターのタイトルを読み上げます。
#
# String はクライアントに既知のタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル
# パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

SUB Main()
    # パラメータはありません: self を読み取ります。
    # 空の文字列は明示的に処理されます。これはテキスト "0" ではありません。

    # パラメータはありません: self を読み取ります。
    VAR text = UO.CharacterTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません: self を読み取ります。
- 空の文字列は明示的に処理されます。これはテキスト "0" ではありません。

### ログメッセージにテキストを追加する

```vb
# ログメッセージにテキストを追加する
#
# キャラクターのタイトルを読み上げます。
#
# String はクライアントに既知のタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル
# パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

SUB Main()
    # 文字が読み取られ、値が行として保存されます。
    # + 演算子は文字列を結合します。この結果には STR は必要ありません。

    # 文字が読み取られ、値が行として保存されます。
    VAR text = UO.CharacterTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**パラメーターと実行の説明:**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には STR は必要ありません。

### 2枚の写真を比較してください

```vb
# 2枚の写真を比較してください
#
# キャラクターのタイトルを読み上げます。
#
# String はクライアントに既知のタイトルです。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル
# パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

SUB Main()
    # どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
    # その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

    # どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
    VAR previous = UO.CharacterTitle()
    WAIT(1000)
    VAR current = UO.CharacterTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

---

[ru](API-UO-CharacterTitle) · [en](API-UO-CharacterTitle-en) · [uk](API-UO-CharacterTitle-uk) · [de](API-UO-CharacterTitle-de) · [fr](API-UO-CharacterTitle-fr) · [it](API-UO-CharacterTitle-it) · [es](API-UO-CharacterTitle-es) · [zh-tw](API-UO-CharacterTitle-zh-tw) · [ja](API-UO-CharacterTitle-ja) · [ko](API-UO-CharacterTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
