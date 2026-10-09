# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアント天気フィルターを有効または無効にします。

## 正確な構文

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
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

クライアント天気フィルターを有効または無効にします。この段階で、`SetWeatherFilter` が呼び出されます。 `WeatherFilter` のステータスが読み取られるか変更されます。正規化されたフラグを runtime state に書き込み、マネージャーに渡します。フィルターはクライアントの処理に影響します。サーバー イベントとその他のログ設定は分離されたままになります。

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

`SetWeatherFilter` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`SetWeatherFilter` が呼び出されます。

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetWeatherFilter`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 引数なしで有効にする

```vb
# 引数なしで有効にする
#
# クライアント天気フィルターを有効または無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 引数の数がゼロの場合は、読み取りではなく含めることを意味します。

    # 引数の数がゼロの場合は、読み取りではなく含めることを意味します。
    UO.FilterWeather()
END SUB
```

**パラメーターと実行の説明:**

- 引数の数がゼロの場合は、読み取りではなく含めることを意味します。

### オフにする

```vb
# オフにする
#
# クライアント天気フィルターを有効または無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 明示的な 0 はクライアント フィルターをオフにします。

    # 明示的な 0 はクライアント フィルターをオフにします。
    UO.FilterWeather(0)
END SUB
```

**パラメーターと実行の説明:**

- 明示的な 0 はクライアント フィルターをオフにします。

### オンにしてからオフにする

```vb
# オンにしてからオフにする
#
# クライアント天気フィルターを有効または無効にします。
#
# Unit - 戻り値はありません。

SUB Main()
    # フィルターがオンになり、明らかにオフ状態に戻ります。

    # フィルターがオンになり、明らかにオフ状態に戻ります。
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**パラメーターと実行の説明:**

- フィルターがオンになり、明らかにオフ状態に戻ります。

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
