# UO コマンド 15

<a name="entry-api-uo-getstatlockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatlockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatlockstate) · [English](EN-UO-Commands-12#entry-api-uo-getstatlockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatlockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getstatlockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatlockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getstatlockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatlockstate) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatlockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatlockstate)

<a name="entry-api-uo-getstatlockstate-uogetstatlockstate"></a>
## UO.GetStatLockState

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatlockstate-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetStatLockState(object? statNum);
```

ローカル特性変更モードを読み出します。

<a name="entry-api-uo-getstatlockstate-引数"></a>
### 引数

- `statNum` - 必須の特性番号: 0 - ToString、1 - DEX、2 - INT を変換します。これは現在の値ではなく、文字列の名前でもありません。

<a name="entry-api-uo-getstatlockstate-戻り値"></a>
### 戻り値

int: 0 — 増加、1 — 減少、2 — ブロック。これはモード コードであり、true/false ではありません。 0..2 以外の数値の場合、-1 が返されます。文字が欠落している場合は、デフォルトで有効な数値 0 が返されます。これはサーバーの状態を確認するものではありません。

<a name="entry-api-uo-getstatlockstate-動作"></a>
### 動作

- 読み取りは、すでに受信したデータに基づいてゲーム スレッドの Invoke を介して実行されます。ネットワークパケットは送信されません。スキルは使用または訓練されていません。 2 つのリクエスト - 2 つの別々のスナップショット。
- 必須の特性番号: 0 - ToString、1 - DEX、2 - INT。これは現在の値ではなく、文字列の名前でもありません。
- ExecuteClientApiCompatibility はコマンドブランチを選択します。 Text はスキル セレクターを読み取り、Arg は数値とモードを読み取ります。変換できない引数は、変換エラーで呼び出しに失敗する可能性があります。

<a name="entry-api-uo-getstatlockstate-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatlockstate-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetStatLockState(0);
UO.Print("GetStatLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstatlockstate-1読み取りと出力---直接スクリプト"></a>
#### 1。読み取りと出力 - 直接スクリプト

**引数と実行の流れ：**

- この例では、セレクターと、録音時のモードが明示的に指定されています。最初の行では、スキルを名前で選択するか、特性を番号で選択します。 Print は結果のみを印刷します。

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getstatlockstate-2条件または比較で適用---スクリプト関数"></a>
#### 2。条件または比較で適用 - スクリプト関数

**引数と実行の流れ：**

- しきい値 95.1 とモード 0/1/2 は例として示されています。 −1はモードを変更する前にチェックされます。書き込み後は、ローカル コピーのみが読み取られます。サーバーの応答を待っているわけではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatlockstate-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべてのヘルパー コードは Main の下に示されています。セレクターはスキル/特性を選択し、モードは記録モードを設定します。 ReadValue/ReadMode 元の番号を返します。 ApplyMode は引数をチェックし、アクションを実行しますが、値を返しません。読み取り例のUO.Wait(1000) は 2 つの画像を分離します。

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatlockstate-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatlockstate-uogetstatlockstatestatnum--uogetstatlockstateany"></a>
#### `UO.GetStatLockState(statNum)` — `UO.GetStatLockState(Any)`

**引数:** `statNum` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-413947896508f798).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](JA-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstaticart"></a>

[Українська](UO-Commands-16#entry-api-uo-getstaticart) · [Русский](RU-UO-Commands-16#entry-api-uo-getstaticart) · [English](EN-UO-Commands-13#entry-api-uo-getstaticart) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstaticart) · [Français](FR-UO-Commands-14#entry-api-uo-getstaticart) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstaticart) · [Español](ES-UO-Commands-13#entry-api-uo-getstaticart) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstaticart) · [日本語](JA-UO-Commands-15#entry-api-uo-getstaticart) · [한국어](KO-UO-Commands-14#entry-api-uo-getstaticart)

<a name="entry-api-uo-getstaticart-uogetstaticart"></a>
## UO.GetStaticArt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstaticart-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetStaticArt(object? objType, object? hue);
```

インストールされている Ultima Online グラフィック ファイルから 1 つのグラフィック イメージを取得し、それを BMP 形式でメモリに返します。ゲーム リソース、アイコン サイズの確認、ピクセル カラーの読み取り、アイテムのカラー バージョンの比較に役立ちます。コマンド自体は、ウィンドウを開いたり、ファイルを保存したり、ワールド内のアイテムを検索したりしません。

<a name="entry-api-uo-getstaticart-引数"></a>
### 引数

- `objType` — 静的アートセクションの必須グラフィック/type: 整数 0..65535、その番号を含む文字列、または保存された名前 AddType。たとえば、0x0EED は金の山のアートです。これはアイテムのserial、マップ/タイル座標、またはボディアニメーション番号ではありません。ロードされたアイテムのアートを取得するには、UO.GetType(item) を渡します。ここで、アイテムはその serial です。数値 type が範囲外の場合、結果は空の配列になります。不明な文字列名は変換エラーを引き起こします。
- `hue` — 必須の整数カラー値: 0 — アートの元の色。正の値はクライアント ファイルからの hue です。結果 UO.GetColor(item) を含む数値文字列を使用できます。値は 0..65535 の範囲に制限されます。負の場合は 0 になり、大きすぎる場合は 65535 になります。ここで、-1 は色を意味するものではありません。 PartialHueのフラッグアートは部分的にカラーリングを使用しています。他の人にとっては - 完了です。特定の hue の結果は、ロードされたカラー テーブルによって異なります。

<a name="entry-api-uo-getstaticart-戻り値"></a>
### 戻り値

配列は 1 次元配列 int で、各要素 0..255 は、ヘッダーから始まる完全な BMP ファイルの 1 バイトを表します。 0 によるインデックス作成。これは、bool、ID、パス、ビットマップ オブジェクト、およびカラー配列 RGB ではありません。空の配列は、数値 type が無効であるか、アートが欠落しているか、必要なゲーム ファイルがロードされていないことを意味します。タイトルを読む前にArrayLengthをご確認ください。空の配列は数値 0 と等しくありません。

<a name="entry-api-uo-getstaticart-動作"></a>
### 動作

- 引数は 2 つだけ必要です。読み取りは、サーバーへのリクエストを行わずに、クライアントのローカル リソースから実行されます。世界にオブジェクトが存在する必要はありません。 mobile の場合、GetType の番号は body を意味します。ここでは、同じ番号が別のリソース セクションを指しており、キャラクター アニメーションのイメージは提供されていません。
- 結果の形式: 非圧縮 24 ビット BMP。バイト [0]=66 および [1]=77 - BM; [2..5] - ファイル全体のサイズ。 [10..13] - ピクセルの始まり、今は54; [14..17] - DIB ヘッダーのサイズ、現在は 40; [18..21] - 幅; [22..25] - 正の高さ。 [26..27] - 1 飛行機; [28..29] - 24 ビット。マルチバイト数値はリトルエンディアンで書き込まれます。
- 各ピクセルは B、G、R の順で 3 バイトを占めます。ラインは下から上に進み、4 の倍数までゼロ バイトが埋め込まれます。文字列の長さ = Int((幅 * 3 + 3) / 4) * 4。左上隅からの X、Y 座標の場合、オフセット = 54 + (高さ - 1 - y) * ストライド + x * 3。アクセスする前に配列の境界とサイズを確認してください。
- 元のアートの透明度は保持されません。ここでは、BMP にはアルファが含まれません。透明な背景が黒くなり、元の黒ピクセルと区別できなくなります。スクリーンショット、ゲーム ウィンドウのスケーリング、ライト、可視範囲、オブジェクトの座標は関係ありません。
- 呼び出しごとに、画像配列が生成されます。アートが何度も必要な場合は、結果を変数に保存し、再度処理します。ループ内のすべてのピクセルに対して読み込み/色付けを呼び出さないでください。同じパラメータと変更されていないファイルでは、同じ結果が得られます。異なる hue は、特に PartialHue の場合、すべてのピクセルを変更する必要はありません。
- 実際の .bmp では、テキスト エンコードを行わずに正確なバイトのバイナリ出力が必要です。通常の File.WriteLine または JsonSave は BMP を作成しません。以下の例はメモリ内の配列を処理し、存在しないファイルの存在を保証するものではありません。WriteBytes。

<a name="entry-api-uo-getstaticart-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstaticart-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstaticart-1自分で処理する前にアイコンのサイズを確認する---直接スクリプト"></a>
#### 1。自分で処理する前にアイコンのサイズを確認する - 直接スクリプト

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

<a name="entry-api-uo-getstaticart-2反転ラインbmpを考慮してピクセルのrgbを計算する---スクリプト関数"></a>
#### 2。反転ラインBMPを考慮してピクセルのRGBを計算する - スクリプト関数

**引数と実行の流れ：**

- GetStaticArt は BMP を返します。 ArtPixelRGB は、この形式の別の関数例です。 x=0,y=0 は、世界座標ではなく、画像の左上のピクセルを意味します。線の順序が下から上にあるため、置換高さ-1-yが必要です。
- この関数は RGB int 0..16777215 を返し、 -1 はピクセルが存在しないことを示す指標としてのみ使用されます。黒 0 は有効な色ですが、false ではなく、エラーではありません。したがって、rgb < 0 の場合のテストは、rgb = 0 の場合とは別のものになります。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getstaticart-3同じアートのオリジナル-バージョンとカラー-バージョンを比較する---スクリプト-クラス"></a>
#### 3。同じアートのオリジナル バージョンとカラー バージョンを比較する - スクリプト クラス

**引数と実行の流れ：**

- 0x1F03 — グラフィックローブ。 0 と 0x0044 はオリジナルであり、選択された hue です。同じグラフィックは同じ寸法を与えます。結果が空の場合、比較は開始されません。
- 変更された場合は、オブジェクトやピクセル数ではなく、カラー チャネルのさまざまなバイトをカウントします。 1 つのピクセルは最大 3 バイトまで変更できます。 PartialHue、カラーテーブルと元の色は、画像の一部または全体が同じままになる場合があります。これはチームのミスの証拠ではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstaticart-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstaticart-uogetstaticartobjtype-hue--uogetstaticartanyany"></a>
#### `UO.GetStaticArt(objType, hue)` — `UO.GetStaticArt(Any,Any)`

**引数:** `objType` (Any), `hue` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-bcd5ce84ba1f03d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](JA-Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictileat"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictileat) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictileat) · [English](EN-UO-Commands-13#entry-api-uo-getstatictileat) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictileat) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictileat) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictileat) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictileat) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictileat) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictileat) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictileat)

<a name="entry-api-uo-getstatictileat-uogetstatictileat"></a>
## UO.GetStaticTileAt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatictileat-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetStaticTileAt(object? x, object? y, object? index);
dynamic UO.GetStaticTileAt(object? x, object? y, object? map, object? index);
```

選択したセルの地上 1 レコードの拡張レコードを返します。

<a name="entry-api-uo-getstatictileat-引数"></a>
### 引数

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。
- `index` — 結果 GetStaticTiles のレコードのシーケンス番号 (0 で始まる)。これは graphic ではなく、Z ではなく、また機器の層でもありません。 3 引数の形式では、インデックスが 3 番目になります。 4 の形式で、引数は 3 番目にマップされ、4 番目にインデックスが付けられます。

<a name="entry-api-uo-getstatictileat-戻り値"></a>
### 戻り値

1 つのレコードの 11 フィールドの配列。インデックスは 0 で始まります:

- `[0] kind` — string: 「ランド」、「静的」、または「object」。
- `[1] serial` - int: serial 動的アイテム。陸上/静的の場合は 0 です。
- `[2] graphic` - int: type グラフィックス。
- `[3] x`、`[4] y` - int: セルの世界座標。
- `[5] z` - int: ワールドのベースの高さ。
- `[6] hue` - int: 地面 0 に近い色。
- `[7] flags` - int: タイルデータ フラグの下位 32 ビット。
- `[8] name` - string: タイルデータからの名前。
- `[9] layer` - int: タイルデータからの機器のレイヤー、地面 0 の近く。静的インデックスではありません。
- `[10] height` - int: タイルデータからの高さ graphic、地面 0 付近。座標Zではありません。

空の配列 `[]` は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負のインデックスまたは大きすぎるインデックスは `[]` も生成します。インデックス オーバーフローでは、他の人のエントリは選択されません。

<a name="entry-api-uo-getstatictileat-動作"></a>
### 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。

<a name="entry-api-uo-getstatictileat-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatictileat-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictileat-1-typez-とレイヤーを個別に読み取る---直接スクリプト"></a>
#### 1。 type、Z とレイヤーを個別に読み取る - 直接スクリプト

**引数と実行の流れ：**

- x/y — 文字の位置。カードが下げられ、自動的に選択されます。 GetStaticTileAtの場合、index=0は最初のエントリを意味します。
- フィールド [2]、[5]、[9] は異なる意味を持っています。 11 の長さを確認した後、すべて読み取り専用になります。

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-2名前と身長を取得-graphic---スクリプト関数"></a>
#### 2。名前と身長を取得 graphic - スクリプト関数

**引数と実行の流れ：**

- 同じ座標が使用されます。 GetStaticTileAt はインデックス=0 を読み取ります。
- tile[8] は名前文字列、tile[10] は Z ベースではなく、タイルデータからの高さの寸法です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-3-typeと座標によるターゲットの準備---シナリオクラス"></a>
#### 3。 typeと座標によるターゲットの準備 - シナリオクラス

**引数と実行の流れ：**

- WaitTargetTile は、2…5 フィールドから graphic、x、y、z を受け取ります。
- これは次のターゲットへの準備にすぎません。この例では、ツールや呪文はトリガーされません。静的な値の serial=0 をアイテムの ID として渡すことはできません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictileat-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-index--uogetstatictileatanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, index)` — `UO.GetStaticTileAt(Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `index` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](JA-Runtime-Helpers-1#helper-152c28cc9470f65f).
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](JA-Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-map-index--uogetstatictileatanyanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, map, index)` — `UO.GetStaticTileAt(Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `map` (Any), `index` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](JA-Runtime-Helpers-4#helper-46d993294172dfa2).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](JA-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](JA-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiledata"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiledata) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiledata) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiledata) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictiledata) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiledata) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiledata) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiledata) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiledata) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiledata)

<a name="entry-api-uo-getstatictiledata-uogetstatictiledata"></a>
## UO.GetStaticTileData

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatictiledata-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetStaticTileData(object? tile);
```

タイルデータから静的拡張参照エントリ graphic を読み取ります。

<a name="entry-api-uo-getstatictiledata-引数"></a>
### 引数

- `tile` はグラフィック/type エントリであり、serial ではなく、セル内のインデックスでもありません。静的テーブルはコマンド名自体によって選択されます。

<a name="entry-api-uo-getstatictiledata-戻り値"></a>
### 戻り値

有効な graphic の 17 フィールドの配列。名前 (string) を除くすべてのフィールド int:

- `[0] graphic` — graphic/type レコード。
- `[1] flags` — 下位の32 フラグビット。
- `[2] name` - タイルデータからの名前 (string)。
- `[3] weight` — タイルデータからの重み。
- `[4] layer` — 機器レイヤー番号。
- `[5] count` は、タイルデータの Count フィールドであり、ワールド内のアイテムの数ではありません。
- `[6] animId` - ID アニメーション。
- `[7] hue` — タイルデータからの hue。
- `[8] lightIndex` — 光源のインデックス。
- `[9] height` — 高さ graphic、ワールド高さ Z ではありません。
- `[10] wet` — ウェットが取り付けられている場合は 1、それ以外の場合は 0。
- `[11] impassable` — 通行できない場合は 1、通行できない場合は 0。
- `[12] surface` — 表面の場合は 1、そうでない場合は 0。
- `[13] foliage` — 葉の場合は 1、そうでない場合は 0。
- `[14] door` — ドアの場合は 1、それ以外の場合は 0。
- `[15] wall` — 壁の場合は 1、そうでない場合は 0。
- `[16] container` — コンテナの場合は 1、そうでない場合は 0。

無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]` が返されます。プロパティを読む前に全長を確認してください。これは Pascal レコードやオブジェクトのリストではありません。

<a name="entry-api-uo-getstatictiledata-動作"></a>
### 動作

- このコマンドはタイルデータを読み取り、ワールド内にその graphic を持つアイテムを必要としません。フラグはリソースを説明します。この結果は、完全なルート チェックに代わるものではありません。

<a name="entry-api-uo-getstatictiledata-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatictiledata-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiledata-1エントリ名の読み取り---直接スクリプト"></a>
#### 1。エントリ名の読み取り - 直接スクリプト

**引数と実行の流れ：**

- タイルは、選択したテーブルの数値 graphic です。
- data[2]には名前が含まれます。長さチェックにより、完全なエントリと無効な graphic の短いエントリが分離されます。

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-2個々のブールフラグのチェック---スクリプト関数"></a>
#### 2。個々のブールフラグのチェック - スクリプト関数

**引数と実行の流れ：**

- data[11] は別の通過不可能なフィールドです: 1 (条件が満たされた)、0 (条件が満たされていない)。
- このチェックでは、セル内の他のオブジェクトやキャラクターの能力は考慮されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-3-graphic-と一般フラグマスクを出力します---スクリプトクラス"></a>
#### 3。 graphic と一般フラグマスクを出力します - スクリプトクラス

**引数と実行の流れ：**

- data[0]は送信されたgraphicを繰り返し、data[1]は一般的なフラグマスクです。
- マスクには同時に複数のビットを含めることができます。その数値はserialではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiledata-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatictiledata-uogetstatictiledatatile--uogetstatictiledataany"></a>
#### `UO.GetStaticTileData(tile)` — `UO.GetStaticTileData(Any)`

**引数:** `tile` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-ab74fdfd527bab1a).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](JA-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiles"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiles) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiles) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiles) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictiles) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiles) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiles) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiles) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiles) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiles)

<a name="entry-api-uo-getstatictiles-uogetstatictiles"></a>
## UO.GetStaticTiles

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatictiles-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

現在のマップの 1 つのセルの地上のエントリを読み取ります。

<a name="entry-api-uo-getstatictiles-引数"></a>
### 引数

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

<a name="entry-api-uo-getstatictiles-戻り値"></a>
### 戻り値

配列は、int-トリプル `[graphic0, z0, hue0, graphic1, z1, hue1, …]` のフラットなシーケンスです。エントリの数は配列の長さ / 3 と同じです。 i 表記の場合、graphic は `[i*3]` に、Z は `[i*3+1]` に、hue は `[i*3+2]` にあります。空の配列は、エントリがない、またはアクセスできないカード/セルを意味します。ここではシリアル番号とレイヤー番号は返されません。

<a name="entry-api-uo-getstatictiles-動作"></a>
### 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。
- 現在のブリッジには、セル チェーン内の静的アイテム、マルチ アイテム、およびワールド アイテムがリストされます。コマンドの名前によって、結果が statics.mul エントリのみに限定されるわけではありません。チェーンの順序は Z ソートを保証しません。

<a name="entry-api-uo-getstatictiles-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatictiles-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiles-1セルレコードのカウント---直接スクリプト"></a>
#### 1。セルレコードのカウント - 直接スクリプト

**引数と実行の流れ：**

- x/y/map は現在のセルを選択します。
- 配列の長さはフィールドの数です。 3 で割ると、エントリの数が得られます。

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictiles-2-graphic-とすべてのエントリの高さをループする---スクリプト関数"></a>
#### 2。 graphic とすべてのエントリの高さをループする - スクリプト関数

**引数と実行の流れ：**

- offset は、次のトリプルの最初のフィールドのインデックスで、3 だけ増加します。
- offset+2 チェックは、レコード全体が読み取られるのを防ぎます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiles-3最初のエントリの-hue-を読み取ります---スクリプト-クラス"></a>
#### 3。最初のエントリの hue を読み取ります - スクリプト クラス

**引数と実行の流れ：**

- x+1 は隣接するセルを選択します。
- タイル[2] — 最初のエントリの色。これは 3 番目のタイルではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiles-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `map` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](JA-Runtime-Helpers-0#helper-0c0c22656f1f763f).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](JA-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](JA-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatictilesarray-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。

<a name="entry-api-uo-getstatictilesarray-引数"></a>
### 引数

- `xmin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `ymin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `xmax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `ymax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `worldNum` — マップ/ファセット 0..255; UO.WorldNum() を使用してください。別のマップでは空の配列が得られます。マップがチャンク間で変更される場合、部分的な結果は破棄されます。
- `tileType` - 1 つの graphic/type タイル、通常は 0..65535;これはserialではありません。 0 は正確な graphic 0 であり、-1 は type を意味しません。 type が一致しない場合、結果は空白になります。

<a name="entry-api-uo-getstatictilesarray-戻り値"></a>
### 戻り値

配列エントリ [graphic, X, Y, Z, hue];すべてのフィールド int。 graphic - type、Z - ベース、hue - カラー。複数のセルエントリは分離されたままになります。一致するものはありません: 空の配列。数量は ArrayLength(結果) であり、結果そのものではありません。下付き文字は 0 で始まります。これは、bool、serial、または Pascal レコードではありません。 7 番目の出力パラメータはありません。

<a name="entry-api-uo-getstatictilesarray-動作"></a>
### 動作

- ローカルデータが読み取られます。検索では FindItem/FindCount は変更されず、移動、ターゲット、またはネットワーク コマンドは実行されません。
- 順序: X の昇順、X - Y 以内の昇順。 1 つのセルの記録にはブリッジの順序が保存されます。距離や高さによって並べ替えられることはありません。
- 検索は、約 1 ミリ秒のソフト バジェットで、最大 32 セルのチャンクで処理されます。キャンセルはサービングの間にチェックされます。複雑なセルまたはコールドリードは予算を超える可能性があります。広い領域を分割することをお勧めします。読んでいる間に世界が変わるかもしれません。
- 現在のクライアントの静的ブランチには、セルからの静的、マルチ、アイテムが含まれており、地上にロードされたアイテムも含まれます。土地と移動体は含まれません。これは、静的ファイルのみを選択する従来の方法よりも幅広いです。

<a name="entry-api-uo-getstatictilesarray-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatictilesarray-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1文字の近くを検索---直接スクリプト"></a>
#### 1。文字の近くを検索 - 直接スクリプト

**引数と実行の流れ：**

- x/y — 位置 self、地図 — 現在の地図。領域3×3には境界が含まれます。 Ex では 2 つの type が送信され、通常の形式では 1 つになります。リソースに合わせてサンプルを変更します。これは ID オブジェクトではなく、graphic です。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2再配置された角度とすべてのフィールドの出力---スクリプト関数"></a>
#### 2。再配置された角度とすべてのフィールドの出力 - スクリプト関数

**引数と実行の流れ：**

- 領域2×2は、大きい角度から小さい角度に移動されます。アルゴリズム自体が境界を正規化します。行 - 1 つのレコード。 PrintTile は全体が宣言されており、数値のみをフォーマットし、何も移動しません。 graphic - type、x/y - 座標、z - 高さ、hue - 色。土地の場合、条件付き hue=0 が渡されます。土地レコードにはカラー フィールドがありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3再試行制限付きの再ポーリング---スクリプト-クラス"></a>
#### 3。再試行制限付きの再ポーリング - スクリプト クラス

**引数と実行の流れ：**

- 1 つのセルに対する検索は 3 回までです。試行間 WaitAsync(250)。呼び出しごとに新しい結果が作成されます。長さがゼロであることは、オブジェクトがサーバーから永久に欠落しているのではなく、一致するものが存在しないことを意味します。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**引数:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](JA-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatictilesarrayex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。

<a name="entry-api-uo-getstatictilesarrayex-引数"></a>
### 引数

- `xmin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `ymin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `xmax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `ymax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `worldNum` — マップ/ファセット 0..255; UO.WorldNum() を使用してください。別のマップでは空の配列が得られます。マップがチャンク間で変更される場合、部分的な結果は破棄されます。
- `tileTypes` — 数値 graphic/type の配列;一致するそれぞれの type がオンになります。 type を繰り返してもエントリは重複しません。スカラーも 1 つの type として扱われます。空の配列はすべてを意味します type; 1 つの 0 の配列は 0 のみを検索します。

<a name="entry-api-uo-getstatictilesarrayex-戻り値"></a>
### 戻り値

配列エントリ [graphic, X, Y, Z, hue];すべてのフィールド int。 graphic - type、Z - ベース、hue - カラー。複数のセルエントリは分離されたままになります。一致するものはありません: 空の配列。数量は ArrayLength(結果) であり、結果そのものではありません。下付き文字は 0 で始まります。これは、bool、serial、または Pascal レコードではありません。 7 番目の出力パラメータはありません。

<a name="entry-api-uo-getstatictilesarrayex-動作"></a>
### 動作

- ローカルデータが読み取られます。検索では FindItem/FindCount は変更されず、移動、ターゲット、またはネットワーク コマンドは実行されません。
- 順序: X の昇順、X - Y 以内の昇順。 1 つのセルの記録にはブリッジの順序が保存されます。距離や高さによって並べ替えられることはありません。
- 検索は、約 1 ミリ秒のソフト バジェットで、最大 32 セルのチャンクで処理されます。キャンセルはサービングの間にチェックされます。複雑なセルまたはコールドリードは予算を超える可能性があります。広い領域を分割することをお勧めします。読んでいる間に世界が変わるかもしれません。
- 現在のクライアントの静的ブランチには、セルからの静的、マルチ、アイテムが含まれており、地上にロードされたアイテムも含まれます。土地と移動体は含まれません。これは、静的ファイルのみを選択する従来の方法よりも幅広いです。

<a name="entry-api-uo-getstatictilesarrayex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatictilesarrayex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1文字の近くを検索---直接スクリプト"></a>
#### 1。文字の近くを検索 - 直接スクリプト

**引数と実行の流れ：**

- x/y — 位置 self、地図 — 現在の地図。領域3×3には境界が含まれます。 Ex では 2 つの type が送信され、通常の形式では 1 つになります。リソースに合わせてサンプルを変更します。これは ID オブジェクトではなく、graphic です。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2再配置された角度とすべてのフィールドの出力---スクリプト関数"></a>
#### 2。再配置された角度とすべてのフィールドの出力 - スクリプト関数

**引数と実行の流れ：**

- 領域2×2は、大きい角度から小さい角度に移動されます。アルゴリズム自体が境界を正規化します。行 - 1 つのレコード。 PrintTile は全体が宣言されており、数値のみをフォーマットし、何も移動しません。 graphic - type、x/y - 座標、z - 高さ、hue - 色。土地の場合、条件付き hue=0 が渡されます。土地レコードにはカラー フィールドがありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3再試行制限付きの再ポーリング---スクリプト-クラス"></a>
#### 3。再試行制限付きの再ポーリング - スクリプト クラス

**引数と実行の流れ：**

- 1 つのセルに対する検索は 3 回までです。試行間 WaitAsync(250)。呼び出しごとに新しい結果が作成されます。長さがゼロであることは、オブジェクトがサーバーから永久に欠落しているのではなく、一致するものが存在しないことを意味します。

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**引数:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](JA-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](JA-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstatus-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GetStatus(object? id);
```

指定されたmobileのステータスに関するサーバーリクエストを送信します。

<a name="entry-api-uo-getstatus-引数"></a>
### 引数

- `id` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="entry-api-uo-getstatus-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-getstatus-動作"></a>
### 動作

- string-フォームは、GetObject を介して名前を解決します。 int 形式は serial を直接レンダリングします。ブリッジは GameActions.RequestMobileStatus(world,serial,true) を呼び出します。このコマンドはデータを返さず、応答を待ちません。ワールド更新後、GetHP/GetMaxHP とその他のゲッターを個別に読み取ります。

<a name="entry-api-uo-getstatus-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstatus-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1自己ステータスの要求---直接スクリプト"></a>
#### 1。自己ステータスの要求 - 直接スクリプト

**引数と実行の流れ：**

- ステータス要求は、応答を待たずに送信されます。

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-serialによるクエリ---スクリプト関数"></a>
#### 2。 serialによるクエリ - スクリプト関数

**引数と実行の流れ：**

- int-フォームは同じリクエストを送信します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3一時停止後の読書---スクリプトクラス"></a>
#### 3。一時停止後の読書 - スクリプトクラス

**引数と実行の流れ：**

- 一時停止しても、新しい答えが得られるとは限りません。ゲッターは現在のローカル モデルを返します。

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**引数:** `id` (Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](JA-Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](JA-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**引数:** `id` (Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](JA-Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](JA-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstr"></a>

[Українська](UO-Commands-16#entry-api-uo-getstr) · [Русский](RU-UO-Commands-17#entry-api-uo-getstr) · [English](EN-UO-Commands-13#entry-api-uo-getstr) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstr) · [Français](FR-UO-Commands-14#entry-api-uo-getstr) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstr) · [Español](ES-UO-Commands-14#entry-api-uo-getstr) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstr) · [日本語](JA-UO-Commands-15#entry-api-uo-getstr) · [한국어](KO-UO-Commands-14#entry-api-uo-getstr)

<a name="entry-api-uo-getstr-uogetstr"></a>
## UO.GetStr

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstr-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetStr();
int UO.GetStr(object? objID);
```

キャラクターの現在のパワー（Strength、Str）を読み取ります。

<a name="entry-api-uo-getstr-引数"></a>
### 引数

- `objID` — 引数が 1 つ指定された、示されている形式のみの ObjID: serial 文字番号、10 進数/0x 16 進数文字列、「self」、「lasttarget」、または名前 AddObject。 graphic/type 以外のオブジェクトを選択します。引数を指定しないと、現在の文字が読み取られます。

<a name="entry-api-uo-getstr-戻り値"></a>
### 戻り値

int — 現在のステータス ポイント、クライアント モデルの 0..65535。パーセンテージ、ID、スキル、ロックモード、bool ではありません。 0 は、欠落/削除された文字、またはアクセスできないオブジェクトも意味します。 == true ではなく、数値要件と比較してください。これはステータスの上限や修飾子のない保証された基本値ではありません。

<a name="entry-api-uo-getstr-動作"></a>
### 動作

- サポートされているのは、self の () と明示的なオブジェクトの (ObjID) です。その他のオプションの引数はありません。
- Player が存在し、破壊されていない場合は Player.Strength を読み取ります。それ以外の場合は、0。死んだキャラクターが存在しても、削除されたオブジェクトではありません。ステータスはHP、マナ、スタミナから計算されません。
- GetStr/GetInt/GetDex は ObjID を受け入れます。 PlayerMobile データは self でのみ利用可能です。別の serial - 0、ロードされた mobile であっても。他人の特性を置き換えたり推測したりすることはありません。
- スクリプトによって待機をキャンセルする機能を備えたゲーム ストリームの読み取りを呼び出します。ステータスを問い合わせたり、ターゲットをオープンしたり、パケットを送信したり、特性を変更したり、遅延を追加したりしません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。 `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.
- ExecuteClientApiCompatibility.Arg は、まずオブジェクト名を解決し、次に数値を変換します。不明な非数値文字列は、ターゲットではなく変換エラーを引き起こします。 double は int に削減され、Array/void は 0 に削減されます。文字を選択するには、そのような変換ではなく、正しい serial を使用してください。

<a name="entry-api-uo-getstr-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstr-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetStr();
UO.Print("GetStr: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstr-1ポイントの読み取りと表示---直接スクリプト"></a>
#### 1。ポイントの読み取りと表示 - 直接スクリプト

**引数と実行の流れ：**

- value には数値結果が格納されます。 Convert.ToStringは雑誌用にフォーマットするだけです。引数やキャラクターのアクションはありません。

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstr-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後に別々の 1000 ミリ秒。 UO.Wait を例に追加しました。 change=after-before には、正、ゼロ、または負の値を指定できます。それ自体では、すべての中間更新とワールドからの終了を区別しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstr-3完全な要件検証機能---スクリプト-クラス"></a>
#### 3。完全な要件検証機能 - スクリプト クラス

**引数と実行の流れ：**

- minimum=80 は要件の一例であり、クライアントの制限ではありません。 AttributeAtLeast(最小) は欠落文字を拒否し、特性を 1 回読み取って bool: true または false (>= 最小の場合) を返します。論理的な意味は、特性自体ではなく、比較によって与えられます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getstr-4-serial-とオブジェクト名で文字を選択---直接スクリプト"></a>
#### 4。 serial とオブジェクト名で文字を選択 - 直接スクリプト

**引数と実行の流れ：**

- id は UO.Self() の結果であり、type ではありません。 AddObjectは、第2引数が指定されているため、IDをスコープなしでstatSubjectとして格納します。どちらの呼び出しも同じ文字を選択しますが、読み取りはアトミックではありません。

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstr-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstr-uogetstr--uogetstr"></a>
#### `UO.GetStr()` — `UO.GetStr()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`](JA-Runtime-Helpers-7#helper-7d51d3220950c429).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](JA-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstr-uogetstrobjid--uogetstrany"></a>
#### `UO.GetStr(objID)` — `UO.GetStr(Any)`

**引数:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-033adff8e390a04d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](JA-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](JA-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstrength"></a>

[Українська](UO-Commands-16#entry-api-uo-getstrength) · [Русский](RU-UO-Commands-17#entry-api-uo-getstrength) · [English](EN-UO-Commands-13#entry-api-uo-getstrength) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstrength) · [Français](FR-UO-Commands-14#entry-api-uo-getstrength) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstrength) · [Español](ES-UO-Commands-14#entry-api-uo-getstrength) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) · [日本語](JA-UO-Commands-15#entry-api-uo-getstrength) · [한국어](KO-UO-Commands-14#entry-api-uo-getstrength)

<a name="entry-api-uo-getstrength-uogetstrength"></a>
## UO.GetStrength

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getstrength-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetStrength();
```

キャラクターの現在のパワー（Strength、Str）を読み取ります。

<a name="entry-api-uo-getstrength-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getstrength-戻り値"></a>
### 戻り値

int — 現在のステータス ポイント、クライアント モデルの 0..65535。パーセンテージ、ID、スキル、ロックモード、bool ではありません。 0 は、欠落/削除された文字、またはアクセスできないオブジェクトも意味します。 == true ではなく、数値要件と比較してください。これはステータスの上限や修飾子のない保証された基本値ではありません。

<a name="entry-api-uo-getstrength-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- Player が存在し、破壊されていない場合は Player.Strength を読み取ります。それ以外の場合は、0。死んだキャラクターが存在しても、削除されたオブジェクトではありません。ステータスはHP、マナ、スタミナから計算されません。
- GetStr/GetInt/GetDex は ObjID を受け入れます。 PlayerMobile データは self でのみ利用可能です。別の serial - 0、ロードされた mobile であっても。他人の特性を置き換えたり推測したりすることはありません。
- スクリプトによって待機をキャンセルする機能を備えたゲーム ストリームの読み取りを呼び出します。ステータスを問い合わせたり、ターゲットをオープンしたり、パケットを送信したり、特性を変更したり、遅延を追加したりしません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。 `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-getstrength-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getstrength-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetStrength();
UO.Print("GetStrength: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstrength-1ポイントの読み取りと表示---直接スクリプト"></a>
#### 1。ポイントの読み取りと表示 - 直接スクリプト

**引数と実行の流れ：**

- value には数値結果が格納されます。 Convert.ToStringは雑誌用にフォーマットするだけです。引数やキャラクターのアクションはありません。

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstrength-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後に別々の 1000 ミリ秒。 UO.Wait を例に追加しました。 change=after-before には、正、ゼロ、または負の値を指定できます。それ自体では、すべての中間更新とワールドからの終了を区別しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstrength-3完全な要件検証機能---スクリプト-クラス"></a>
#### 3。完全な要件検証機能 - スクリプト クラス

**引数と実行の流れ：**

- minimum=80 は要件の一例であり、クライアントの制限ではありません。 AttributeAtLeast(最小) は欠落文字を拒否し、特性を 1 回読み取って bool: true または false (>= 最小の場合) を返します。論理的な意味は、特性自体ではなく、比較によって与えられます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstrength-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getstrength-uogetstrength--uogetstrength"></a>
#### `UO.GetStrength()` — `UO.GetStrength()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`](JA-Runtime-Helpers-0#helper-0410b28080c2b41c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](JA-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsurfacez"></a>

[Українська](UO-Commands-17#entry-api-uo-getsurfacez) · [Русский](RU-UO-Commands-17#entry-api-uo-getsurfacez) · [English](EN-UO-Commands-13#entry-api-uo-getsurfacez) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getsurfacez) · [Français](FR-UO-Commands-14#entry-api-uo-getsurfacez) · [Italiano](IT-UO-Commands-14#entry-api-uo-getsurfacez) · [Español](ES-UO-Commands-14#entry-api-uo-getsurfacez) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsurfacez) · [日本語](JA-UO-Commands-15#entry-api-uo-getsurfacez) · [한국어](KO-UO-Commands-14#entry-api-uo-getsurfacez)

<a name="entry-api-uo-getsurfacez-uogetsurfacez"></a>
## UO.GetSurfaceZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getsurfacez-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetSurfaceZ(object? x, object? y, object? worldNum);
```

セル内の地表の平均高さを読み取ります。

<a name="entry-api-uo-getsurfacez-引数"></a>
### 引数

- `x` — ガンプ内の位置ではなく、現在のマップのセルの世界座標 X。
- `y` — 現在のマップ セルのワールド Y 座標。
- `worldNum` — カード/ファセット番号。 UO.WorldNum() を使用してください。現在ロードされているカードのみが読み取られます。

<a name="entry-api-uo-getsurfacez-戻り値"></a>
### 戻り値

int - Land.AverageZ、負の高さと 0 を含みます。地図/地面がない場合、または地図の不一致がある場合は、0 が返されるため、この値は欠落データと真の高さ 0 を区別しません。それは、bool、床、または最も近い静的なものの高さではありません。

<a name="entry-api-uo-getsurfacez-動作"></a>
### 動作

- このコマンドはローカル マップを読み取りますが、移動やターゲットをトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、旗、装備レイヤーはそれぞれ意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。

<a name="entry-api-uo-getsurfacez-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getsurfacez-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getsurfacez-1キャラクターの下の平均高さ---直接スクリプト"></a>
#### 1。キャラクターの下の平均高さ - 直接スクリプト

**引数と実行の流れ：**

- 3 つのパラメータはすべて、マップの現在のセルに関連します。 z は数値的な高さであり、動きの結果ではありません。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="entry-api-uo-getsurfacez-2読む前に地面の空き状況を確認---スクリプト機能"></a>
#### 2。読む前に地面の空き状況を確認 - スクリプト機能

**引数と実行の流れ：**

- GetMapCell は、欠損データと高さ 0 を区別するために必要です。マップは 2 回の呼び出しの間でも変化する可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsurfacez-3東への平均高さの変化を表示---シナリオ-クラス"></a>
#### 3。東への平均高さの変化を表示 - シナリオ クラス

**引数と実行の流れ：**

- その違いは地球の傾きを示しています。この例では何も移動せず、ルートも計算しません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsurfacez-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getsurfacez-uogetsurfacezx-y-worldnum--uogetsurfacezanyanyany"></a>
#### `UO.GetSurfaceZ(x, y, worldNum)` — `UO.GetSurfaceZ(Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `worldNum` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-dd8d0b18b0a64089).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](JA-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileflags"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileflags) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileflags) · [English](EN-UO-Commands-13#entry-api-uo-gettileflags) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileflags) · [Français](FR-UO-Commands-14#entry-api-uo-gettileflags) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileflags) · [Español](ES-UO-Commands-14#entry-api-uo-gettileflags) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileflags) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileflags) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileflags)

<a name="entry-api-uo-gettileflags-uogettileflags"></a>
## UO.GetTileFlags

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettileflags-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTileFlags(object? group, object? tileId);
```

プロパティ ビットマスク graphic をタイルデータ エントリから読み取ります。

<a name="entry-api-uo-gettileflags-引数"></a>
### 引数

- `group` - 0 - 土地テーブル。 1 — 静的graphic のテーブル。実装では、null 以外のグループはすべて 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — タイルデータ内のグラフィック/type エントリ。通常は整数 0…65535。これはオブジェクトの serial やセル内の静的なインデックスではありません。

<a name="entry-api-uo-gettileflags-戻り値"></a>
### 戻り値

int — タイルデータ フラグの下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグが存在しない、または無効な tileId を意味します。これは、bool ではなく、エラーの独立した兆候ではありません。複数のプロパティを同時に設定できます。

<a name="entry-api-uo-gettileflags-動作"></a>
### 動作

- このコマンドは、参照エントリ graphic を読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

<a name="entry-api-uo-gettileflags-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettileflags-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettileflags-1既知の静的-graphic-のプロパティの読み取り---直接スクリプト"></a>
#### 1。既知の静的 graphic のプロパティの読み取り - 直接スクリプト

**引数と実行の流れ：**

- group=1 は静的タイルデータを選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味はserialとは一致しません。

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-2見つかったアイテムのプロパティgraphicを読み取る---スクリプト関数"></a>
#### 2。見つかったアイテムのプロパティgraphicを読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は serial を返します。 GetType はそれを数値の graphic に変換します。
- group=1 は項目に使用されます。 tileId graphic ではアイテムではなく送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-3キャラクターの下の地面のプロパティを読み取る---シナリオクラス"></a>
#### 3。キャラクターの下の地面のプロパティを読み取る - シナリオクラス

**引数と実行の流れ：**

- 最初の 2 つの引数 GetLandscapeTile は現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic ランドが含まれています。 group=0 は土地タイルデータを選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 を与えます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileflags-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettileflags-uogettileflagsgroup-tileid--uogettileflagsanyany"></a>
#### `UO.GetTileFlags(group, tileId)` — `UO.GetTileFlags(Any,Any)`

**引数:** `group` (Any), `tileId` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileFlags`](JA-Runtime-Helpers-5#helper-5d7a996621ce497d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](JA-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileheight"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileheight) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileheight) · [English](EN-UO-Commands-13#entry-api-uo-gettileheight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileheight) · [Français](FR-UO-Commands-14#entry-api-uo-gettileheight) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileheight) · [Español](ES-UO-Commands-14#entry-api-uo-gettileheight) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileheight) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileheight) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileheight)

<a name="entry-api-uo-gettileheight-uogettileheight"></a>
## UO.GetTileHeight

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettileheight-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetTileHeight(object? group, object? tileId);
```

tiledata エントリから高さ graphic を読み取ります。

<a name="entry-api-uo-gettileheight-引数"></a>
### 引数

- `group` - 0 - 土地テーブル。 1 — 静的graphic のテーブル。実装では、null 以外のグループはすべて 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — タイルデータ内のグラフィック/type エントリ。通常は整数 0…65535。これはオブジェクトの serial やセル内の静的なインデックスではありません。

<a name="entry-api-uo-gettileheight-戻り値"></a>
### 戻り値

int は、tiledata からの Z 単位でのグラフィックの高さです。これはグラフィックの高さのサイズであり、ベース Z のワールド座標ではありません。地面、エントリの欠落、または高さがゼロの場合、0 が返されます。身長そのものがクロスカントリー能力を証明するものではありません。

<a name="entry-api-uo-gettileheight-動作"></a>
### 動作

- このコマンドは、参照エントリ graphic を読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

<a name="entry-api-uo-gettileheight-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettileheight-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettileheight-1既知の静的-graphic-のプロパティの読み取り---直接スクリプト"></a>
#### 1。既知の静的 graphic のプロパティの読み取り - 直接スクリプト

**引数と実行の流れ：**

- group=1 は静的タイルデータを選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味はserialとは一致しません。

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="entry-api-uo-gettileheight-2見つかったアイテムのプロパティgraphicを読み取る---スクリプト関数"></a>
#### 2。見つかったアイテムのプロパティgraphicを読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は serial を返します。 GetType はそれを数値の graphic に変換します。
- group=1 は項目に使用されます。 tileId graphic ではアイテムではなく送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileheight-3キャラクターの下の地面のプロパティを読み取る---シナリオクラス"></a>
#### 3。キャラクターの下の地面のプロパティを読み取る - シナリオクラス

**引数と実行の流れ：**

- 最初の 2 つの引数 GetLandscapeTile は現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic ランドが含まれています。 group=0 は土地タイルデータを選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 を与えます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileheight-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettileheight-uogettileheightgroup-tileid--uogettileheightanyany"></a>
#### `UO.GetTileHeight(group, tileId)` — `UO.GetTileHeight(Any,Any)`

**引数:** `group` (Any), `tileId` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileHeight`](JA-Runtime-Helpers-9#helper-9984bfa7393e8b91).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](JA-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetTileHeight(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilelayer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilelayer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilelayer) · [English](EN-UO-Commands-13#entry-api-uo-gettilelayer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilelayer) · [Français](FR-UO-Commands-14#entry-api-uo-gettilelayer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilelayer) · [Español](ES-UO-Commands-14#entry-api-uo-gettilelayer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilelayer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilelayer) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilelayer)

<a name="entry-api-uo-gettilelayer-uogettilelayer"></a>
## UO.GetTileLayer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettilelayer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetTileLayer(object? group, object? tileId);
```

タイルデータエントリから機器レイヤー番号を読み取ります。

<a name="entry-api-uo-gettilelayer-引数"></a>
### 引数

- `group` - 0 - 土地テーブル。 1 — 静的graphic のテーブル。実装では、null 以外のグループはすべて 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — タイルデータ内のグラフィック/type エントリ。通常は整数 0…65535。これはオブジェクトの serial やセル内の静的なインデックスではありません。

<a name="entry-api-uo-gettilelayer-戻り値"></a>
### 戻り値

int — 機器層 graphic の番号: 例: 1=Rhand、2=Lhand、21=Backpack。グラウンド層、エントリの欠落、またはヌル層の場合は、0 が返されます。これは、セル内の静電気の順序ではなく、フロアでも、Z でもありません。

<a name="entry-api-uo-gettilelayer-動作"></a>
### 動作

- このコマンドは、参照エントリ graphic を読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

<a name="entry-api-uo-gettilelayer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettilelayer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilelayer-1既知の静的-graphic-のプロパティの読み取り---直接スクリプト"></a>
#### 1。既知の静的 graphic のプロパティの読み取り - 直接スクリプト

**引数と実行の流れ：**

- group=1 は静的タイルデータを選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味はserialとは一致しません。

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-2見つかったアイテムのプロパティgraphicを読み取る---スクリプト関数"></a>
#### 2。見つかったアイテムのプロパティgraphicを読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は serial を返します。 GetType はそれを数値の graphic に変換します。
- group=1 は項目に使用されます。 tileId graphic ではアイテムではなく送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-3キャラクターの下の地面のプロパティを読み取る---シナリオクラス"></a>
#### 3。キャラクターの下の地面のプロパティを読み取る - シナリオクラス

**引数と実行の流れ：**

- 最初の 2 つの引数 GetLandscapeTile は現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic ランドが含まれています。 group=0 は土地タイルデータを選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 を与えます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilelayer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettilelayer-uogettilelayergroup-tileid--uogettilelayeranyany"></a>
#### `UO.GetTileLayer(group, tileId)` — `UO.GetTileLayer(Any,Any)`

**引数:** `group` (Any), `tileId` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileLayer`](JA-Runtime-Helpers-E#helper-e8ae529f01cd0d22).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](JA-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetTileLayer(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilename"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilename) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilename) · [English](EN-UO-Commands-13#entry-api-uo-gettilename) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilename) · [Français](FR-UO-Commands-14#entry-api-uo-gettilename) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilename) · [Español](ES-UO-Commands-14#entry-api-uo-gettilename) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilename) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilename) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilename)

<a name="entry-api-uo-gettilename-uogettilename"></a>
## UO.GetTileName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettilename-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetTileName(object? group, object? tileId);
```

tiledata エントリから名前 graphic を読み取ります。

<a name="entry-api-uo-gettilename-引数"></a>
### 引数

- `group` - 0 - 土地テーブル。 1 — 静的graphic のテーブル。実装では、null 以外のグループはすべて 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — タイルデータ内のグラフィック/type エントリ。通常は整数 0…65535。これはオブジェクトの serial やセル内の静的なインデックスではありません。

<a name="entry-api-uo-gettilename-戻り値"></a>
### 戻り値

string - ゲームのタイルデータ ファイルからの名前。空の文字列は、空の名前または無効な tileId を意味します。名前はゲーム リソースから取得され、インターフェイス言語 IDE に自動的に翻訳されません。これは、サーバーからの特定のアイテムの名前ではありません。

<a name="entry-api-uo-gettilename-動作"></a>
### 動作

- このコマンドは、参照エントリ graphic を読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

<a name="entry-api-uo-gettilename-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettilename-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilename-1既知の静的-graphic-のプロパティの読み取り---直接スクリプト"></a>
#### 1。既知の静的 graphic のプロパティの読み取り - 直接スクリプト

**引数と実行の流れ：**

- group=1 は静的タイルデータを選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味はserialとは一致しません。

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-2見つかったアイテムのプロパティgraphicを読み取る---スクリプト関数"></a>
#### 2。見つかったアイテムのプロパティgraphicを読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は serial を返します。 GetType はそれを数値の graphic に変換します。
- group=1 は項目に使用されます。 tileId graphic ではアイテムではなく送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-3キャラクターの下の地面のプロパティを読み取る---シナリオクラス"></a>
#### 3。キャラクターの下の地面のプロパティを読み取る - シナリオクラス

**引数と実行の流れ：**

- 最初の 2 つの引数 GetLandscapeTile は現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic ランドが含まれています。 group=0 は土地タイルデータを選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 を与えます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilename-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettilename-uogettilenamegroup-tileid--uogettilenameanyany"></a>
#### `UO.GetTileName(group, tileId)` — `UO.GetTileName(Any,Any)`

**引数:** `group` (Any), `tileId` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileName`](JA-Runtime-Helpers-6#helper-63c78b4a32419299).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](JA-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilexym"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilexym) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilexym) · [English](EN-UO-Commands-13#entry-api-uo-gettilexym) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilexym) · [Français](FR-UO-Commands-14#entry-api-uo-gettilexym) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilexym) · [Español](ES-UO-Commands-14#entry-api-uo-gettilexym) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilexym) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilexym) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilexym)

<a name="entry-api-uo-gettilexym-uogettilexym"></a>
## UO.GetTileXYM

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettilexym-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTileXYM(object? x, object? y, object? map, object? tileStart, object? tileEnd, object? uoPath);
```

現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。

<a name="entry-api-uo-gettilexym-引数"></a>
### 引数

- `x` — X セル、int を調整します。
- `y` — Y セル、int を調整します。
- `map` — カード番号。 World.MapIndex と一致し、World.Map が存在する必要があります。
- `tileStart` — 下部の有効なグラフィック境界線。
- `tileEnd` — グラフィックの上部に含まれる境界線。逆の範囲は再配置されず、一致は生成されません。
- `uoPath` - 互換性パラメータは string に変換されますが、現在のブリッジはそれを使用せず、他のファイル フォルダ UO をロードしません。

<a name="entry-api-uo-gettilexym-戻り値"></a>
### 戻り値

フラットクワッドを含む int 配列 [graphic,x,y,z,graphic,x,y,z,...]。マップ エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。

<a name="entry-api-uo-gettilexym-動作"></a>
### 動作

- World.Map.GetTile(x,y).TNext に従い、tileStart<=Graphic<=tileEnd をチェックします。オブジェクト タイプは個別にフィルタリングされません。オブジェクト タイプは単なる静的なものではなく、セルのチェーンです。
- このコマンドは、クライアントのロードされたジオメトリを読み取ります。別のマップ/ファセットからのデータはロードされません。 uoPath パラメータはファイルのダウンロードには使用されません。エントリの数は配列の長さ/4と同じです。

<a name="entry-api-uo-gettilexym-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettilexym-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettilexym-1現在のセルのすべてのグラフは直接スクリプトです"></a>
#### 1。現在のセルのすべてのグラフは直接スクリプトです

**引数と実行の流れ：**

- 各エントリには 4 つの int が必要です。

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-2-graphic-と高さを印刷---スクリプト関数"></a>
#### 2。 graphic と高さを印刷 - スクリプト関数

**引数と実行の流れ：**

- インデックス i と i+3 は、同じレコードの graphic と z に対応します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-3逆範囲---スクリプトクラス"></a>
#### 3。逆範囲 - スクリプトクラス

**引数と実行の流れ：**

- 範囲 100..99 には graphic が含まれず、空の配列が生成されます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilexym-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettilexym-uogettilexymx-y-map-tilestart-tileend-uopath--uogettilexymanyanyanyanyanyany"></a>
#### `UO.GetTileXYM(x, y, map, tileStart, tileEnd, uoPath)` — `UO.GetTileXYM(Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `map` (Any), `tileStart` (Any), `tileEnd` (Any), `uoPath` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileXYM`](JA-Runtime-Helpers-E#helper-e5ba7598b36efea2).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](JA-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](JA-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettitle"></a>

[Українська](UO-Commands-17#entry-api-uo-gettitle) · [Русский](RU-UO-Commands-17#entry-api-uo-gettitle) · [English](EN-UO-Commands-13#entry-api-uo-gettitle) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettitle) · [Français](FR-UO-Commands-14#entry-api-uo-gettitle) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettitle) · [Español](ES-UO-Commands-14#entry-api-uo-gettitle) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettitle) · [日本語](JA-UO-Commands-15#entry-api-uo-gettitle) · [한국어](KO-UO-Commands-14#entry-api-uo-gettitle)

<a name="entry-api-uo-gettitle-uogettitle"></a>
## UO.GetTitle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettitle-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTitle(object? objID);
```

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。

<a name="entry-api-uo-gettitle-引数"></a>
### 引数

- `objID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

<a name="entry-api-uo-gettitle-戻り値"></a>
### 戻り値

string — モバイルのタイトルフィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID が欠落している場合は空の文字列。これは、serial、フルネーム、またはプロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

<a name="entry-api-uo-gettitle-動作"></a>
### 動作

- 呼び出し自体はローカル データを読み取り、サーバーを待機せず、シングル クリックも送信しません。名前/タイトルをリクエストするには、ClickOnObject を単独で使用します。応答は非同期で返されます。
- 既存の文字には空の文字列も使用できます。 Exists チェックは、オブジェクトがロードされているかどうかという別の質問に答えます。
- この実装では、代替名がキャラクターの Title フィールドにマップされます。

<a name="entry-api-uo-gettitle-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettitle-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTitle("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettitle-1あなたのキャラクターのタイトル---直接のスクリプト"></a>
#### 1。あなたのキャラクターのタイトル - 直接のスクリプト

**引数と実行の流れ：**

- ObjID=self — 現在のクライアントの文字。
- タイトルにはタイトルのみが含まれます。フィールドが空であっても、スクリプト エラーを意味するものではありません。

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="entry-api-uo-gettitle-2選択文字の確認---スクリプト機能"></a>
#### 2。選択文字の確認 - スクリプト機能

**引数と実行の流れ：**

- ObjID=id — 最後のターゲットの serial。 GetNameとタイトルは分けて読みます。
- 項目ターゲットには Title フィールドがないため、空の文字列が返されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettitle-3読み取る前に名前の入力を求める---スクリプト-クラス"></a>
#### 3。読み取る前に名前の入力を求める - スクリプト クラス

**引数と実行の流れ：**

- 350 — シングルクリック後のミリ秒単位の一時停止の例。これはゲッター パラメーターではありません。
- サーバーが後で応答するか、タイトルを転送しない可能性があります。空の文字列の処理を保持します。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettitle-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettitle-uogettitleobjid--uogettitleany"></a>
#### `UO.GetTitle(objID)` — `UO.GetTitle(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-360b98374ee0570c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](JA-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltip"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltip) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltip) · [English](EN-UO-Commands-13#entry-api-uo-gettooltip) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltip) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltip) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltip) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltip) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltip) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltip) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltip)

<a name="entry-api-uo-gettooltip-uogettooltip"></a>
## UO.GetTooltip

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettooltip-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTooltip(object? objID);
```

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。

<a name="entry-api-uo-gettooltip-引数"></a>
### 引数

- `objID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

<a name="entry-api-uo-gettooltip-戻り値"></a>
### 戻り値

string — 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。 ObjID=0 の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc とパラメータは GetTooltipRec によって返されます。

<a name="entry-api-uo-gettooltip-動作"></a>
### 動作

- エントリがすでに OPL に存在する場合、そのテキストがすぐに返されます。エントリがない場合は、プロパティ要求が送信され、最大 200 ミリ秒以内に応答が返され、10 ミリ秒ごとにチェックされます。一時停止しても応答は保証されません。
- アクセス可能なオブジェクトと、サーバーによるプロパティのサポートが必要です。空の結果は、オブジェクトが存在しないことを証明するものではありません。Exists を個別に使用してください。
- テキストにはサーバー マークアップが含まれる場合があります。行位置によって数値プロパティを解析しないでください。これには GetTooltipRec を使用します。

<a name="entry-api-uo-gettooltip-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettooltip-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltip-1バックパック内のアイテムのプロパティ---直接スクリプト"></a>
#### 1。バックパック内のアイテムのプロパティ - 直接スクリプト

**引数と実行の流れ：**

- FindType: ゴールド 0x0EED、任意の hue=-1、直接コンテンツ backpack。 ObjID=item - serial が見つかりました。
- ゲッターの結果はテキストであり、ゴールドの量ではありません。数量には FindCount(品目) を使用します。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-2応答なしの処理---スクリプト関数"></a>
#### 2。応答なしの処理 - スクリプト関数

**引数と実行の流れ：**

- ObjID=lasttarget は目的のオブジェクトを指している必要があります。
- 空の文字列は個別に処理されます。リクエストを無限ループで自動的に繰り返す必要はありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-3次のアクションまでテキストを保存---スクリプト-クラス"></a>
#### 3。次のアクションまでテキストを保存 - スクリプト クラス

**引数と実行の流れ：**

- id と Saved は別個の変数です。オブジェクトの一意の ID とそのテキストのスナップショットです。
- 保存された内容は、後でサーバー上のプロパティが変更されても自動的に変更されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltip-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](JA-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltiprec"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltiprec) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltiprec) · [English](EN-UO-Commands-13#entry-api-uo-gettooltiprec) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltiprec) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltiprec) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltiprec) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltiprec) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltiprec) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltiprec)

<a name="entry-api-uo-gettooltiprec-uogettooltiprec"></a>
## UO.GetTooltipRec

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettooltiprec-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。

<a name="entry-api-uo-gettooltiprec-引数"></a>
### 引数

- `objID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

<a name="entry-api-uo-gettooltiprec-戻り値"></a>
### 戻り値

Array<Array> は、プロパティ行の単一のスナップショットです。各行は [clilocID:int,parameters:Array<string>] と等しくなります。 rows[i][0] はローカライズされたメッセージの番号、rows[i][1] はパラメータの配列です。 ArrayLength(行) — プロパティの数。 ArrayLength(パラメータ) — 1 つのプロパティのパラメータの数。 ObjID=0、またはレコードを受信しない場合は空の配列。これは、ID 項目のリストや完成したテキストではありません。

<a name="entry-api-uo-gettooltiprec-動作"></a>
### 動作

- キャッシュ エントリはすぐに返されます。 OPL が欠落している場合、プロパティは最大 120 ミリ秒待機してクエリされます。手順をキャンセルすると待機が中断されます。既知の空の OPL は期待を引き起こしません。
- 初期サービス タブは、ClilocLoader のようにスキップされます。空の内部パラメータは位置を保存します。 #番号は、後のローカライズのために文字列として保存されます。不明なパラメータは空の配列を生成します。
- 返された配列を変更しても、クライアントのキャッシュは変更されません。テキストには GetTooltip/GetCliloc を使用します。 1 行を翻訳するには - GetClilocByID(clilocID, パラメータ)。

<a name="entry-api-uo-gettooltiprec-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettooltiprec-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltiprec-1すべてのプロパティ番号を表示---直接スクリプト"></a>
#### 1。すべてのプロパティ番号を表示 - 直接スクリプト

**引数と実行の流れ：**

- ObjID=lasttarget — オブジェクト。 rows にはプロパティが含まれます。i は 0 のインデックスです。 row[0] は cliloc であり、serial ではありません。
- 空の配列ではループが失敗します。各レコードは 1 回処理されます。

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-2各レコードをパラメータとともに翻訳する---スクリプト関数"></a>
#### 2。各レコードをパラメータとともに翻訳する - スクリプト関数

**引数と実行の流れ：**

- GetClilocByID は、clilocID=row[0] および置換配列=row[1] を受け取ります。
- パラメータは順番に保持されます。パラメータの配列ではなく行全体を渡さないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-3既知のプロパティの数値パラメータを取得する---スクリプト-クラス"></a>
#### 3。既知のプロパティの数値パラメータを取得する - スクリプト クラス

**引数と実行の流れ：**

- 募集 - ID プロパティの例;目的の cliloc に置き換えます。 args[0] は最初のパラメータで、最初は string です。
- Val の前に、パラメータの数と数値形式がチェックされます。パラメータにはテキストまたは #cliloc リンクを指定できます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltiprec-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](JA-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradecontainer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradecontainer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradecontainer) · [English](EN-UO-Commands-13#entry-api-uo-gettradecontainer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradecontainer) · [Français](FR-UO-Commands-15#entry-api-uo-gettradecontainer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradecontainer) · [Español](ES-UO-Commands-14#entry-api-uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradecontainer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradecontainer) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradecontainer)

<a name="entry-api-uo-gettradecontainer-uogettradecontainer"></a>
## UO.GetTradeContainer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettradecontainer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTradeContainer(object? tradeNum, object? num);
```

2 つの交換コンテナのうちの 1 つの数値 serial を返します。

<a name="entry-api-uo-gettradecontainer-引数"></a>
### 引数

- `tradeNum` — 整数: 1 から TradeCount() までの現在のウィンドウ番号。 0 および負の値は許可されません。ここはserialではありません。
- `num` - 1 - 自身のコンテナ、2 - パートナーのコンテナ。残りの値は 0 を返します。

<a name="entry-api-uo-gettradecontainer-戻り値"></a>
### 戻り値

int: 32 ビット serial コンテナ。 0 ウィンドウがない場合、または番号が間違っている場合。ここはtypeではありません。最上位ビットは保持されます。> 0 や == true ではなく、!= 0 を確認してください。

<a name="entry-api-uo-gettradecontainer-動作"></a>
### 動作

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 でウィンドウを番号付けします。 TradeContainer/TradeOpponent/TradeName および TradeCheck のすべての形式 - 0。これは、このクライアントの明らかな互換性です。異なるエンジンの外部リファレンス ブックは、異なる参照ポイントを使用します。
- 読み取りは、現在の世界のライブ ウィンドウを使用してゲーム スレッド上で実行されます。閉じた窓はカウントされません。読み取り呼び出しはパケットを送信せず、応答を待ちません。 UI の順序は、ウィンドウを開いたり閉じたり、上に移動したりすると変更されることがあります。この番号は永続的な識別子ではありません。
- ConfirmTrade とその TradeCheck レコードは、同意が変更された場合にのみパケットを送信します。他の人の同意はサーバーによって決定されます。 CancelTradeは一度キャンセルを送信します。 1/true はローカルの状態/処理であり、交換の完了を保証するものではありません。名前と両方の契約は、品目の構成が変わっていないことを証明するものではありません。

<a name="entry-api-uo-gettradecontainer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettradecontainer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradecontainer-1直接読み取りまたはアクション---直接スクリプト"></a>
#### 1。直接読み取りまたはアクション - 直接スクリプト

**引数と実行の流れ：**

- 呼び出しは 1 回行われ、結果は value/result に格納されます。 0 は最初のインデックス、1 は最初の番号です (このコマンドの構文を参照)。 HEX は数値の serial を示します。 Convert.ToString — 数値または文字列。

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-2その他のスクリプトとオプション---スクリプト機能"></a>
#### 2。その他のスクリプトとオプション - スクリプト機能

**引数と実行の流れ：**

- 合計 — ウィンドウ数のスナップショット。 Index - 現在のインデックス/番号。列挙例では何も確認できません。 GetTradeContainer では、2 つの呼び出しが最初のウィンドウ (1) の自分のコンテナー (1) ​​と他の人のコンテナー (2) を読み取ります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-3すべての機能を備えた完全なヘルパー---スクリプト-クラス"></a>
#### 3。すべての機能を備えた完全なヘルパー - スクリプト クラス

**引数と実行の流れ：**

- ヘルパーは完全に指定されており、実際には Main から呼び出されます。範囲/ID チェックはエラーのリスクを軽減しますが、複数の呼び出しはアトミックではありません。呼び出し間でウィンドウが変更される可能性があります。アクション expectedPartner — 保存された serial キャラクター。これは交換の価格や内容をレビューするものではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradecontainer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettradecontainer-uogettradecontainertradenum-num--uogettradecontaineranyany"></a>
#### `UO.GetTradeContainer(tradeNum, num)` — `UO.GetTradeContainer(Any,Any)`

**引数:** `tradeNum` (Any), `num` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a9168436bca9384f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](JA-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponent"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponent) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponent) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponent) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponent) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponent) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponent) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponent) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponent) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponent)

<a name="entry-api-uo-gettradeopponent-uogettradeopponent"></a>
## UO.GetTradeOpponent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettradeopponent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTradeOpponent(object? tradeNum);
```

パートナーキャラクターの数値serialを返します。

<a name="entry-api-uo-gettradeopponent-引数"></a>
### 引数

- `tradeNum` — 整数: 1 から TradeCount() までの現在のウィンドウ番号。 0 および負の値は許可されません。ここはserialではありません。

<a name="entry-api-uo-gettradeopponent-戻り値"></a>
### 戻り値

int: LocalSerial ウィンドウの serial 文字。窓がない場合は0。コンテナでも bool でもありません。 != 0 を確認してください。

<a name="entry-api-uo-gettradeopponent-動作"></a>
### 動作

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 でウィンドウを番号付けします。 TradeContainer/TradeOpponent/TradeName および TradeCheck のすべての形式 - 0。これは、このクライアントの明らかな互換性です。異なるエンジンの外部リファレンス ブックは、異なる参照ポイントを使用します。
- 読み取りは、現在の世界のライブ ウィンドウを使用してゲーム スレッド上で実行されます。閉じた窓はカウントされません。読み取り呼び出しはパケットを送信せず、応答を待ちません。 UI の順序は、ウィンドウを開いたり閉じたり、上に移動したりすると変更されることがあります。この番号は永続的な識別子ではありません。
- ConfirmTrade とその TradeCheck レコードは、同意が変更された場合にのみパケットを送信します。他の人の同意はサーバーによって決定されます。 CancelTradeは一度キャンセルを送信します。 1/true はローカルの状態/処理であり、交換の完了を保証するものではありません。名前と両方の契約は、品目の構成が変わっていないことを証明するものではありません。

<a name="entry-api-uo-gettradeopponent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettradeopponent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponent-1直接読み取りまたはアクション---直接スクリプト"></a>
#### 1。直接読み取りまたはアクション - 直接スクリプト

**引数と実行の流れ：**

- 呼び出しは 1 回行われ、結果は value/result に格納されます。 0 は最初のインデックス、1 は最初の番号です (このコマンドの構文を参照)。 HEX は数値の serial を示します。 Convert.ToString — 数値または文字列。

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-2その他のスクリプトとオプション---スクリプト機能"></a>
#### 2。その他のスクリプトとオプション - スクリプト機能

**引数と実行の流れ：**

- 合計 — ウィンドウ数のスナップショット。 Index - 現在のインデックス/番号。列挙例では何も確認できません。 GetTradeContainer では、2 つの呼び出しが最初のウィンドウ (1) の自分のコンテナー (1) ​​と他の人のコンテナー (2) を読み取ります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-3すべての機能を備えた完全なヘルパー---スクリプト-クラス"></a>
#### 3。すべての機能を備えた完全なヘルパー - スクリプト クラス

**引数と実行の流れ：**

- ヘルパーは完全に指定されており、実際には Main から呼び出されます。範囲/ID チェックはエラーのリスクを軽減しますが、複数の呼び出しはアトミックではありません。呼び出し間でウィンドウが変更される可能性があります。アクション expectedPartner — 保存された serial キャラクター。これは交換の価格や内容をレビューするものではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettradeopponent-uogettradeopponenttradenum--uogettradeopponentany"></a>
#### `UO.GetTradeOpponent(tradeNum)` — `UO.GetTradeOpponent(Any)`

**引数:** `tradeNum` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fef7d3a8ed043652).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](JA-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponentname"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponentname) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponentname) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponentname) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponentname) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponentname) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponentname) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponentname)

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentname"></a>
## UO.GetTradeOpponentName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettradeopponentname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTradeOpponentName(object? tradeNum);
```

交換ウィンドウとともに受け取ったパートナー名を返します。

<a name="entry-api-uo-gettradeopponentname-引数"></a>
### 引数

- `tradeNum` — 整数: 1 から TradeCount() までの現在のウィンドウ番号。 0 および負の値は許可されません。ここはserialではありません。

<a name="entry-api-uo-gettradeopponentname-戻り値"></a>
### 戻り値

string: 交換開始パッケージの名前。ウィンドウまたは名前がない場合は空の文字列。もう名前は聞かない。

<a name="entry-api-uo-gettradeopponentname-動作"></a>
### 動作

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 でウィンドウを番号付けします。 TradeContainer/TradeOpponent/TradeName および TradeCheck のすべての形式 - 0。これは、このクライアントの明らかな互換性です。異なるエンジンの外部リファレンス ブックは、異なる参照ポイントを使用します。
- 読み取りは、現在の世界のライブ ウィンドウを使用してゲーム スレッド上で実行されます。閉じた窓はカウントされません。読み取り呼び出しはパケットを送信せず、応答を待ちません。 UI の順序は、ウィンドウを開いたり閉じたり、上に移動したりすると変更されることがあります。この番号は永続的な識別子ではありません。
- ConfirmTrade とその TradeCheck レコードは、同意が変更された場合にのみパケットを送信します。他の人の同意はサーバーによって決定されます。 CancelTradeは一度キャンセルを送信します。 1/true はローカルの状態/処理であり、交換の完了を保証するものではありません。名前と両方の契約は、品目の構成が変わっていないことを証明するものではありません。

<a name="entry-api-uo-gettradeopponentname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettradeopponentname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponentname-1直接読み取りまたはアクション---直接スクリプト"></a>
#### 1。直接読み取りまたはアクション - 直接スクリプト

**引数と実行の流れ：**

- 呼び出しは 1 回行われ、結果は value/result に格納されます。 0 は最初のインデックス、1 は最初の番号です (このコマンドの構文を参照)。 HEX は数値の serial を示します。 Convert.ToString — 数値または文字列。

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-gettradeopponentname-2その他のスクリプトとオプション---スクリプト機能"></a>
#### 2。その他のスクリプトとオプション - スクリプト機能

**引数と実行の流れ：**

- 合計 — ウィンドウ数のスナップショット。 Index - 現在のインデックス/番号。列挙例では何も確認できません。 GetTradeContainer では、2 つの呼び出しが最初のウィンドウ (1) の自分のコンテナー (1) ​​と他の人のコンテナー (2) を読み取ります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-gettradeopponentname-3すべての機能を備えた完全なヘルパー---スクリプト-クラス"></a>
#### 3。すべての機能を備えた完全なヘルパー - スクリプト クラス

**引数と実行の流れ：**

- ヘルパーは完全に指定されており、実際には Main から呼び出されます。範囲/ID チェックはエラーのリスクを軽減しますが、複数の呼び出しはアトミックではありません。呼び出し間でウィンドウが変更される可能性があります。アクション expectedPartner — 保存された serial キャラクター。これは交換の価格や内容をレビューするものではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponentname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentnametradenum--uogettradeopponentnameany"></a>
#### `UO.GetTradeOpponentName(tradeNum)` — `UO.GetTradeOpponentName(Any)`

**引数:** `tradeNum` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a422fc033dd56d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](JA-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettype"></a>

[Українська](UO-Commands-17#entry-api-uo-gettype) · [Русский](RU-UO-Commands-17#entry-api-uo-gettype) · [English](EN-UO-Commands-13#entry-api-uo-gettype) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettype) · [Français](FR-UO-Commands-15#entry-api-uo-gettype) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettype) · [Español](ES-UO-Commands-14#entry-api-uo-gettype) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettype) · [日本語](JA-UO-Commands-15#entry-api-uo-gettype) · [한국어](KO-UO-Commands-15#entry-api-uo-gettype)

<a name="entry-api-uo-gettype-uogettype"></a>
## UO.GetType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gettype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetType(object? objID);
```

項目の数値 graphic または文字の body を読み取ります。

<a name="entry-api-uo-gettype-引数"></a>
### 引数

<a name="entry-api-uo-gettype-戻り値"></a>
### 戻り値

int - アイテムの graphic/type またはキャラクターの body (例: ゴールドの場合は 0x0EED (3821))。オブジェクトが見つからない場合は、値 0 が返されます。 GetType は serial またはテキスト「0x...」を返しません。文字列形式は GetGraphic で与えられます。

<a name="entry-api-uo-gettype-動作"></a>
### 動作

- このコマンドはクライアントのローカル データを読み取ります。ターゲットは送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

<a name="entry-api-uo-gettype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gettype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettype-1数値-type-を定数と比較---直接スクリプト"></a>
#### 1。数値 type を定数と比較 - 直接スクリプト

**引数と実行の流れ：**

- ObjID="lastobject" - 特定のオブジェクトのエイリアス。
- 0x0EED は graphic の番号です。比較では、そのような serial を持つオブジェクトは検索されません。

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettype-2-type-自身のバックパックを取得---スクリプト機能"></a>
#### 2。 type 自身のバックパックを取得 - スクリプト機能

**引数と実行の流れ：**

- ObjID="backpack" - 現在のバックパック。
- Convert.ToString は、返された数値を出力用にフォーマットします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="entry-api-uo-gettype-3-type---スクリプトクラスを読み取る前にオブジェクトの存在を確認します"></a>
#### 3。 type - スクリプトクラスを読み取る前にオブジェクトの存在を確認します

**引数と実行の流れ：**

- 空の文字列 FindType は、Exists の前にチェックされます。
- Exists はブール値 1/0 を返します。 GetType は数値 graphic を返します。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](JA-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getusercodepage"></a>

[Українська](UO-Commands-17#entry-api-uo-getusercodepage) · [Русский](RU-UO-Commands-17#entry-api-uo-getusercodepage) · [English](EN-UO-Commands-13#entry-api-uo-getusercodepage) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getusercodepage) · [Français](FR-UO-Commands-15#entry-api-uo-getusercodepage) · [Italiano](IT-UO-Commands-14#entry-api-uo-getusercodepage) · [Español](ES-UO-Commands-14#entry-api-uo-getusercodepage) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getusercodepage) · [日本語](JA-UO-Commands-15#entry-api-uo-getusercodepage) · [한국어](KO-UO-Commands-15#entry-api-uo-getusercodepage)

<a name="entry-api-uo-getusercodepage-uogetusercodepage"></a>
## UO.GetUserCodepage

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getusercodepage-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetUserCodepage();
```

プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。

<a name="entry-api-uo-getusercodepage-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getusercodepage-戻り値"></a>
### 戻り値

int — 現在のプロセスの Encoding.Default.CodePage。これは .NET エンコーディングであり、選択した音声エンコーディング UO ではありません。

<a name="entry-api-uo-getusercodepage-動作"></a>
### 動作

- プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。値は環境によって異なります。NET; Windows ANSI が保証されているとは見なされません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="entry-api-uo-getusercodepage-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getusercodepage-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="entry-api-uo-getusercodepage-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="entry-api-uo-getusercodepage-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。値は環境によって異なります。NET; Windows ANSI が保証されているとは見なされません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getusercodepage-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getusercodepage-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](JA-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatic"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatic) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatic) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatic) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatic) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatic) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatic) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatic) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatic) · [日本語](JA-UO-Commands-15#entry-api-uo-getuserstatic) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatic)

<a name="entry-api-uo-getuserstatic-uogetuserstatic"></a>
## UO.GetUserStatic

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getuserstatic-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetUserStatic(object? id);
```

保存されたユーザー静的レコードを読み取ります。

<a name="entry-api-uo-getuserstatic-引数"></a>
### 引数

- `id` - int ID、AddUserStatic によって取得。世界のgraphic/typeやserialではありません。

<a name="entry-api-uo-getuserstatic-戻り値"></a>
### 戻り値

string — 保存されたシリアル化されたレコード。不明 ID は空の文字列を返します。

<a name="entry-api-uo-getuserstatic-動作"></a>
### 動作

- state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。 単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-getuserstatic-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getuserstatic-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatic-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたユーザー静的レコードを読み取ります。

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="entry-api-uo-getuserstatic-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatic-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatic-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getuserstatic-uogetuserstaticid--uogetuserstaticany"></a>
#### `UO.GetUserStatic(id)` — `UO.GetUserStatic(Any)`

**引数:** `id` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatic`](JA-Runtime-Helpers-6#helper-6ca2648abc52b697).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


