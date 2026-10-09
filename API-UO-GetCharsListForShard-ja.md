# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが認識している現在の shard のキャラクター名を返します。

## 正確な構文

```text
UO.GetCharsListForShard() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array 行。既知の名前はなく、現在の文字は空の配列です。

## 動作

- マネージャー セッションは SessionControl.Characters となります。 standalone は、account/server に対して最初に LastCharacterManager を使用します。リストが空の場合は、空の名前を付けずに LoginScene.Characters を読み取ります。その場合、現在の Player.Name が唯一の要素として使用されます。
- これらは地元では有名な名前です。このコマンドはサーバーに完全なリストを要求せず、キャッシュの鮮度も保証しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

クライアントが認識している現在の shard のキャラクター名を返します。この段階で、`GetCharactersForCurrentShard` が呼び出されます。マネージャー セッションは SessionControl.Characters を読み取ります。 standalone は、最初に account/server に LastCharacterManager を使用します。リストが空の場合は、空の名前を付けずに LoginScene.Characters を読み取ります。その場合、現在の Player.Name が唯一の要素として使用されます。これらは地元では有名な名前です。このコマンドはサーバーに完全なリストを要求せず、キャッシュの鮮度も保証しません。

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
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

#### 4. GetCharactersForCurrentShard

`GetCharactersForCurrentShard` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`ResolveProfileServerName` が呼び出されます。

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetCharactersForCurrentShard`.

外部コマンドの結果: Array 行。既知の名前はなく、現在の文字は空の配列です。


## 使用例

### 名前を印刷する

```vb
# 名前を印刷する
#
# クライアントが認識している現在の shard のキャラクター名を返します。
#
# Array 行。既知の名前はなく、現在の文字は空の配列です。

SUB Main()
    # このループは、既知の名前の実際の配列に対して動作します。

    # このループは、既知の名前の実際の配列に対して動作します。
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- このループは、既知の名前の実際の配列に対して動作します。

### 最初に知られている名前

```vb
# 最初に知られている名前
#
# クライアントが認識している現在の shard のキャラクター名を返します。
#
# Array 行。既知の名前はなく、現在の文字は空の配列です。

SUB Main()
    # 0 インデックスは空ではない配列にのみ使用されます。

    # 0 インデックスは空ではない配列にのみ使用されます。
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 インデックスは空ではない配列にのみ使用されます。

### 名前の数

```vb
# 名前の数
#
# クライアントが認識している現在の shard のキャラクター名を返します。
#
# Array 行。既知の名前はなく、現在の文字は空の配列です。

SUB Main()
    # リストのサイズは、サーバー上のアカウント スロットの数を示しません。

    # リストのサイズは、サーバー上のアカウント スロットの数を示しません。
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**パラメーターと実行の説明:**

- リストのサイズは、サーバー上のアカウント スロットの数を示しません。

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
