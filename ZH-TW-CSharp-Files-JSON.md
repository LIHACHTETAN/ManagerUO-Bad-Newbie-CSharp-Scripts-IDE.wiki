[Українська](CSharp-Files-JSON) · [Русский](RU-CSharp-Files-JSON) · [English](EN-CSharp-Files-JSON) · [Deutsch](DE-CSharp-Files-JSON) · [Français](FR-CSharp-Files-JSON) · [Italiano](IT-CSharp-Files-JSON) · [Español](ES-CSharp-Files-JSON) · [繁體中文](ZH-TW-CSharp-Files-JSON) · [日本語](JA-CSharp-Files-JSON) · [한국어](KO-CSharp-Files-JSON)

# 檔案、串流和JSON

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

`System.IO` 提供檔案、目錄和串流。 `Path.Combine` 連接路徑，`File` 適用於整個內容，`Stream` 適用於位元組序列。編碼決定了文本的轉換方式。對於非同步操作，傳遞取消令牌。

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

相對路徑取決於進程的工作目錄。 JSON 儲存數據，不執行C# 程式碼。選擇適合您的屬性、建構函式和命名設定的序列化。

官方文件：[文件、串流和 JSON - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/file-system/)。
