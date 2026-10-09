# UO.GetStaticTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

拡張ヘルプ エントリ static graphic を tiledata から読み取ります。

## 正確な構文

```text
UO.GetStaticTileData(Tile:Any) -> Any
```

## パラメーター

- `Tile` — Graphic/type レコード。serial ではなく、セル内のインデックスでもありません。静的テーブルはコマンド名自体によって選択されます。

## 戻り値

有効な graphic の 17 フィールドからの Array。 name (String) を除くすべてのフィールド Integer:

- `[0] graphic` - graphic/type レコード。
- `[1] flags` — 下位 32 フラグ ビット。
- `[2] name` - tiledata (String) からの名前。
- `[3] weight` - tiledata の重量。
- `[4] layer` — 機器レイヤー番号。
- `[5] count` は tiledata の Count フィールドであり、世界のアイテム数ではありません。
- `[6] animId` - ID アニメーション。
- `[7] hue` - tiledataからhue。
- `[8] lightIndex` — 光源インデックス。
- `[9] height` - 高さ graphic、ワールド高さ Z ではありません。
- `[10] wet` - wet がインストールされている場合は 1、それ以外の場合は 0。
- `[11] impassable` - impassable の場合は 1、それ以外の場合は 0。
- `[12] surface` - surface の場合は 1、それ以外の場合は 0。
- `[13] foliage` - foliage の場合は 1、それ以外の場合は 0。
- `[14] door` - door の場合は 1、それ以外の場合は 0。
- `[15] wall` - wall の場合は 1、それ以外の場合は 0。
- `[16] container` - container の場合は 1、それ以外の場合は 0。

無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]` が返されます。プロパティを読む前に全長を確認してください。これは、Pascal record またはオブジェクトのリストではありません。

## 動作

- このコマンドは tiledata を読み取り、ワールド内にこの graphic を持つ項目は必要ありません。フラグはリソースを説明します。この結果は、完全なルート チェックに代わるものではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

拡張ヘルプ エントリ static graphic を tiledata から読み取ります。このコマンドは tiledata を読み取り、ワールド内にこの graphic を持つ項目は必要ありません。フラグはリソースを説明します。この結果は、完全なルート チェックに代わるものではありません。

```csharp
case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

`BuildTileData` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BuildTileData`.

#### 3. BuildTileData

`BuildTileData` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BuildTileData`.

#### 4. BuildTileData

`BuildTileData` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetTileFlags`、`GetTileDataName`、`GetTileDataProperties` が呼び出されます。

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BuildTileData`.

#### 5. GetTileFlags

`GetTileFlags` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTileFlags`.

#### 6. GetTileDataName

`GetTileDataName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTileDataName`.

#### 7. GetTileDataProperties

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

外部コマンドの結果: 有効な graphic の 17 フィールドからの Array。 name (String) を除くすべてのフィールド Integer:

- `[0] graphic` - graphic/type レコード。
- `[1] flags` — 下位 32 フラグ ビット。
- `[2] name` - tiledata (String) からの名前。
- `[3] weight` - tiledata の重量。
- `[4] layer` — 機器レイヤー番号。
- `[5] count` は tiledata の Count フィールドであり、世界のアイテム数ではありません。
- `[6] animId` - ID アニメーション。
- `[7] hue` - tiledataからhue。
- `[8] lightIndex` — 光源インデックス。
- `[9] height` - 高さ graphic、ワールド高さ Z ではありません。
- `[10] wet` - wet がインストールされている場合は 1、それ以外の場合は 0。
- `[11] impassable` - impassable の場合は 1、それ以外の場合は 0。
- `[12] surface` - surface の場合は 1、それ以外の場合は 0。
- `[13] foliage` - foliage の場合は 1、それ以外の場合は 0。
- `[14] door` - door の場合は 1、それ以外の場合は 0。
- `[15] wall` - wall の場合は 1、それ以外の場合は 0。
- `[16] container` - container の場合は 1、それ以外の場合は 0。

無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]` が返されます。プロパティを読む前に全長を確認してください。これは、Pascal record またはオブジェクトのリストではありません。


## 使用例

### エントリー名を読む

```vb
# エントリー名を読む
#
# 拡張ヘルプ エントリ static graphic を tiledata から読み取ります。
#
# 有効な graphic の 17 フィールドからの Array。 name (String) を除くすべてのフィールド Integer:
#
# - `[0] graphic` - graphic/type レコード。
# - `[1] flags` — 下位 32 フラグ ビット。
# - `[2] name` - tiledata (String) からの名前。
# - `[3] weight` - tiledata の重量。
# - `[4] layer` — 機器レイヤー番号。
# - `[5] count` は tiledata の Count フィールドであり、世界のアイテム数ではありません。
# - `[6] animId` - ID アニメーション。
# - `[7] hue` - tiledataからhue。
# - `[8] lightIndex` — 光源インデックス。
# - `[9] height` - 高さ graphic、ワールド高さ Z ではありません。
# - `[10] wet` - wet がインストールされている場合は 1、それ以外の場合は 0。
# - `[11] impassable` - impassable の場合は 1、それ以外の場合は 0。
# - `[12] surface` - surface の場合は 1、それ以外の場合は 0。
# - `[13] foliage` - foliage の場合は 1、それ以外の場合は 0。
# - `[14] door` - door の場合は 1、それ以外の場合は 0。
# - `[15] wall` - wall の場合は 1、それ以外の場合は 0。
# - `[16] container` - container の場合は 1、それ以外の場合は 0。
#
# 無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]`
# が返されます。プロパティを読む前に全長を確認してください。これは、Pascal record またはオブジェクトのリストではありません。

SUB Main()
    # Tile — 選択したテーブルの数値 graphic。
    # data[2]には名前が含まれます。長さチェックにより、無効な graphic の短いエントリから完全なエントリが分離されます。

    # Tile — 選択したテーブルの数値 graphic。
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Tile — 選択したテーブルの数値 graphic。
- data[2]には名前が含まれます。長さチェックにより、無効な graphic の短いエントリから完全なエントリが分離されます。

### 個々のブールフラグを確認する

```vb
# 個々のブールフラグを確認する
#
# 拡張ヘルプ エントリ static graphic を tiledata から読み取ります。
#
# 有効な graphic の 17 フィールドからの Array。 name (String) を除くすべてのフィールド Integer:
#
# - `[0] graphic` - graphic/type レコード。
# - `[1] flags` — 下位 32 フラグ ビット。
# - `[2] name` - tiledata (String) からの名前。
# - `[3] weight` - tiledata の重量。
# - `[4] layer` — 機器レイヤー番号。
# - `[5] count` は tiledata の Count フィールドであり、世界のアイテム数ではありません。
# - `[6] animId` - ID アニメーション。
# - `[7] hue` - tiledataからhue。
# - `[8] lightIndex` — 光源インデックス。
# - `[9] height` - 高さ graphic、ワールド高さ Z ではありません。
# - `[10] wet` - wet がインストールされている場合は 1、それ以外の場合は 0。
# - `[11] impassable` - impassable の場合は 1、それ以外の場合は 0。
# - `[12] surface` - surface の場合は 1、それ以外の場合は 0。
# - `[13] foliage` - foliage の場合は 1、それ以外の場合は 0。
# - `[14] door` - door の場合は 1、それ以外の場合は 0。
# - `[15] wall` - wall の場合は 1、それ以外の場合は 0。
# - `[16] container` - container の場合は 1、それ以外の場合は 0。
#
# 無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]`
# が返されます。プロパティを読む前に全長を確認してください。これは、Pascal record またはオブジェクトのリストではありません。

SUB Main()
    # data[11] - 別のフィールド impassable: 1=true、0=false。
    # このチェックでは、セル内の他のオブジェクトやキャラクターの能力は考慮されません。

    # data[11] - 別のフィールド impassable: 1=true、0=false。
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        IF data[11] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- data[11] - 別のフィールド impassable: 1=true、0=false。
- このチェックでは、セル内の他のオブジェクトやキャラクターの能力は考慮されません。

### graphic と一般的なフラグ マスクを出力します。

```vb
# graphic と一般的なフラグ マスクを出力します。
#
# 拡張ヘルプ エントリ static graphic を tiledata から読み取ります。
#
# 有効な graphic の 17 フィールドからの Array。 name (String) を除くすべてのフィールド Integer:
#
# - `[0] graphic` - graphic/type レコード。
# - `[1] flags` — 下位 32 フラグ ビット。
# - `[2] name` - tiledata (String) からの名前。
# - `[3] weight` - tiledata の重量。
# - `[4] layer` — 機器レイヤー番号。
# - `[5] count` は tiledata の Count フィールドであり、世界のアイテム数ではありません。
# - `[6] animId` - ID アニメーション。
# - `[7] hue` - tiledataからhue。
# - `[8] lightIndex` — 光源インデックス。
# - `[9] height` - 高さ graphic、ワールド高さ Z ではありません。
# - `[10] wet` - wet がインストールされている場合は 1、それ以外の場合は 0。
# - `[11] impassable` - impassable の場合は 1、それ以外の場合は 0。
# - `[12] surface` - surface の場合は 1、それ以外の場合は 0。
# - `[13] foliage` - foliage の場合は 1、それ以外の場合は 0。
# - `[14] door` - door の場合は 1、それ以外の場合は 0。
# - `[15] wall` - wall の場合は 1、それ以外の場合は 0。
# - `[16] container` - container の場合は 1、それ以外の場合は 0。
#
# 無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]`
# が返されます。プロパティを読む前に全長を確認してください。これは、Pascal record またはオブジェクトのリストではありません。

SUB Main()
    # data[0]は送信されたgraphicを繰り返し、data[1]は一般的なフラグマスクです。
    # マスクには同時に複数のビットを含めることができます。その数値はserialではありません。

    # data[0]は送信されたgraphicを繰り返し、data[1]は一般的なフラグマスクです。
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- data[0]は送信されたgraphicを繰り返し、data[1]は一般的なフラグマスクです。
- マスクには同時に複数のビットを含めることができます。その数値はserialではありません。

---

[ru](API-UO-GetStaticTileData) · [en](API-UO-GetStaticTileData-en) · [uk](API-UO-GetStaticTileData-uk) · [de](API-UO-GetStaticTileData-de) · [fr](API-UO-GetStaticTileData-fr) · [it](API-UO-GetStaticTileData-it) · [es](API-UO-GetStaticTileData-es) · [zh-tw](API-UO-GetStaticTileData-zh-tw) · [ja](API-UO-GetStaticTileData-ja) · [ko](API-UO-GetStaticTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
