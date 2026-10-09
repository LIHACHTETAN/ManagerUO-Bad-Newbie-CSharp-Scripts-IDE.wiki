# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

UseAbility 経由で現在の武器の選択された能力を切り替えます。すでに選択されている能力を再度呼び出すと、選択が削除されます。

## 正確な構文

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## パラメーター

- `abilityName` — ResolveClassicUOAbilityId によって解決される能力名または番号文字列。不明な値は 0 になります。
- `abilityId` — 1 からカタログ長さ AbilityData.Abilities までの Integer。能力は現在のキャラクターの primary または secondary と一致する必要があります。

## 戻り値

Integer 1 - クライアントは現在の primary/secondary 能力を呼び出しました。 0 - キャラクターがありません、不明な ID、または能力が現在の武器と一致しません。

## 動作

- 1 は、サーバーによる成功したヒットやリソース ドレインではなく、クライアント リクエストの受け入れを記述します。現在の primary/secondary アビリティではない ID は、カタログに含まれている場合でも、0 を返します。
- GameActions.UsePrimaryAbility/UseSecondaryAbility は 0x80 ビットをチェックします。ビットがオフの場合、他のオプションの選択を解除し、選択した能力を送信します。すでにオンになっている場合は、ID 0 を送信してオフにします。次にビットが切り替わります。 1 を返すと、シャットダウンを含む、このクライアント ブランチへの呼び出しが確認されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. UseAbility

現在の武器の選択された能力を有効にします。どちらの形式でも、UO.UseAbility と同じ UseAbility を使用します。この段階では、`ResolveAbility`、`UseAbility` が呼び出されます。 1 は、サーバーによる成功したヒットやリソース ドレインではなく、クライアント リクエストの受け入れを記述します。現在の primary/secondary の能力ではない ID は、カタログに載っている場合でも 0 を返します。

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UseAbility`.

#### 2. UseAbility

`UseAbility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`UseAbility` が呼び出されます。

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UseAbility`.

#### 3. ResolveAbility

`ResolveAbility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ResolveAbility`.

#### 4. UseAbility

`UseAbility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseAbility`.

#### 5. ResolveClassicUOAbilityId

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

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility は 0x80 ビットをチェックします。ビットがオフの場合、他のオプションの選択を解除し、選択した能力を送信します。すでにオンになっている場合は、ID 0 を送信してオフにします。次にビットが切り替わります。 1 を返すと、シャットダウンを含む、このクライアント ブランチへの呼び出しが確認されます。

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/GameActions.cs`; 機能 `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility は 0x80 ビットをチェックします。ビットがオフの場合、他のオプションの選択を解除し、選択した能力を送信します。すでにオンになっている場合は、ID 0 を送信してオフにします。次にビットが切り替わります。 1 を返すと、シャットダウンを含む、このクライアント ブランチへの呼び出しが確認されます。

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/GameActions.cs`; 機能 `UseSecondaryAbility`.

外部コマンドの結果: Integer 1 - クライアントは現在の primary/secondary 機能を呼び出しました。 0 - キャラクターがありません、不明な ID、または能力が現在の武器と一致しません。


## 使用例

### アビリティ名を解決する

```vb
# アビリティ名を解決する
#
# UseAbility 経由で現在の武器の選択された能力を切り替えます。すでに選択されている能力を再度呼び出すと、選択が削除されます。
#
# Integer 1 - クライアントは現在の primary/secondary 能力を呼び出しました。 0 - キャラクターがありません、不明な
# ID、または能力が現在の武器と一致しません。

SUB Main()
    # カタログ内の入手可能性は、武器のマッチングとは別のものです。

    # カタログ内の入手可能性は、武器のマッチングとは別のものです。
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- カタログ内の入手可能性は、武器のマッチングとは別のものです。

### 名前で呼ぶ

```vb
# 名前で呼ぶ
#
# UseAbility 経由で現在の武器の選択された能力を切り替えます。すでに選択されている能力を再度呼び出すと、選択が削除されます。
#
# Integer 1 - クライアントは現在の primary/secondary 能力を呼び出しました。 0 - キャラクターがありません、不明な
# ID、または能力が現在の武器と一致しません。

SUB Main()
    # 名前は ID に解決され、現在の武器と照合されます。

    # 名前は ID に解決され、現在の武器と照合されます。
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**パラメーターと実行の説明:**

- 名前は ID に解決され、現在の武器と照合されます。

### 無効なID

```vb
# 無効なID
#
# UseAbility 経由で現在の武器の選択された能力を切り替えます。すでに選択されている能力を再度呼び出すと、選択が削除されます。
#
# Integer 1 - クライアントは現在の primary/secondary 能力を呼び出しました。 0 - キャラクターがありません、不明な
# ID、または能力が現在の武器と一致しません。

SUB Main()
    # ゼロはディレクトリの外にあり、アクティブ化せずに 0 を返します。

    # ゼロはディレクトリの外にあり、アクティブ化せずに 0 を返します。
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**パラメーターと実行の説明:**

- ゼロはディレクトリの外にあり、アクティブ化せずに 0 を返します。

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
