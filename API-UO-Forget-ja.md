# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

メッセージなしで、保存されている名前を runtime Objects から削除します。

## 正確な構文

```text
UO.Forget(name:Any) -> Unit
```

## パラメーター

- `name` — String に変換されるレコード名。

## 戻り値

Unit - 戻り値はありません。

## 動作

- スレッドは state.Objects.Remove を呼び出します。 DeleteObject とは異なり、このフォームは確認を印刷したり、不足している名前を報告したりしません。ゲーム ワールド オブジェクトは削除されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

メッセージなしで、保存されている名前を runtime Objects から削除します。 `Objects` のステータスが読み取られるか変更されます。スレッドは state.Objects.Remove を呼び出します。 DeleteObject とは異なり、このフォームは確認を印刷したり、不足している名前を報告したりしません。ゲーム ワールド オブジェクトは削除されません。

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 一時的な名前を削除する

```vb
# 一時的な名前を削除する
#
# メッセージなしで、保存されている名前を runtime Objects から削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 名前と serial との関連付けのみが削除されます。

    # 名前と serial との関連付けのみが削除されます。
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**パラメーターと実行の説明:**

- 名前と serial との関連付けのみが削除されます。

### 名前がありません

```vb
# 名前がありません
#
# メッセージなしで、保存されている名前を runtime Objects から削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 名前の欠落はメッセージなしで許可されます。

    # 名前の欠落はメッセージなしで許可されます。
    UO.Forget('missing-example-name')
END SUB
```

**パラメーターと実行の説明:**

- 名前の欠落はメッセージなしで許可されます。

### 変数からの名前

```vb
# 変数からの名前
#
# メッセージなしで、保存されている名前を runtime Objects から削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 削除は name 行そのものに適用されます。

    # 削除は name 行そのものに適用されます。
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**パラメーターと実行の説明:**

- 削除は name 行そのものに適用されます。

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
