[Українська](CSharp-Using-ClassicUO-Network-Socket) · [Русский](RU-CSharp-Using-ClassicUO-Network-Socket) · [English](EN-CSharp-Using-ClassicUO-Network-Socket) · [Deutsch](DE-CSharp-Using-ClassicUO-Network-Socket) · [Français](FR-CSharp-Using-ClassicUO-Network-Socket) · [Italiano](IT-CSharp-Using-ClassicUO-Network-Socket) · [Español](ES-CSharp-Using-ClassicUO-Network-Socket) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Network-Socket) · [日本語](JA-CSharp-Using-ClassicUO-Network-Socket) · [한국어](KO-CSharp-Using-ClassicUO-Network-Socket)

# `using ClassicUO.Network.Socket;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типы выбора транспорта сетевого слоя клиента.

Основной тип `SocketWrapperType`.

## Когда использовать

Чтение названий транспортов в диагностике через перечисление.

## Подключение в движке

- Явная директива `using ClassicUO.Network.Socket;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
