# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

graphic、高さ、土地フラグを 1 つのマップ セルで読み取ります。

## 正確な構文

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## パラメーター

- `X` — ガンプ内の位置ではなく、現在のマップ セルのワールド座標 X。
- `Y` — 現在のマップ セルのワールド座標 Y。
- `WorldNum` — カード/ファセット番号; UO.WorldNum()を使用してください。現在ロードされているカードのみが読み取られます。

## 戻り値

3 つの Integer の Array: [0] graphic/type ランド、[1] ワールド Z ベース land、[2] マイナー 32 フラグ ビット tiledata。アクセスできないセルまたは別のカードは空の Array を与えます。これは、serial、Boolean、または Pascal record ではありません。 .Tile/.Z フィールドは使用しないでください。フィールドの数については、GetArrayLength(cell) を呼び出します。

## 動作

- このコマンドはローカル マップを読み取り、移動や target をトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、フラグ、装備レイヤーにより意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。

### 内部関数: 呼び出しから結果まで

これは実際の C# クライアント メソッドのチェーンです。内部メソッドの名前は、追加の UO コマンドではありません。実行するコードとすべてのサポート手順を以下に示します。

#### 1. ExecuteClientApiCompatibility

GetMapCell ブランチは 3 つの引数 X/Y/WorldNum を受け取り、それらを Integer に変換します。

3 つのフィールドすべての順序を維持しながら、int[] を bridge.GetLandscapeTile から Array スクリプト値にコピーします。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

ゲーム ストリームで Invoke 経由で X/Y/カードを受信します。マップが一致しない場合は、空の int[] を返します。それ以外の場合は、セルリストで Land を探します。

[graphic、Z、flags32] または空の配列を返します。 Z は land のベース、flags32 は tiledata ビットの下位 32 です。 GetSurfaceZ は AverageZ を個別に読み取ります。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

マップブロックのX/Yとloadフラグを取得します。線形インデックスを計算する前に両方の軸をチェックします。負で大きすぎる座標は null になります。

ロード/再利用された Chunk または null を返します。 load=true の場合、リソースからブロックを読み取ることができます。コールド リーディングには厳密な時間保証がありません。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

読み取りによってキャラクターが移動したり、サーバーにコマンドが送信されたりすることはありません。ジオメトリはリクエスト間で変化します。結果の配列はこの読み取りの結果であり、変更へのサブスクリプションではありません。


## 使用例

### 文字の下の地面を読む

```vb
# 文字の下の地面を読む
#
# graphic、高さ、土地フラグを 1 つのマップ セルで読み取ります。
#
# 3 つの Integer の Array: [0] graphic/type ランド、[1] ワールド Z ベース land、[2] マイナー 32 フラグ ビット
# tiledata。アクセスできないセルまたは別のカードは空の Array を与えます。これは、serial、Boolean、または Pascal record ではありません。
# .Tile/.Z フィールドは使用しないでください。フィールドの数については、GetArrayLength(cell) を呼び出します。

SUB Main()
    # X/Y は self から取得され、WorldNum が現在のカードです。 cell は 1 回の呼び出しのすべてのフィールドを保存します。
    # インデックスは 0 で始まります。 cell[1] は高さであり、検索が成功したことを示すものではありません。空の配列はインデックス付けの前にチェックされます。

    # X/Y は self から取得され、WorldNum が現在のカードです。 cell は 1 回の呼び出しのすべてのフィールドを保存します。
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- X/Y は self から取得され、WorldNum が現在のカードです。 cell は 1 回の呼び出しのすべてのフィールドを保存します。
- インデックスは 0 で始まります。 cell[1] は高さであり、検索が成功したことを示すものではありません。空の配列はインデックス付けの前にチェックされます。

### 2 つの隣接するセルを比較する

```vb
# 2 つの隣接するセルを比較する
#
# graphic、高さ、土地フラグを 1 つのマップ セルで読み取ります。
#
# 3 つの Integer の Array: [0] graphic/type ランド、[1] ワールド Z ベース land、[2] マイナー 32 フラグ ビット
# tiledata。アクセスできないセルまたは別のカードは空の Array を与えます。これは、serial、Boolean、または Pascal record ではありません。
# .Tile/.Z フィールドは使用しないでください。フィールドの数については、GetArrayLength(cell) を呼び出します。

SUB Main()
    # 2 回目のコールでは、どちらも同じカードを使用して東の広場を読み取ります。
    # 地面の高さの違いは通行可能であることを証明するものではありません。壁、静力学、その他の物体は個別にチェックされます。

    # 2 回目のコールでは、どちらも同じカードを使用して東の広場を読み取ります。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 2 回目のコールでは、どちらも同じカードを使用して東の広場を読み取ります。
- 地面の高さの違いは通行可能であることを証明するものではありません。壁、静力学、その他の物体は個別にチェックされます。

### 地球の底面と平均的な表面を比較する

```vb
# 地球の底面と平均的な表面を比較する
#
# graphic、高さ、土地フラグを 1 つのマップ セルで読み取ります。
#
# 3 つの Integer の Array: [0] graphic/type ランド、[1] ワールド Z ベース land、[2] マイナー 32 フラグ ビット
# tiledata。アクセスできないセルまたは別のカードは空の Array を与えます。これは、serial、Boolean、または Pascal record ではありません。
# .Tile/.Z フィールドは使用しないでください。フィールドの数については、GetArrayLength(cell) を呼び出します。

SUB Main()
    # GetMapCell は Land.Z を読み取ります。 GetSurfaceZ は Land.AverageZ と読み取られます。
    # どちらの値も高さです。傾斜地では異なる場合があります。これは家の床の高さではありません。

    # GetMapCell は Land.Z を読み取ります。 GetSurfaceZ は Land.AverageZ と読み取られます。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetMapCell は Land.Z を読み取ります。 GetSurfaceZ は Land.AverageZ と読み取られます。
- どちらの値も高さです。傾斜地では異なる場合があります。これは家の床の高さではありません。

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
