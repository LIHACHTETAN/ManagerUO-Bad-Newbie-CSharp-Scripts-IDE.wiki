[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Нативный интерфейс SDL 3 для графики и ввода.

Основной тип `SDL`.

## Когда использовать

Сверяйте тип `SDL` из сборки SDL 3, когда проверяете конфигурацию клиента для провайдера SDL 3 и совместимость нативной библиотеки.

## Подключение в движке

- Явная директива `using SDL3;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

## Короткий пример · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
