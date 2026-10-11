[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

インストールされている Ultima Online グラフィック ファイルから 1 つのグラフィック イメージを取得し、それを BMP 形式でメモリに返します。ゲーム リソース、アイコン サイズの確認、ピクセル カラーの読み取り、アイテムのカラー バージョンの比較に役立ちます。コマンド自体は、ウィンドウを開いたり、ファイルを保存したり、ワールド内のアイテムを検索したりしません。

## 引数

- `ObjType` — 静的アートセクションの必須グラフィック/type: 整数 0..65535、その番号を含む文字列、または保存された名前 AddType。たとえば、0x0EED は金の山のアートです。これはアイテムのserial、マップ/タイル座標、またはボディアニメーション番号ではありません。ロードされたアイテムのアートを取得するには、UO.GetType(item) を渡します。ここで、アイテムはその serial です。数値 type が範囲外の場合、結果は空の配列になります。不明な文字列名は変換エラーを引き起こします。
- `Hue` — 必須の整数カラー値: 0 — アートの元の色。正の値はクライアント ファイルからの hue です。結果 UO.GetColor(item) を含む数値文字列を使用できます。値は 0..65535 の範囲に制限されます。負の場合は 0 になり、大きすぎる場合は 65535 になります。ここで、-1 は色を意味するものではありません。 PartialHueのフラッグアートは部分的にカラーリングを使用しています。他の人にとっては - 完了です。特定の hue の結果は、ロードされたカラー テーブルによって異なります。

## 戻り値

配列は 1 次元配列 int で、各要素 0..255 は、ヘッダーから始まる完全な BMP ファイルの 1 バイトを表します。 0 によるインデックス作成。これは、bool、ID、パス、ビットマップ オブジェクト、およびカラー配列 RGB ではありません。空の配列は、数値 type が無効であるか、アートが欠落しているか、必要なゲーム ファイルがロードされていないことを意味します。タイトルを読む前にArrayLengthをご確認ください。空の配列は数値 0 と等しくありません。

## 動作

- 引数は 2 つだけ必要です。読み取りは、サーバーへのリクエストを行わずに、クライアントのローカル リソースから実行されます。世界にオブジェクトが存在する必要はありません。 mobile の場合、GetType の番号は body を意味します。ここでは、同じ番号が別のリソース セクションを指しており、キャラクター アニメーションのイメージは提供されていません。
- 結果の形式: 非圧縮 24 ビット BMP。バイト [0]=66 および [1]=77 - BM; [2..5] - ファイル全体のサイズ。 [10..13] - ピクセルの始まり、今は54; [14..17] - DIB ヘッダーのサイズ、現在は 40; [18..21] - 幅; [22..25] - 正の高さ。 [26..27] - 1 飛行機; [28..29] - 24 ビット。マルチバイト数値はリトルエンディアンで書き込まれます。
- 各ピクセルは B、G、R の順で 3 バイトを占めます。ラインは下から上に進み、4 の倍数までゼロ バイトが埋め込まれます。文字列の長さ = Int((幅 * 3 + 3) / 4) * 4。左上隅からの X、Y 座標の場合、オフセット = 54 + (高さ - 1 - y) * ストライド + x * 3。アクセスする前に配列の境界とサイズを確認してください。
- 元のアートの透明度は保持されません。ここでは、BMP にはアルファが含まれません。透明な背景が黒くなり、元の黒ピクセルと区別できなくなります。スクリーンショット、ゲーム ウィンドウのスケーリング、ライト、可視範囲、オブジェクトの座標は関係ありません。
- 呼び出しごとに、画像配列が生成されます。アートが何度も必要な場合は、結果を変数に保存し、再度処理します。ループ内のすべてのピクセルに対して読み込み/色付けを呼び出さないでください。同じパラメータと変更されていないファイルでは、同じ結果が得られます。異なる hue は、特に PartialHue の場合、すべてのピクセルを変更する必要はありません。
- 実際の .bmp では、テキスト エンコードを行わずに正確なバイトのバイナリ出力が必要です。通常の File.WriteLine または JsonSave は BMP を作成しません。以下の例はメモリ内の配列を処理し、存在しないファイルの存在を保証するものではありません。WriteBytes。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自分で処理する前にアイコンのサイズを確認する - 直接スクリプト

**引数と実行の流れ：**

- ObjType=0x0EED はリソースを選択し、Hue=0 は元の色を残します。配列は、オフセット 18 および 22 を読み取る前にチェックされます。 64 はコマンドの制限ではなく、サンプル自体の制限です。
- ArtSizeField はユーザー定義関数 C# であり、UO コマンドではありません。重み 1、256、65536、16777216 を含む 4 バイトを追加します。このスクリプトは、セルのサイズを選択するのに役立ちます。ガンプは自動的には作成されません。

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。反転ラインBMPを考慮してピクセルのRGBを計算する - スクリプト関数

**引数と実行の流れ：**

- GetStaticArt は BMP を返します。 ArtPixelRGB は、この形式の別の関数例です。 x=0,y=0 は、世界座標ではなく、画像の左上のピクセルを意味します。線の順序が下から上にあるため、置換高さ-1-yが必要です。
- この関数は RGB int 0..16777215 を返し、 -1 はピクセルが存在しないことを示す指標としてのみ使用されます。黒 0 は有効な色ですが、false ではなく、エラーではありません。したがって、rgb < 0 の場合のテストは、rgb = 0 の場合とは別のものになります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。同じアートのオリジナル バージョンとカラー バージョンを比較する - スクリプト クラス

**引数と実行の流れ：**

- 0x1F03 — グラフィックローブ。 0 と 0x0044 はオリジナルであり、選択された hue です。同じグラフィックは同じ寸法を与えます。結果が空の場合、比較は開始されません。
- 変更された場合は、オブジェクトやピクセル数ではなく、カラー チャネルのさまざまなバイトをカウントします。 1 つのピクセルは最大 3 バイトまで変更できます。 PartialHue、カラーテーブルと元の色は、画像の一部または全体が同じままになる場合があります。これはチームのミスの証拠ではありません。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
