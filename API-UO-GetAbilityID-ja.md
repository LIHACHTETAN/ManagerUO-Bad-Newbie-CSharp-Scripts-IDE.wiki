# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ID クライアント ディレクトリ内の武器能力名または数値文字列を解決します。

## 正確な構文

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## パラメーター

- `abilityName` — String: 名前 AbilityData、名前 enum Ability、または 10 進数の ID。名前を比較する場合、スペース/句読点は削除され、大文字と小文字は区別されません。

## 戻り値

Integer 1..AbilityData.Abilities.Length - 既知の能力。 0 - 不明な名前、空の正規化文字列、またはディレクトリ外の数値 ID。

## 動作

- ResolveClassicUOAbilityId は、最初に 10 進数の int を解析し、次に正規化されたディレクトリ名と enum を比較します。このコマンドは、能力を有効にしたり、現在の武器との互換性を確認したりしません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetAbilityID

ID クライアント ディレクトリ内の武器能力名または数値文字列を解決します。この段階で、`ResolveAbility` が呼び出されます。 ResolveClassicUOAbilityId は、最初に 10 進数の int を解析し、次に正規化されたディレクトリ名と enum を比較します。このコマンドは、能力を有効にしたり、現在の武器との互換性を確認したりしません。

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetAbilityID`.

#### 2. ResolveAbility

`ResolveAbility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

`ResolveClassicUOAbilityId` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ResolveClassicUOAbilityId`.

外部コマンドの結果: Integer 1..AbilityData.Abilities.Length - 既知の能力。 0 - 不明な名前、空の正規化文字列、またはディレクトリ外の数値 ID。


## 使用例

### 名前の解決

```vb
# 名前の解決
#
# ID クライアント ディレクトリ内の武器能力名または数値文字列を解決します。
#
# Integer 1..AbilityData.Abilities.Length - 既知の能力。 0 - 不明な名前、空の正規化文字列、またはディレクトリ外の数値 ID。

SUB Main()
    # 数字はカタログのIDを表しており、能力の使用を表すものではありません。

    # 数字はカタログのIDを表しており、能力の使用を表すものではありません。
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**パラメーターと実行の説明:**

- 数字はカタログのIDを表しており、能力の使用を表すものではありません。

### 数値文字列

```vb
# 数値文字列
#
# ID クライアント ディレクトリ内の武器能力名または数値文字列を解決します。
#
# Integer 1..AbilityData.Abilities.Length - 既知の能力。 0 - 不明な名前、空の正規化文字列、またはディレクトリ外の数値 ID。

SUB Main()
    # 文字列 1 は、リゾルバーの数値パスを通過します。

    # 文字列 1 は、リゾルバーの数値パスを通過します。
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**パラメーターと実行の説明:**

- 文字列 1 は、リゾルバーの数値パスを通過します。

### 不明な名前

```vb
# 不明な名前
#
# ID クライアント ディレクトリ内の武器能力名または数値文字列を解決します。
#
# Integer 1..AbilityData.Abilities.Length - 既知の能力。 0 - 不明な名前、空の正規化文字列、またはディレクトリ外の数値 ID。

SUB Main()
    # 名前が欠落している場合は、0 が返されます。

    # 名前が欠落している場合は、0 が返されます。
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**パラメーターと実行の説明:**

- 名前が欠落している場合は、0 が返されます。

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
