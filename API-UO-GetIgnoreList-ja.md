# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。

## 正確な構文

```text
UO.GetIgnoreList() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array<Integer> — Ignore リストの serial を ID の昇順で並べます。リストが空の場合は、空の Array。 ID はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- クライアントでは、このセットはプロファイル スクリプトの一般的な状態に属します。配列は次のコピーです: IgnoreOff(serial) は 1 つの例外をクリアし、IgnoreReset はすべての serial をクリアします。選択した type/hue ルールは無効になりません。 SelectIgnoreList、DeleteIgnoreList、または ClearIgnoreList が必要です。引数のない GetContent/GetEquipment および GetWorldItems は、このフィルター自体を適用しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。この段階で、`GetIgnoreList` が呼び出されます。クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。 Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。クライアントでは、このセットはプロファイル スクリプトの一般的な状態に属します。配列はコピーです。IgnoreOff(serial) は 1 つの例外をクリアし、IgnoreReset はすべての serial をクリアします。選択した type/hue ルールは無効になりません。 SelectIgnoreList、DeleteIgnoreList、または ClearIgnoreList が必要です。引数のない GetContent/GetEquipment および GetWorldItems は、このフィルター自体を適用しません。

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

`GetIgnoreList` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `IgnoredSerials` のステータスが読み取られるか変更されます。

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetIgnoreList`.

外部コマンドの概要: Array<Integer> — serial から Ignore- 昇順のリスト ID。空の Array リストが空の場合。 ID もう世界には存在しないかもしれない。これらは検索ルールであり、表示される項目のリストではありません。


## 使用例

### リストのサイズを取得する

```vb
# リストのサイズを取得する
#
# Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。
# AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。
#
# Array<Integer> — Ignore リストの serial を ID の昇順で並べます。リストが空の場合は、空の Array。 ID
# はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

SUB Main()
    # パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
    # 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

    # パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
- 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

### 見つかったすべての ID をバイパスします

```vb
# 見つかったすべての ID をバイパスします
#
# Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。
# AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。
#
# Array<Integer> — Ignore リストの serial を ID の昇順で並べます。リストが空の場合は、空の Array。 ID
# はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

SUB Main()
    # パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
    # items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

    # パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
- items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

### 読む前に最初のエントリを確認してください

```vb
# 読む前に最初のエントリを確認してください
#
# Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。
# AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。
#
# Array<Integer> — Ignore リストの serial を ID の昇順で並べます。リストが空の場合は、空の Array。 ID
# はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

SUB Main()
    # パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
    # スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

    # パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
    VAR items = UO.GetIgnoreList()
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

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue がないことを意味するものではありません。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
