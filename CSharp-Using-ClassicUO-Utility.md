[Українська](CSharp-Using-ClassicUO-Utility) · [Русский](RU-CSharp-Using-ClassicUO-Utility) · [English](EN-CSharp-Using-ClassicUO-Utility) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility) · [Français](FR-CSharp-Using-ClassicUO-Utility) · [Italiano](IT-CSharp-Using-ClassicUO-Utility) · [Español](ES-CSharp-Using-ClassicUO-Utility) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility) · [日本語](JA-CSharp-Using-ClassicUO-Utility) · [한국어](KO-CSharp-Using-ClassicUO-Utility)

# `using ClassicUO.Utility;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Спільні засоби для версій клієнта, кольорів, тексту, математики й пам’яті.

Основний тип `ClientVersion`.

## Коли використовувати

Перевірка ідентифікаторів протокольної версії під час аналізу ресурсів клієнта.

## Підключення в рушії

- Явна директива `using ClassicUO.Utility;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
