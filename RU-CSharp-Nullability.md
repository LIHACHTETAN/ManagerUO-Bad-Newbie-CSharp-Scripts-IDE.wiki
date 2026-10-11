[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, nullable-типы и проверки

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`T?` для типа значения допускает отсутствие значения, например `int?`. Nullable-аннотации ссылочных типов помогают компилятору находить потенциальное обращение к `null`; они не добавляют автоматическую runtime-проверку. `?.` выполняет условный доступ, `??` задаёт замену, `??=` присваивает при `null`.

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

Оператор `!` подавляет предупреждение анализа null, но не предотвращает исключение. Для nullable-типа значения проверяйте `HasValue`, используйте шаблон или `GetValueOrDefault`. Отсутствующий объект и числовой ноль — разные состояния.

Официальная документация: [null, nullable-типы и проверки — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).
