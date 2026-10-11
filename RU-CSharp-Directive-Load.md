[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# Подключение .csx выходников

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Скриптовая директива загружает другой .csx файл. Для обычного проекта используйте Compile или ProjectReference.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.csx)

Сохраните этот пример отдельно как `Example.csx`. Запускайте его независимо от остальных примеров страницы.

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

Результат:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#load "helper.csx"
```

## Отдельная вспомогательная функция

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

Файл `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## Файл конфигурации

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

Файл `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
