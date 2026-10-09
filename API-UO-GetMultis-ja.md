# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントによって house/multi として認識される、ロードされたオブジェクトのリスト。

## 正確な構文

```text
UO.GetMultis() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array<Integer> - IsHouse が 1 を返す serial ワールド アイテム。そのようなオブジェクトがない場合は、空の Array。これは ID の家であり、グラフィックス コンポーネントのリストでも、座標でも、サーバー上のすべての家のリストでもありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- データはロードされたワールド アイテムから読み取られます。 1 つの家のコンポーネントの場合は、GetMultiAllParts(serial) を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

クライアントによって home/multi として認識されるロードされたオブジェクトのリスト。この段階では、`GetWorldItems`、`IsHouse` が呼び出されます。クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。 Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。データはロードされたワールド アイテムから読み取られます。 1 つの家のコンポーネントには、GetMultiAllParts(serial) を使用します。

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

`GetWorldItems` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWorldItems`.

#### 3. IsHouse

`IsHouse` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsHouse`.

外部コマンドの結果: Array<Integer> - serial ワールド オブジェクト。IsHouse は 1 を返します。そのようなオブジェクトがない場合は、空の Array。これは ID の家であり、グラフィックス コンポーネントのリストでも、座標でも、サーバー上のすべての家のリストでもありません。


## 使用例

### リストのサイズを取得する

```vb
# リストのサイズを取得する
#
# クライアントによって house/multi として認識される、ロードされたオブジェクトのリスト。
#
# Array<Integer> - IsHouse が 1 を返す serial ワールド アイテム。そのようなオブジェクトがない場合は、空の Array。これは ID
# の家であり、グラフィックス コンポーネントのリストでも、座標でも、サーバー上のすべての家のリストでもありません。

SUB Main()
    # パラメータはありません。家/multiのロード済みアイテムが選択されています。
    # 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

    # パラメータはありません。家/multiのロード済みアイテムが選択されています。
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。家/multiのロード済みアイテムが選択されています。
- 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

### 見つかったすべての ID をバイパスします

```vb
# 見つかったすべての ID をバイパスします
#
# クライアントによって house/multi として認識される、ロードされたオブジェクトのリスト。
#
# Array<Integer> - IsHouse が 1 を返す serial ワールド アイテム。そのようなオブジェクトがない場合は、空の Array。これは ID
# の家であり、グラフィックス コンポーネントのリストでも、座標でも、サーバー上のすべての家のリストでもありません。

SUB Main()
    # パラメータはありません。家/multiのロード済みアイテムが選択されています。
    # items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

    # パラメータはありません。家/multiのロード済みアイテムが選択されています。
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。家/multiのロード済みアイテムが選択されています。
- items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

### 読む前に最初のエントリを確認してください

```vb
# 読む前に最初のエントリを確認してください
#
# クライアントによって house/multi として認識される、ロードされたオブジェクトのリスト。
#
# Array<Integer> - IsHouse が 1 を返す serial ワールド アイテム。そのようなオブジェクトがない場合は、空の Array。これは ID
# の家であり、グラフィックス コンポーネントのリストでも、座標でも、サーバー上のすべての家のリストでもありません。

SUB Main()
    # パラメータはありません。家/multiのロード済みアイテムが選択されています。
    # スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

    # パラメータはありません。家/multiのロード済みアイテムが選択されています。
    VAR items = UO.GetMultis()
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

- パラメータはありません。家/multiのロード済みアイテムが選択されています。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
