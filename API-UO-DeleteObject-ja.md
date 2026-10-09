# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

格納されているオブジェクト名を runtime テーブルから削除します。

## 正確な構文

```text
UO.DeleteObject(name:String) -> Unit
```

## パラメーター

- `name` — テーブル Objects 内の String 名。このエントリのみが削除されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- 名前が見つかった場合は、エントリを削除し、確認を出力します。名前が見つからない場合は、メッセージ not found を出力します。サーバー オブジェクトとそのコンテンツは削除されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. DeleteObject

格納されているオブジェクト名を runtime テーブルから削除します。この段階では、`TryGet`、`Remove` が呼び出されます。名前が見つかった場合は、エントリを削除し、確認を出力します。名前が見つからない場合は、not found というメッセージが出力されます。サーバー オブジェクトとそのコンテンツは削除されません。

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `DeleteObject`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 作成した名前を削除

```vb
# 作成した名前を削除
#
# 格納されているオブジェクト名を runtime テーブルから削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # キャラクターの temporary と serial の間の接続のみが削除されます。

    # キャラクターの temporary と serial の間の接続のみが削除されます。
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**パラメーターと実行の説明:**

- キャラクターの temporary と serial の間の接続のみが削除されます。

### 名前がありません

```vb
# 名前がありません
#
# 格納されているオブジェクト名を runtime テーブルから削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 名前が欠落していると診断メッセージが表示されます。

    # 名前が欠落していると診断メッセージが表示されます。
    UO.DeleteObject('missing-example-name')
END SUB
```

**パラメーターと実行の説明:**

- 名前が欠落していると診断メッセージが表示されます。

### 名前を変数に格納する

```vb
# 名前を変数に格納する
#
# 格納されているオブジェクト名を runtime テーブルから削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # String 変数は、削除する正確なエントリを指定します。

    # String 変数は、削除する正確なエントリを指定します。
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**パラメーターと実行の説明:**

- String 変数は、削除する正確なエントリを指定します。

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
