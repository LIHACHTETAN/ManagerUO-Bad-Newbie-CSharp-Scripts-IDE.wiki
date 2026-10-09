# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの有効化された戦闘能力の名前を読み取ります。

## 正確な構文

```text
UO.GetActiveAbility() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String は、起動型能力の英語名です (例: Armor Ignore)。能力がアクティブ化されていないか、キャラクターが欠落している場合は、文字列 "0"。これは、Integer 0 や ID の能力でも、成功したヒットの確認でもありません。

## 動作

- 現在のキャラクターの PrimaryAbility/SecondaryAbility フラグが読み取られます。両方がアクティブな場合は、主な能力が選択されます。アクティビティ フラグは、名前が検索される前に番号から削除されます。
- データはローカルで読み取られます。 getter自体は能力を発動せず、マナを消費しません。攻撃後、サーバーはアクティベーションを削除できます。
- プライマリディレクトリ: 

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

キャラクターの有効化された戦闘能力の名前を読み取ります。この段階で、`GetActiveAbility` が呼び出されます。現在のキャラクターの PrimaryAbility/SecondaryAbility フラグが読み取られます。両方がアクティブな場合は、主な能力が選択されます。アクティビティ フラグは、名前が検索される前に番号から削除されます。データはローカルで読み取られます。 getter自体は能力を発動せず、マナを消費しません。攻撃後、サーバーはアクティベーションを削除できます。プライマリディレクトリ: 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

`GetActiveAbility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetActiveAbility`.

外部コマンドの概要: String は、起動型能力の英語名です (例: Armor Ignore)。能力がアクティブ化されていないか、キャラクターが欠落している場合は、文字列 "0"。これは、Integer 0 や ID の能力でも、成功したヒットの確認でもありません。


## 使用例

### アクティブな能力を発揮する

```vb
# アクティブな能力を発揮する
#
# キャラクターの有効化された戦闘能力の名前を読み取ります。
#
# String は、起動型能力の英語名です (例: Armor Ignore)。能力がアクティブ化されていないか、キャラクターが欠落している場合は、文字列 "0"。これは、Integer 0
# や ID の能力でも、成功したヒットの確認でもありません。

SUB Main()
    # 引数はありません。現在のクライアントの文字が読み取られます。
    # アクティベーションがない場合は、文字列 0 が出力されます。

    # 引数はありません。現在のクライアントの文字が読み取られます。
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。現在のクライアントの文字が読み取られます。
- アクティベーションがない場合は、文字列 0 が出力されます。

### アクティブなアビリティが存在しない場合にのみプライマリ アビリティをアクティブにする

```vb
# アクティブなアビリティが存在しない場合にのみプライマリ アビリティをアクティブにする
#
# キャラクターの有効化された戦闘能力の名前を読み取ります。
#
# String は、起動型能力の英語名です (例: Armor Ignore)。能力がアクティブ化されていないか、キャラクターが欠落している場合は、文字列 "0"。これは、Integer 0
# や ID の能力でも、成功したヒットの確認でもありません。

SUB Main()
    # 比較は文字列 0 で行われます。 UsePrimaryAbilityは別途呼び出されます。
    # これはアクティベーションリクエストであり、ストライクの成功を証明するものではありません。利用可能かどうかは武器とサーバーのルールによって異なります。

    # 比較は文字列 0 で行われます。 UsePrimaryAbilityは別途呼び出されます。
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 比較は文字列 0 で行われます。 UsePrimaryAbilityは別途呼び出されます。
- これはアクティベーションリクエストであり、ストライクの成功を証明するものではありません。利用可能かどうかは武器とサーバーのルールによって異なります。

### 名前をID能力に変換

```vb
# 名前をID能力に変換
#
# キャラクターの有効化された戦闘能力の名前を読み取ります。
#
# String は、起動型能力の英語名です (例: Armor Ignore)。能力がアクティブ化されていないか、キャラクターが欠落している場合は、文字列 "0"。これは、Integer 0
# や ID の能力でも、成功したヒットの確認でもありません。

SUB Main()
    # GetAbilityID は、getter によって返された名前を受け取ります。
    # ID アビリティは serial の武器やキャラクターではありません。まず、アクティブな能力の欠如は除外されます。

    # GetAbilityID は、getter によって返された名前を受け取ります。
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetAbilityID は、getter によって返された名前を受け取ります。
- ID アビリティは serial の武器やキャラクターではありません。まず、アクティブな能力の欠如は除外されます。

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
