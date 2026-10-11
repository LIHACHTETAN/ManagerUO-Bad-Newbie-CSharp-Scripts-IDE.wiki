[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# Підключення .csx вихідників

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Скриптова директива завантажує інший .csx файл. Для звичайного проєкту використовуйте Compile або ProjectReference.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.csx)

Збережіть цей приклад окремо як `Example.csx`. Запускайте його незалежно від інших прикладів на сторінці.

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

## Окрема допоміжна функція

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

Файл `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## Файл конфігурації

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

Файл `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
