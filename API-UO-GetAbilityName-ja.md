# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ID ディレクトリから武器の能力の名前を返します。

## 正確な構文

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## パラメーター

- `abilityId` — Integer: インデックス作成 ID から始まる 1; bridge 読む AbilityData.Abilities[abilityId-1].

## 戻り値

String ディレクトリ名。 ID が 1 未満、またはディレクトリ長より大きい場合は、空の文字列が返されます。

## 動作

- 読み取りはローカルであり、能力はアクティブになりません。カタログ上のIDは、現在の武器にその能力が存在することを意味するものではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetAbilityName

ID ディレクトリから武器の能力の名前を返します。この段階で、`GetAbilityName` が呼び出されます。読み取りはローカルであり、能力はアクティブになりません。カタログ上のIDは、現在の武器にその能力が存在することを意味するものではありません。

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetAbilityName`.

#### 2. GetAbilityName

`GetAbilityName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetAbilityName`.

外部コマンドの結果: String ディレクトリ名。 ID が 1 未満、またはディレクトリ長より大きい場合は、空の文字列が返されます。


## 使用例

### 名

```vb
# 名
#
# ID ディレクトリから武器の能力の名前を返します。
#
# String ディレクトリ名。 ID が 1 未満、またはディレクトリ長より大きい場合は、空の文字列が返されます。

SUB Main()
    # ID 1 は、最初のディレクトリ要素と一致します。

    # ID 1 は、最初のディレクトリ要素と一致します。
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**パラメーターと実行の説明:**

- ID 1 は、最初のディレクトリ要素と一致します。

### 逆解像度

```vb
# 逆解像度
#
# ID ディレクトリから武器の能力の名前を返します。
#
# String ディレクトリ名。 ID が 1 未満、またはディレクトリ長より大きい場合は、空の文字列が返されます。

SUB Main()
    # 名前は、リゾルバーによって検出された ID に基づいて返されます。

    # 名前は、リゾルバーによって検出された ID に基づいて返されます。
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 名前は、リゾルバーによって検出された ID に基づいて返されます。

### 無効なID

```vb
# 無効なID
#
# ID ディレクトリから武器の能力の名前を返します。
#
# String ディレクトリ名。 ID が 1 未満、またはディレクトリ長より大きい場合は、空の文字列が返されます。

SUB Main()
    # ID 0 は、長さ 0 の文字列を返します。

    # ID 0 は、長さ 0 の文字列を返します。
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**パラメーターと実行の説明:**

- ID 0 は、長さ 0 の文字列を返します。

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
