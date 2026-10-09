# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの名前を読み上げます。

## 正確な構文

```text
UO.CharName() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

キャラクターの名前を読み上げます。この段階で、`GetName` が呼び出されます。受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

外部コマンドの結果: String はクライアントに認識されている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。


## 使用例

### ログイン後にテキストを表示する

```vb
# ログイン後にテキストを表示する
#
# キャラクターの名前を読み上げます。
#
# String はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル
# パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

SUB Main()
    # パラメータはありません: self を読み取ります。
    # 空の文字列は明示的に処理されます。これはテキスト "0" ではありません。

    # パラメータはありません: self を読み取ります。
    VAR text = UO.CharName()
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
# キャラクターの名前を読み上げます。
#
# String はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル
# パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

SUB Main()
    # 文字が読み取られ、値が行として保存されます。
    # + 演算子は文字列を結合します。この結果には STR は必要ありません。

    # 文字が読み取られ、値が行として保存されます。
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**パラメーターと実行の説明:**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には STR は必要ありません。

### 2枚の写真を比較してください

```vb
# 2枚の写真を比較してください
#
# キャラクターの名前を読み上げます。
#
# String はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル
# パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

SUB Main()
    # どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
    # その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

    # どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
