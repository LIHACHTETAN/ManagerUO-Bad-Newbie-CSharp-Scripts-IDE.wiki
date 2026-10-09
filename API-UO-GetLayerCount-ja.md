# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

1 つのセル内の地球以外のジオメトリ レコードをカウントします。

## 正確な構文

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## パラメーター

- `X` — ガンプ内の位置ではなく、現在のマップ セルのワールド座標 X。
- `Y` — 現在のマップ セルのワールド座標 Y。
- `WorldNum` — カード/ファセット番号; UO.WorldNum()を使用してください。現在ロードされているカードのみが読み取られます。

## 戻り値

Integer — GetStaticTiles が受信したトリプレット graphic/Z/hue の数。現在のクライアントでは、Static、Multi、および Item が考慮されます。同じ高さの複数のレコードは個別にカウントされます。空のマス/別のカードは 0 を与えます。これは、機器層の数、フロア数、一意の高さの数、および Boolean ではありません。

## 動作

- このコマンドはローカル マップを読み取り、移動や target をトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、フラグ、装備レイヤーにより意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。
- この構成は、GetLayer や ObjAtLayer ではなく、ReadStaticsXY に対応します。このクライアントには、動的アイテムとパーツ Multi が含まれています。元のリファレンス ブック Stealth では、静的カウンターについて説明しています。

### 内部関数: 呼び出しから結果まで

これは実際の C# クライアント メソッドのチェーンです。内部メソッドの名前は、追加の UO コマンドではありません。実行するコードとすべてのサポート手順を以下に示します。

#### 1. ExecuteClientApiCompatibility

GetLayerCount ブランチは、X/Y/WorldNum を GetStaticTiles に渡します。

フラット int[] の長さを 3 で除算し、Integer を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

ゲーム スレッドで X/Y/map を取得し、Map.GetTile を通じてセル オブジェクトのリストを反復処理します。

Static、Multi、および Item のフラット トリプル graphic/Z/hue を返します。これは現在のクライアントの拡張です。サンプルには、家のロードされた部分と地上のアイテムが含まれていますが、Land と Mobile は含まれていません。マップの不一致により空の配列が生成されます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

マップブロックのX/Yとloadフラグを取得します。線形インデックスを計算する前に両方の軸をチェックします。負で大きすぎる座標は null になります。

ロード/再利用された Chunk または null を返します。 load=true の場合、リソースからブロックを読み取ることができます。コールド リーディングには厳密な時間保証がありません。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

読み取りによってキャラクターが移動したり、サーバーにコマンドが送信されたりすることはありません。ジオメトリはリクエスト間で変化します。結果の配列はこの読み取りの結果であり、変更へのサブスクリプションではありません。


## 使用例

### 文字の下のレコードを数える

```vb
# 文字の下のレコードを数える
#
# 1 つのセル内の地球以外のジオメトリ レコードをカウントします。
#
# Integer — GetStaticTiles が受信したトリプレット graphic/Z/hue の数。現在のクライアントでは、Static、Multi、および Item
# が考慮されます。同じ高さの複数のレコードは個別にカウントされます。空のマス/別のカードは 0 を与えます。これは、機器層の数、フロア数、一意の高さの数、および Boolean
# ではありません。

SUB Main()
    # count — セルレコードの数。 1 は 1 つのエントリを意味し、論理的な成功ではありません。

    # count — セルレコードの数。 1 は 1 つのエントリを意味し、論理的な成功ではありません。
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**パラメーターと実行の説明:**

- count — セルレコードの数。 1 は 1 つのエントリを意味し、論理的な成功ではありません。

### 3連符を読み取って1枚の絵から数える

```vb
# 3連符を読み取って1枚の絵から数える
#
# 1 つのセル内の地球以外のジオメトリ レコードをカウントします。
#
# Integer — GetStaticTiles が受信したトリプレット graphic/Z/hue の数。現在のクライアントでは、Static、Multi、および Item
# が考慮されます。同じ高さの複数のレコードは個別にカウントされます。空のマス/別のカードは 0 を与えます。これは、機器層の数、フロア数、一意の高さの数、および Boolean
# ではありません。

SUB Main()
    # ReadStaticsXY はフラット Array を返します: graphic、Z、hue、そして次の 3 つ。
    # 長さを 3 で割ると、1 つのスナップショットのレコードがカウントされます。世界が変わった場合、別の GetLayerCount は後で別の番号を与える可能性があります。

    # ReadStaticsXY はフラット Array を返します: graphic、Z、hue、そして次の 3 つ。
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**パラメーターと実行の説明:**

- ReadStaticsXY はフラット Array を返します: graphic、Z、hue、そして次の 3 つ。
- 長さを 3 で割ると、1 つのスナップショットのレコードがカウントされます。世界が変わった場合、別の GetLayerCount は後で別の番号を与える可能性があります。

### 隣接するセルをチェックする

```vb
# 隣接するセルをチェックする
#
# 1 つのセル内の地球以外のジオメトリ レコードをカウントします。
#
# Integer — GetStaticTiles が受信したトリプレット graphic/Z/hue の数。現在のクライアントでは、Static、Multi、および Item
# が考慮されます。同じ高さの複数のレコードは個別にカウントされます。空のマス/別のカードは 0 を与えます。これは、機器層の数、フロア数、一意の高さの数、および Boolean
# ではありません。

SUB Main()
    # 記録がないからといって土地の通行を証明することはできません。録音の存在も、それが壁であることを証明するものではありません。

    # 記録がないからといって土地の通行を証明することはできません。録音の存在も、それが壁であることを証明するものではありません。
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 記録がないからといって土地の通行を証明することはできません。録音の存在も、それが壁であることを証明するものではありません。

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
