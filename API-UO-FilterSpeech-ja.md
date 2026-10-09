# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアント音声フィルターを有効または無効にします。

## 正確な構文

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
```

## パラメーター

- `enabled` — オプションの値: 引数を指定しないと、フィルターが有効になります。 0 はオフになり、ゼロ以外の Integer はオンになります。

## 戻り値

Unit - 戻り値はありません。

## 動作

- 正規化されたフラグを runtime state に書き込み、マネージャーに渡します。フィルターはクライアントの処理に影響します。サーバー イベントとその他のログ設定は分離されたままになります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

クライアント音声フィルターを有効または無効にします。この段階で、`SetSpeechFilter` が呼び出されます。 `SpeechFilter` のステータスが読み取られるか変更されます。正規化されたフラグを runtime state に書き込み、マネージャーに渡します。フィルターはクライアントの処理に影響します。サーバー イベントとその他のログ設定は分離されたままになります。

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

`SetSpeechFilter` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`SetSpeechFilter` が呼び出されます。

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetSpeechFilter`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 引数なしで有効にする

```vb
# 引数なしで有効にする
#
# クライアント音声フィルターを有効または無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 引数の数がゼロの場合は、読み取りではなく含めることを意味します。

    # 引数の数がゼロの場合は、読み取りではなく含めることを意味します。
    UO.FilterSpeech()
END SUB
```

**パラメーターと実行の説明:**

- 引数の数がゼロの場合は、読み取りではなく含めることを意味します。

### オフにする

```vb
# オフにする
#
# クライアント音声フィルターを有効または無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 明示的な 0 はクライアント フィルターをオフにします。

    # 明示的な 0 はクライアント フィルターをオフにします。
    UO.FilterSpeech(0)
END SUB
```

**パラメーターと実行の説明:**

- 明示的な 0 はクライアント フィルターをオフにします。

### オンにしてからオフにする

```vb
# オンにしてからオフにする
#
# クライアント音声フィルターを有効または無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # フィルターがオンになり、明らかにオフ状態に戻ります。

    # フィルターがオンになり、明らかにオフ状態に戻ります。
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**パラメーターと実行の説明:**

- フィルターがオンになり、明らかにオフ状態に戻ります。

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
