[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сигналы Windows и воспроизведение WAV.

Основной тип `SoundPlayer`.

## Когда использовать

Установите `SoundPlayer.SoundLocation`, когда Windows-приложению нужен короткий WAV-сигнал, а воспроизведение должно запускаться отдельным явным действием.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Media;`
- Сборки `System.Windows.Extensions.dll`
- Сборка перенаправляет типы в другую DLL `System.Windows.Extensions.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## См. также

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
