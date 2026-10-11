[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

クライアントのグラフィックス ウィンドウのスナップショットを保存します。

## 引数

- `name` — オプションのファイル名。 .jpg/.jpeg は JPEG を選択し、その他/なしは PNG を選択します。名前からディレクトリが削除されます。ベース名のみが使用されます。
- `file` — オプションのファイル名。 .jpg/.jpeg は JPEG を選択し、その他/なしは PNG を選択します。名前からディレクトリが削除されます。ベース名のみが使用されます。
- `quality` — オプションの int、デフォルトは 100、1..100 に限定されます。 JPEG に影響します。 PNG は非可逆品質を使用しません。
- `includeUI` - オプションの bool、デフォルトの true。 falseはUIを使わずに世界/照明を描きます。

## 戻り値

数値フラグ int: 1 - 画像ファイルが保存されました、 0 - キャプチャ/書き込みエラー。グラフィックス ウィンドウがないと、RequireGameView は TakeScreenshot の前にエラーをスローします。

## 動作

- TakeScreenshot は ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、空の場合は日付によって名前を自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。
- UI を使用するとバックバッファを読み取ります。 UI がない場合は RenderTarget2D が作成され、世界がレンダリングされます。 JPEG は復元により一時的に FNA_GRAPHICS_JPEG_SAVE_QUALITY を設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として与えられます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- クライアントのグラフィックス ウィンドウのスナップショットを保存します。

```csharp
UO.Print(UO.Snap());
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- TakeScreenshot は ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、空の場合は日付によって名前を自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- UI を使用するとバックバッファを読み取ります。 UI がない場合は RenderTarget2D が作成され、世界がレンダリングされます。 JPEG は復元により一時的に FNA_GRAPHICS_JPEG_SAVE_QUALITY を設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として与えられます。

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
