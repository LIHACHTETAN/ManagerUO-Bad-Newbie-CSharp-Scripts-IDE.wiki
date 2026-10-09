# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

tiledata エントリから graphic プロパティ ビットマスクを読み取ります。

## 正確な構文

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## パラメーター

- `group` — 0 - 土地テーブル (land); 1 - 静的 graphic のテーブル。実装では、ゼロ以外の group は 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — Graphic/type は tiledata にレコードを記録します。通常は整数 0…65535 です。これは、オブジェクトの serial やセル内の静的なインデックスではありません。

## 戻り値

Integer — tiledata フラグの下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグがない、または無効な tileId を意味します。これはエラーの独立した兆候ではなく、Boolean でもありません。複数のプロパティを同時に設定できます。

## 動作

- このコマンドは、graphic 参照エントリを読み取ります。世界座標は必要ありません。 tileId が同じであっても、group=0 と group=1 は異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetTileFlags

tiledata エントリから graphic プロパティ ビットマスクを読み取ります。この段階で、`GetTileFlags` が呼び出されます。このコマンドは、graphic 参照エントリを読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetTileFlags`.

#### 2. GetTileFlags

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

外部コマンドの結果: Integer - フラグ tiledata の下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグがない、または無効な tileId を意味します。これはエラーの独立した兆候ではなく、Boolean でもありません。複数のプロパティを同時に設定できます。


## 使用例

### 有名な static graphic のプロパティを読む

```vb
# 有名な static graphic のプロパティを読む
#
# tiledata エントリから graphic プロパティ ビットマスクを読み取ります。
#
# Integer — tiledata フラグの下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグがない、または無効な tileId
# を意味します。これはエラーの独立した兆候ではなく、Boolean でもありません。複数のプロパティを同時に設定できます。

SUB Main()
    # group=1 は static tiledata を選択します。 tileId=0x0CCA - graphic ツリー。
    # value には、「戻り値」セクションで説明されている結果が含まれます。その意味は serial とは一致しません。

    # group=1 は static tiledata を選択します。 tileId=0x0CCA - graphic ツリー。
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- group=1 は static tiledata を選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味は serial とは一致しません。

### 見つかったアイテムの graphic プロパティを読み取ります。

```vb
# 見つかったアイテムの graphic プロパティを読み取ります。
#
# tiledata エントリから graphic プロパティ ビットマスクを読み取ります。
#
# Integer — tiledata フラグの下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグがない、または無効な tileId
# を意味します。これはエラーの独立した兆候ではなく、Boolean でもありません。複数のプロパティを同時に設定できます。

SUB Main()
    # FindType は serial を返します。 GetType は数値 graphic に変換します。
    # group=1 はアイテムに使用されます。 tileId では、item ではなく、graphic が送信されます。

    # FindType は serial を返します。 GetType は数値 graphic に変換します。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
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
# tiledata エントリから graphic プロパティ ビットマスクを読み取ります。
#
# Integer — tiledata フラグの下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグがない、または無効な tileId
# を意味します。これはエラーの独立した兆候ではなく、Boolean でもありません。複数のプロパティを同時に設定できます。

SUB Main()
    # 最初の 2 つの引数 GetLandscapeTile は、現在のワールド X/Y です。 3 番目は現在のマップです。
    # land[0] には graphic 土地が含まれます。 group=0 は land tiledata を選択します。 GetTileLayer/GetTileHeight
    # の場合、地面は 0 になります。

    # 最初の 2 つの引数 GetLandscapeTile は、現在のワールド X/Y です。 3 番目は現在のマップです。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の 2 つの引数 GetLandscapeTile は、現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic 土地が含まれます。 group=0 は land tiledata を選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 になります。

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
