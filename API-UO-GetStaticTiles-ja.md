# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のマップの 1 つのセルの地上のエントリを読み取ります。

## 正確な構文

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## パラメーター

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

## 戻り値

Array は、Integer と `[graphic0, z0, hue0, graphic1, z1, hue1, …]` のトリプルのフラット シーケンスです。エントリの数は、配列の長さ / 3 と同じです。エントリ i の場合、graphic は `[i*3]` にあり、Z は `[i*3+1]` にあり、hue は `[i*3+2]` にあります。空の配列は、エントリがない、またはアクセスできないカード/セルを意味します。 Serial とレイヤー番号はここでは返されません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata の機器のプロパティであり、index はセル エントリのシリアル番号です。
- 現在の bridge には、セル チェーン内の Static、Multi、およびワールド Item がリストされています。コマンドの名前は、結果を statics.mul レコードのみに限定しません。チェーン順序は、Z による並べ替えを保証しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetStaticTiles

現在のマップの 1 つのセルの地上のエントリを読み取ります。この段階で、`GetStaticTiles` が呼び出されます。データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。配列インデックスは 0 で始まります。フィールドを読む前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata からの機器のプロパティであり、index はセル エントリのシリアル番号です。現在の bridge には、セル チェーン内の Static、Multi、およびワールド Item がリストされています。コマンドの名前は、結果を statics.mul レコードのみに限定しません。チェーン順序は、Z によるソートを保証するものではありません。

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetStaticTiles`.

#### 2. GetStaticTiles

`GetStaticTiles` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetStaticTiles`.

外部コマンドの結果: Array は、Integer と `[graphic0, z0, hue0, graphic1, z1, hue1, …]` のトリプルのフラット シーケンスです。エントリの数は、配列の長さ / 3 と同じです。エントリ i の場合、graphic は `[i*3]` にあり、Z は `[i*3+1]` にあり、hue は `[i*3+2]` にあります。空の配列は、エントリがない、またはアクセスできないカード/セルを意味します。 Serial とレイヤー番号はここでは返されません。


## 使用例

### セルのエントリを数える

```vb
# セルのエントリを数える
#
# 現在のマップの 1 つのセルの地上のエントリを読み取ります。
#
# Array は、Integer と `[graphic0, z0, hue0, graphic1, z1, hue1, …]` のトリプルのフラット
# シーケンスです。エントリの数は、配列の長さ / 3 と同じです。エントリ i の場合、graphic は `[i*3]` にあり、Z は `[i*3+1]` にあり、hue は
# `[i*3+2]` にあります。空の配列は、エントリがない、またはアクセスできないカード/セルを意味します。 Serial とレイヤー番号はここでは返されません。

SUB Main()
    # x/y/map 現在のセルを選択します。
    # 配列の長さはフィールドの数です。 3 で割るとレコード数が得られます。

    # x/y/map 現在のセルを選択します。
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**パラメーターと実行の説明:**

- x/y/map 現在のセルを選択します。
- 配列の長さはフィールドの数です。 3 で割るとレコード数が得られます。

### graphic とすべてのレコードの高さを反復処理します。

```vb
# graphic とすべてのレコードの高さを反復処理します。
#
# 現在のマップの 1 つのセルの地上のエントリを読み取ります。
#
# Array は、Integer と `[graphic0, z0, hue0, graphic1, z1, hue1, …]` のトリプルのフラット
# シーケンスです。エントリの数は、配列の長さ / 3 と同じです。エントリ i の場合、graphic は `[i*3]` にあり、Z は `[i*3+1]` にあり、hue は
# `[i*3+2]` にあります。空の配列は、エントリがない、またはアクセスできないカード/セルを意味します。 Serial とレイヤー番号はここでは返されません。

SUB Main()
    # offset は、次のトリプルの最初のフィールドのインデックスで、3 ずつ増加します。
    # 検査 offset+2 レコード全体の読み取りを保護します。

    # offset は、次のトリプルの最初のフィールドのインデックスで、3 ずつ増加します。
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**パラメーターと実行の説明:**

- offset は、次のトリプルの最初のフィールドのインデックスで、3 ずつ増加します。
- 検査 offset+2 レコード全体の読み取りを保護します。

### hue の最初のエントリを読み取る

```vb
# hue の最初のエントリを読み取る
#
# 現在のマップの 1 つのセルの地上のエントリを読み取ります。
#
# Array は、Integer と `[graphic0, z0, hue0, graphic1, z1, hue1, …]` のトリプルのフラット
# シーケンスです。エントリの数は、配列の長さ / 3 と同じです。エントリ i の場合、graphic は `[i*3]` にあり、Z は `[i*3+1]` にあり、hue は
# `[i*3+2]` にあります。空の配列は、エントリがない、またはアクセスできないカード/セルを意味します。 Serial とレイヤー番号はここでは返されません。

SUB Main()
    # x+1 隣接するセルを選択します。
    # tiles[2] — 最初のレコードの色。これは 3 番目のタイルではありません。

    # x+1 隣接するセルを選択します。
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- x+1 隣接するセルを選択します。
- tiles[2] — 最初のレコードの色。これは 3 番目のタイルではありません。

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
