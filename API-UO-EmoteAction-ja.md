# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターのアクション/アニメーションの文字列名を GameActions.EmoteAction に送信します。

## 正確な構文

```text
UO.EmoteAction(action:Any) -> Unit
```

## パラメーター

- `action` — アクション名 (bow や salute など)。 Stringに変換されます。アクション認識はGameActionsによって行われます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- これはキャラクターのアクションであり、雑誌にフレーズを掲載するものではありません。このコマンドはサーバー確認を返さず、アニメーションを待機しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

キャラクターのアクション/アニメーションの文字列名を GameActions.EmoteAction に送信します。この段階で、`EmoteAction` が呼び出されます。これはキャラクターのアクションであり、雑誌にフレーズを掲載するものではありません。このコマンドはサーバー確認を返さず、アニメーションを待機しません。

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

`EmoteAction` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `EmoteAction`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 弓

```vb
# 弓
#
# キャラクターのアクション/アニメーションの文字列名を GameActions.EmoteAction に送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # アクション名 bow が渡されます。

    # アクション名 bow が渡されます。
    UO.EmoteAction('bow')
END SUB
```

**パラメーターと実行の説明:**

- アクション名 bow が渡されます。

### ご挨拶

```vb
# ご挨拶
#
# キャラクターのアクション/アニメーションの文字列名を GameActions.EmoteAction に送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # アクション名 salute が渡されます。

    # アクション名 salute が渡されます。
    UO.EmoteAction('salute')
END SUB
```

**パラメーターと実行の説明:**

- アクション名 salute が渡されます。

### 変数からの名前

```vb
# 変数からの名前
#
# キャラクターのアクション/アニメーションの文字列名を GameActions.EmoteAction に送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 文字列 action は、オブジェクト ターゲットを割り当てずに渡されます。

    # 文字列 action は、オブジェクト ターゲットを割り当てずに渡されます。
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**パラメーターと実行の説明:**

- 文字列 action は、オブジェクト ターゲットを割り当てずに渡されます。

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
