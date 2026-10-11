[Українська](CSharp-Files-JSON) · [Русский](RU-CSharp-Files-JSON) · [English](EN-CSharp-Files-JSON) · [Deutsch](DE-CSharp-Files-JSON) · [Français](FR-CSharp-Files-JSON) · [Italiano](IT-CSharp-Files-JSON) · [Español](ES-CSharp-Files-JSON) · [繁體中文](ZH-TW-CSharp-Files-JSON) · [日本語](JA-CSharp-Files-JSON) · [한국어](KO-CSharp-Files-JSON)

# Файлы, потоки и JSON

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`System.IO` предоставляет файлы, каталоги и потоки. `Path.Combine` соединяет пути, `File` работает с целым содержимым, `Stream` — с последовательностью байтов. Кодировка определяет преобразование текста. Асинхронным операциям передавайте токен отмены.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var counts = new int[] { 2, 3 };
string json = System.Text.Json.JsonSerializer.Serialize(counts);
System.Console.WriteLine(json);
```

Результат:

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

Относительный путь зависит от рабочего каталога процесса. JSON хранит данные и не исполняет C#-код. Выбирайте сериализацию, подходящую вашим свойствам, конструкторам и настройкам имён.

Официальная документация: [Файлы, потоки и JSON — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/file-system/).

