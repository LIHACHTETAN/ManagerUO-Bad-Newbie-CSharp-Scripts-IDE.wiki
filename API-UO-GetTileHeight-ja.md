# UO.GetTileHeight

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

tiledata エントリから graphic の高さを読み取ります。

## 正確な構文

```text
UO.GetTileHeight(group:Any, tileId:Any) -> Integer
```

## パラメーター

- `group` — 0 - 土地テーブル (land); 1 - 静的 graphic のテーブル。実装では、ゼロ以外の group は 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — Graphic/type は tiledata にレコードを記録します。通常は整数 0…65535 です。これは、オブジェクトの serial やセル内の静的なインデックスではありません。

## 戻り値

Integer - tiledata からの Z 単位でのグラフィックの高さ。これはグラフィックの高さのサイズであり、ベース Z のワールド座標ではありません。地上、エントリの欠落、または高度がゼロの場合は、0 が返されます。身長そのものがクロスカントリー能力を証明するものではありません。

## 動作

- このコマンドは、graphic 参照エントリを読み取ります。世界座標は必要ありません。 tileId が同じであっても、group=0 と group=1 は異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetTileHeight

tiledata エントリから graphic の高さを読み取ります。この段階で、`GetTileDataProperties` が呼び出されます。このコマンドは、graphic 参照エントリを読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

```csharp
public int GetTileHeight(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetTileHeight`.

#### 2. GetTileDataProperties

`GetTileDataProperties` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTileDataProperties`.

外部コマンドの結果: Integer - tiledata からの Z 単位でのグラフィックの高さ。これはグラフィックの高さのサイズであり、ベース Z のワールド座標ではありません。地上、エントリの欠落、または高度がゼロの場合は、0 が返されます。身長そのものがクロスカントリー能力を証明するものではありません。


## 使用例

### 有名な static graphic のプロパティを読む

```vb
# 有名な static graphic のプロパティを読む
#
# tiledata エントリから graphic の高さを読み取ります。
#
# Integer - tiledata からの Z 単位でのグラフィックの高さ。これはグラフィックの高さのサイズであり、ベース Z
# のワールド座標ではありません。地上、エントリの欠落、または高度がゼロの場合は、0 が返されます。身長そのものがクロスカントリー能力を証明するものではありません。

SUB Main()
    # group=1 は static tiledata を選択します。 tileId=0x0CCA - graphic ツリー。
    # value には、「戻り値」セクションで説明されている結果が含まれます。その意味は serial とは一致しません。

    # group=1 は static tiledata を選択します。 tileId=0x0CCA - graphic ツリー。
    VAR value = UO.GetTileHeight(1, 0x0CCA)
    UO.Print('Tiledata height: ' + CStr(value))
END SUB
```

**パラメーターと実行の説明:**

- group=1 は static tiledata を選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味は serial とは一致しません。

### 見つかったアイテムの graphic プロパティを読み取ります。

```vb
# 見つかったアイテムの graphic プロパティを読み取ります。
#
# tiledata エントリから graphic の高さを読み取ります。
#
# Integer - tiledata からの Z 単位でのグラフィックの高さ。これはグラフィックの高さのサイズであり、ベース Z
# のワールド座標ではありません。地上、エントリの欠落、または高度がゼロの場合は、0 が返されます。身長そのものがクロスカントリー能力を証明するものではありません。

SUB Main()
    # FindType は serial を返します。 GetType は数値 graphic に変換します。
    # group=1 はアイテムに使用されます。 tileId では、item ではなく、graphic が送信されます。

    # FindType は serial を返します。 GetType は数値 graphic に変換します。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileHeight(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindType は serial を返します。 GetType は数値 graphic に変換します。
- group=1 はアイテムに使用されます。 tileId では、item ではなく、graphic が送信されます。

### 文字の下にある土地の所有物を読み取ります

```vb
# 文字の下にある土地の所有物を読み取ります
#
# tiledata エントリから graphic の高さを読み取ります。
#
# Integer - tiledata からの Z 単位でのグラフィックの高さ。これはグラフィックの高さのサイズであり、ベース Z
# のワールド座標ではありません。地上、エントリの欠落、または高度がゼロの場合は、0 が返されます。身長そのものがクロスカントリー能力を証明するものではありません。

SUB Main()
    # 最初の 2 つの引数 GetLandscapeTile は、現在のワールド X/Y です。 3 番目は現在のマップです。
    # land[0] には graphic 土地が含まれます。 group=0 は land tiledata を選択します。 GetTileLayer/GetTileHeight
    # の場合、地面は 0 になります。

    # 最初の 2 つの引数 GetLandscapeTile は、現在のワールド X/Y です。 3 番目は現在のマップです。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileHeight(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の 2 つの引数 GetLandscapeTile は、現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic 土地が含まれます。 group=0 は land tiledata を選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 になります。

---

[ru](API-UO-GetTileHeight) · [en](API-UO-GetTileHeight-en) · [uk](API-UO-GetTileHeight-uk) · [de](API-UO-GetTileHeight-de) · [fr](API-UO-GetTileHeight-fr) · [it](API-UO-GetTileHeight-it) · [es](API-UO-GetTileHeight-es) · [zh-tw](API-UO-GetTileHeight-zh-tw) · [ja](API-UO-GetTileHeight-ja) · [ko](API-UO-GetTileHeight-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
