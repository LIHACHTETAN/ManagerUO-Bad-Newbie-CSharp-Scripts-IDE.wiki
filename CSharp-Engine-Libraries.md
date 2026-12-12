[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# Бібліотеки рушія C#

[Простори імен C#](CSharp-Using-Index)

Сценарії виконуються на .NET 10. Набір доступних збірок залежить від процесу, який запустив компіляцію. В автономному клієнті, фоновому сеансі й офлайн-редакторі він може відрізнятися.

Для ігрових дій використовуйте публічний API `UO.*` у `ClassicUO.CSharp.dll`. В офлайн-редакторі можна перевірити синтаксис і типи. Ігрові дії потребують активного сеансу. `InjectionScript.dll` містить шар сумісності `InjectionScript.Runtime`.

- [Ігрові команди `UO`](Runtime-API-Alphabetical-Index)
- [Робота зі складаннями й NuGet](CSharp-Libraries-NuGet)

У сценаріях `.csx` рушій автоматично імпортує такі простори імен.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` відкриває імена зі збірок, до яких уже є посилання. Для додаткової DLL використовуйте `#r`, якщо її підтримує хост, або додайте посилання в `.csproj`. Для `System.Globalization` та `System.Text.RegularExpressions` зазвичай достатньо додати `using`.

## Приклад стандартної бібліотеки

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Виводить `123` у журналі сценарію.

## Внутрішні збірки постачання

Файли `cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll` та `ClassicUO.Utility.dll` належать клієнту й рушію. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll` та `ClassicUO.SessionTools.dll` обслуговують Manager, фоновий сеанс і редактор. Їхні внутрішні типи можуть змінюватися між збірками.

## Документація бібліотек

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
