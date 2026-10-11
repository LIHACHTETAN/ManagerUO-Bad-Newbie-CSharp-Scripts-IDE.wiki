[Українська](CSharp-Files-JSON) · [Русский](RU-CSharp-Files-JSON) · [English](EN-CSharp-Files-JSON) · [Deutsch](DE-CSharp-Files-JSON) · [Français](FR-CSharp-Files-JSON) · [Italiano](IT-CSharp-Files-JSON) · [Español](ES-CSharp-Files-JSON) · [繁體中文](ZH-TW-CSharp-Files-JSON) · [日本語](JA-CSharp-Files-JSON) · [한국어](KO-CSharp-Files-JSON)

# ファイル、ストリーム、および JSON

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

`System.IO` はファイル、ディレクトリ、ストリームを提供します。 `Path.Combine` はパスを接続し、`File` はコンテンツ全体を処理し、`Stream` はバイトのシーケンスを処理します。エンコーディングによって、テキストがどのように変換されるかが決まります。非同期操作の場合は、キャンセル トークンを渡します。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var counts = new int[] { 2, 3 };
string json = System.Text.Json.JsonSerializer.Serialize(counts);
System.Console.WriteLine(json);
```

結果:

```text
[2,3]
```

<!-- SIMPLE-CSharp-END -->

```csharp
using System.IO;
using System.Text;
string file = Path.Combine(Path.GetTempPath(), Guid.NewGuid() + ".txt");
try
{
    await File.WriteAllTextAsync(file, "C# text", Encoding.UTF8, Cancellation);
    string text = await File.ReadAllTextAsync(file, Encoding.UTF8, Cancellation);
    UO.Print(text);
}
finally
{
    if (File.Exists(file)) File.Delete(file);
}
```

```csharp
record Settings(int Delay, string Mode);
var settings = new Settings(100, "idle");
string json = System.Text.Json.JsonSerializer.Serialize(settings);
Settings? restored = System.Text.Json.JsonSerializer.Deserialize<Settings>(json);
UO.Print(restored?.Mode ?? "missing");
```

相対パスはプロセスの作業ディレクトリによって異なります。 JSON はデータを保存し、C# コードは実行しません。プロパティ、コンストラクター、名前設定に適したシリアル化を選択してください。

公式ドキュメント: [ファイル、ストリーム、および JSON - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/file-system/)。

