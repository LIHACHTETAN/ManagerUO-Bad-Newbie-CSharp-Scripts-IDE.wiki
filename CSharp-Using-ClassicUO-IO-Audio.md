[Українська](CSharp-Using-ClassicUO-IO-Audio) · [Русский](RU-CSharp-Using-ClassicUO-IO-Audio) · [English](EN-CSharp-Using-ClassicUO-IO-Audio) · [Deutsch](DE-CSharp-Using-ClassicUO-IO-Audio) · [Français](FR-CSharp-Using-ClassicUO-IO-Audio) · [Italiano](IT-CSharp-Using-ClassicUO-IO-Audio) · [Español](ES-CSharp-Using-ClassicUO-IO-Audio) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO-Audio) · [日本語](JA-CSharp-Using-ClassicUO-IO-Audio) · [한국어](KO-CSharp-Using-ClassicUO-IO-Audio)

# `using ClassicUO.IO.Audio;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Типи звуку й музики, які читає звуковий шар клієнта.

Основний тип `UOSound`.

## Коли використовувати

Перевірка того, чи належить запис реєстру ресурсів до звукового ефекту.

## Підключення в рушії

- Явна директива `using ClassicUO.IO.Audio;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.IO.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
