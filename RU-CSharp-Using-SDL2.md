[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Нативный интерфейс SDL 2 для графики и ввода.

Основной тип `SDL`.

## Когда использовать

Сверяйте тип `SDL` из сборки SDL 2, когда тест графического клиента должен подтвердить, какой нативный провайдер обслуживает окно и ввод.

## Подключение в движке

- Явная директива `using SDL2;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

## Короткий пример · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
