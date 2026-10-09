# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

セル内の地表の平均高さを読み取ります。

## 正確な構文

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## パラメーター

- `X` — ガンプ内の位置ではなく、現在のマップ セルのワールド座標 X。
- `Y` — 現在のマップ セルのワールド座標 Y。
- `WorldNum` — カード/ファセット番号; UO.WorldNum()を使用してください。現在ロードされているカードのみが読み取られます。

## 戻り値

Integer - Land.AverageZ (負の高さと 0 を含む)。地図/地面または地図の不一致がない場合は、0 が返されるため、この値は欠損データと 0 の実際の高さを区別しません。これは Boolean、最も近い静的なものの床または高さではありません。

## 動作

- このコマンドはローカル マップを読み取り、移動や target をトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、フラグ、装備レイヤーにより意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。

### 内部関数: 呼び出しから結果まで

これは実際の C# クライアント メソッドのチェーンです。内部メソッドの名前は、追加の UO コマンドではありません。実行するコードとすべてのサポート手順を以下に示します。

#### 1. ExecuteClientApiCompatibility

GetSurfaceZ ブランチは、X/Y/WorldNum を受け入れます。

同じ名前の bridge メソッドから Integer を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

読み取り値をゲーム ストリームに転送し、現在のカードを確認して、Land から Map.GetTile を探します。

最初の土地の AverageZ を返します。 0 データが利用できない場合。高さ Item/Multi/Static はここでは選択されていません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

マップブロックのX/Yとloadフラグを取得します。線形インデックスを計算する前に両方の軸をチェックします。負で大きすぎる座標は null になります。

ロード/再利用された Chunk または null を返します。 load=true の場合、リソースからブロックを読み取ることができます。コールド リーディングには厳密な時間保証がありません。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

読み取りによってキャラクターが移動したり、サーバーにコマンドが送信されたりすることはありません。ジオメトリはリクエスト間で変化します。結果の配列はこの読み取りの結果であり、変更へのサブスクリプションではありません。


## 使用例

### キャラクターの下の平均高さ

```vb
# キャラクターの下の平均高さ
#
# セル内の地表の平均高さを読み取ります。
#
# Integer - Land.AverageZ (負の高さと 0 を含む)。地図/地面または地図の不一致がない場合は、0 が返されるため、この値は欠損データと 0
# の実際の高さを区別しません。これは Boolean、最も近い静的なものの床または高さではありません。

SUB Main()
    # 3 つのパラメータはすべて、マップの現在のセルに関連します。 z は数値的な高さであり、動きの結果ではありません。

    # 3 つのパラメータはすべて、マップの現在のセルに関連します。 z は数値的な高さであり、動きの結果ではありません。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**パラメーターと実行の説明:**

- 3 つのパラメータはすべて、マップの現在のセルに関連します。 z は数値的な高さであり、動きの結果ではありません。

### 読む前に土地の空き状況を確認してください

```vb
# 読む前に土地の空き状況を確認してください
#
# セル内の地表の平均高さを読み取ります。
#
# Integer - Land.AverageZ (負の高さと 0 を含む)。地図/地面または地図の不一致がない場合は、0 が返されるため、この値は欠損データと 0
# の実際の高さを区別しません。これは Boolean、最も近い静的なものの床または高さではありません。

SUB Main()
    # GetMapCell は、欠損データを 0 の高さから区別するために必要です。マップは 2 回の呼び出しの間でも変化する可能性があります。

    # GetMapCell は、欠損データを 0 の高さから区別するために必要です。マップは 2 回の呼び出しの間でも変化する可能性があります。
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetMapCell は、欠損データを 0 の高さから区別するために必要です。マップは 2 回の呼び出しの間でも変化する可能性があります。

### 東への平均身長の変化を表示

```vb
# 東への平均身長の変化を表示
#
# セル内の地表の平均高さを読み取ります。
#
# Integer - Land.AverageZ (負の高さと 0 を含む)。地図/地面または地図の不一致がない場合は、0 が返されるため、この値は欠損データと 0
# の実際の高さを区別しません。これは Boolean、最も近い静的なものの床または高さではありません。

SUB Main()
    # その違いは地球の傾きを示しています。この例では何も移動せず、ルートも計算しません。

    # その違いは地球の傾きを示しています。この例では何も移動せず、ルートも計算しません。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- その違いは地球の傾きを示しています。この例では何も移動せず、ルートも計算しません。

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
