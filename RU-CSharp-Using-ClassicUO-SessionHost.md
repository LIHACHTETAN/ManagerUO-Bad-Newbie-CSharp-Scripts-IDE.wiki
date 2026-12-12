[Українська](CSharp-Using-ClassicUO-SessionHost) · [Русский](RU-CSharp-Using-ClassicUO-SessionHost) · [English](EN-CSharp-Using-ClassicUO-SessionHost) · [Deutsch](DE-CSharp-Using-ClassicUO-SessionHost) · [Français](FR-CSharp-Using-ClassicUO-SessionHost) · [Italiano](IT-CSharp-Using-ClassicUO-SessionHost) · [Español](ES-CSharp-Using-ClassicUO-SessionHost) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-SessionHost) · [日本語](JA-CSharp-Using-ClassicUO-SessionHost) · [한국어](KO-CSharp-Using-ClassicUO-SessionHost)

# `using ClassicUO.SessionHost;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Открытые типы фонового хоста сеанса и его инструментов.

Основной тип `SessionTools`.

## Когда использовать

Определение сборки служебного инструмента для профиля, где доступен SessionHost.

## Подключение в движке

- Явная директива `using ClassicUO.SessionHost;`
- Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.SessionHost.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
