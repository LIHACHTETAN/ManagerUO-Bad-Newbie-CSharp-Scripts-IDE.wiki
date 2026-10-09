# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。

## 正確な構文

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## パラメーター

- `x` — セル Integer の座標 X。
- `y` — セル Integer の座標 Y。
- `map` — カード番号; World.MapIndex と一致し、World.Map が存在する必要があります。
- `tileStart` — 有効な下限値 Graphic。
- `tileEnd` — 含まれる上限は Graphic。逆の範囲は再配置されず、一致は生成されません。
- `uoPath` — 互換性設定は String に変換されますが、現在の bridge はそれを使用せず、他の UO ファイル フォルダーをロードしません。

## 戻り値

Array Integer フラット 4 [graphic、x、y、z、graphic、x、y、z、...]。マップ エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。

## 動作

- 歩いて行こう World.Map.GetTile(x,y).TNext そして小切手 tileStart<=Graphic<=tileEnd。オブジェクト タイプは個別にフィルタリングされません。これは単なるセルではなく、一連のセルです。 statics.
- このコマンドは、クライアントのロードされたジオメトリを読み取ります。別の map/facet からのデータはロードされません。 uoPath パラメータは、ファイルのダウンロードには使用されません。エントリの数は、配列/4 の長さと同じです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetTileXYM

マッチを読み取ります graphic ID 現在ロードされているゲーム マップのセルのオブジェクトのチェーンから。この段階では、彼らは次のように呼ばれます `GetTileXYM`。歩いて行こう World.Map.GetTile(x,y).TNext そして小切手 tileStart<=Graphic<=tileEnd。オブジェクト タイプは個別にフィルタリングされません。これは単なるセルではなく、一連のセルです。 statics。このコマンドは、クライアントのロードされたジオメトリを読み取ります。他人からのデータ map/facet ロードされていません。パラメータ uoPath ファイルのダウンロードには使用されません。エントリの数は配列の長さに等しい/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetTileXYM`.

#### 2. GetTileXYM

`GetTileXYM` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTileXYM`.

外部コマンドの結果: Array Integer (フラット 4 付き) [graphic,x,y,z,graphic,x,y,z,...]。マップ エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。


## 使用例

### 現在のセルのすべてのグラフ

```vb
# 現在のセルのすべてのグラフ
#
# 現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。
#
# Array Integer フラット 4 [graphic、x、y、z、graphic、x、y、z、...]。マップ
# エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。

SUB Main()
    # 各エントリには 4 つの Integer が必要です。

    # 各エントリには 4 つの Integer が必要です。
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**パラメーターと実行の説明:**

- 各エントリには 4 つの Integer が必要です。

### graphic と高さを印刷します

```vb
# graphic と高さを印刷します
#
# 現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。
#
# Array Integer フラット 4 [graphic、x、y、z、graphic、x、y、z、...]。マップ
# エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。

SUB Main()
    # インデックス i そして i+3 対応する graphic そして z エントリーは1つ。

    # インデックス i そして i+3 対応する graphic そして z エントリーは1つ。
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- インデックス i そして i+3 対応する graphic そして z エントリーは1つ。

### リバースレンジ

```vb
# リバースレンジ
#
# 現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。
#
# Array Integer フラット 4 [graphic、x、y、z、graphic、x、y、z、...]。マップ
# エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。

SUB Main()
    # 範囲 100..99 には graphic が含まれず、空の配列が生成されます。

    # 範囲 100..99 には graphic が含まれず、空の配列が生成されます。
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**パラメーターと実行の説明:**

- 範囲 100..99 には graphic が含まれず、空の配列が生成されます。

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
