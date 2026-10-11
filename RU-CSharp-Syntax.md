[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# Синтаксис, комментарии и имена

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Имена чувствительны к регистру: `value` и `Value` — разные идентификаторы. Ключевое слово можно использовать как имя с `@`, например `@event`. Пробелы обычно разделяют токены, а `{ }` задают блок. Комментарии `//` продолжаются до конца строки, `/* */` занимают несколько строк.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

Литералы задают числа, строки, символы, `true`, `false` и `null`. Unicode допустим в строках и именах. Не путайте символ `'A'` со строкой `"A"`.

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

Официальная документация: [Синтаксис, комментарии и имена — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/).

