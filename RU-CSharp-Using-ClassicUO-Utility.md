[Українська](CSharp-Using-ClassicUO-Utility) · [Русский](RU-CSharp-Using-ClassicUO-Utility) · [English](EN-CSharp-Using-ClassicUO-Utility) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility) · [Français](FR-CSharp-Using-ClassicUO-Utility) · [Italiano](IT-CSharp-Using-ClassicUO-Utility) · [Español](ES-CSharp-Using-ClassicUO-Utility) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility) · [日本語](JA-CSharp-Using-ClassicUO-Utility) · [한국어](KO-CSharp-Using-ClassicUO-Utility)

# `using ClassicUO.Utility;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Общие средства для версий клиента, цветов, текста, математики и памяти.

Основной тип `ClientVersion`.

## Когда использовать

Проверка идентификаторов протокольной версии при анализе ресурсов клиента.

## Подключение в движке

- Явная директива `using ClassicUO.Utility;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
