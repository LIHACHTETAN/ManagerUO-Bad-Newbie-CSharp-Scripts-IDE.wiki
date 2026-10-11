[Українська](CSharp-Files-JSON) · [Русский](RU-CSharp-Files-JSON) · [English](EN-CSharp-Files-JSON) · [Deutsch](DE-CSharp-Files-JSON) · [Français](FR-CSharp-Files-JSON) · [Italiano](IT-CSharp-Files-JSON) · [Español](ES-CSharp-Files-JSON) · [繁體中文](ZH-TW-CSharp-Files-JSON) · [日本語](JA-CSharp-Files-JSON) · [한국어](KO-CSharp-Files-JSON)

# Файли, потоки та JSON

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`System.IO` надає файли, каталоги та потоки. "`Path.Combine`" з'єднує шляхи, "`File`" працює з цілим вмістом, "`Stream`" - з послідовністю байтів. Кодування визначає перетворення тексту. Асинхронним операціям передавайте токен скасування.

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

Відносний шлях залежить від робочого каталогу процесу. JSON зберігає дані та не виконує C#-код. Вибирайте серіалізацію, що відповідає вашим властивостям, конструкторам та налаштуванням імен.

Офіційна документація: [Файли, потоки та JSON — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/file-system/).
