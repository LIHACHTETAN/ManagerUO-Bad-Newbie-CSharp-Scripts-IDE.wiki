# UO.GetFoundItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後の通常検索のリスト ID のコピーを作成します。

## 正確な構文

```text
UO.GetFoundItems() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array<Integer> は、最後の検索順の別の配列 serial/ID です。一致するものがなかった場合は、Array を空にします。 graphic、hue、Amountは含まれません。返された配列を変更しても、保存された検索リストは編集されません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- データは、このスクリプトの最後の通常検索に属します。 FindType と 1 ～ 5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致するものがない新しい検索では、FindItem、FindCount、および FindFullQuantity がリセットされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

最後の通常検索のリスト ID のコピーを作成します。この段階で、`GetFoundItems` が呼び出されます。クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。 Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。データは、このスクリプトの最後の通常検索に属します。 FindType と 1 ～ 5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。一致するものがない新しい検索では、FindItem、FindCount、および FindFullQuantity がリセットされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

```csharp
case "getfounditems":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

`GetFoundItems` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetFoundItems`.

外部コマンドの結果: Array<Integer> - 最後の検索順の別の配列 serial/ID。一致するものがなかった場合は、Array を空にします。 graphic、hue、Amountは含まれません。返された配列を変更しても、保存された検索リストは編集されません。


## 使用例

### リストのサイズを取得する

```vb
# リストのサイズを取得する
#
# 最後の通常検索のリスト ID のコピーを作成します。
#
# Array<Integer> は、最後の検索順の別の配列 serial/ID です。一致するものがなかった場合は、Array を空にします。
# graphic、hue、Amountは含まれません。返された配列を変更しても、保存された検索リストは編集されません。

SUB Main()
    # バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
    # 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

    # バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
- 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

### 見つかったすべての ID をバイパスします

```vb
# 見つかったすべての ID をバイパスします
#
# 最後の通常検索のリスト ID のコピーを作成します。
#
# Array<Integer> は、最後の検索順の別の配列 serial/ID です。一致するものがなかった場合は、Array を空にします。
# graphic、hue、Amountは含まれません。返された配列を変更しても、保存された検索リストは編集されません。

SUB Main()
    # バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
    # items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

    # バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
- items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

### 読む前に最初のエントリを確認してください

```vb
# 読む前に最初のエントリを確認してください
#
# 最後の通常検索のリスト ID のコピーを作成します。
#
# Array<Integer> は、最後の検索順の別の配列 serial/ID です。一致するものがなかった場合は、Array を空にします。
# graphic、hue、Amountは含まれません。返された配列を変更しても、保存された検索リストは編集されません。

SUB Main()
    # バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
    # スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

    # バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- バックパックのゴールドは通常のFindTypeが既製です。パラメータはありません。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

---

[ru](API-UO-GetFoundItems) · [en](API-UO-GetFoundItems-en) · [uk](API-UO-GetFoundItems-uk) · [de](API-UO-GetFoundItems-de) · [fr](API-UO-GetFoundItems-fr) · [it](API-UO-GetFoundItems-it) · [es](API-UO-GetFoundItems-es) · [zh-tw](API-UO-GetFoundItems-zh-tw) · [ja](API-UO-GetFoundItems-ja) · [ko](API-UO-GetFoundItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
