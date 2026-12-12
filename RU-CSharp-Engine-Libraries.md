[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# Библиотеки движка C#

[Пространства имён C#](RU-CSharp-Using-Index)

Сценарии выполняются на .NET 10. Список доступных сборок зависит от процесса, который запустил компиляцию. В автономном клиенте, фоновом сеансе и офлайн-редакторе он может отличаться.

Для игровых действий используйте публичный API `UO.*` из `ClassicUO.CSharp.dll`. В офлайн-редакторе можно проверить синтаксис и типы. Игровые действия требуют активного сеанса. `InjectionScript.dll` содержит слой совместимости `InjectionScript.Runtime`.

- [Игровые команды `UO`](RU-Runtime-API-Alphabetical-Index)
- [Подключение сборок и NuGet](RU-CSharp-Libraries-NuGet)

В сценариях `.csx` движок автоматически импортирует следующие пространства имён.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` открывает имена из сборок, на которые уже есть ссылки. Для дополнительной DLL используйте `#r`, если его поддерживает хост, или добавьте ссылку в `.csproj`. Для `System.Globalization` и `System.Text.RegularExpressions` обычно достаточно добавить `using`.

## Пример стандартной библиотеки

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Выводит `123` в журнале сценария.

## Внутренние сборки поставки

Файлы `cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll` и `ClassicUO.Utility.dll` относятся к клиенту и движку. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll` и `ClassicUO.SessionTools.dll` обслуживают Manager, фоновый сеанс и редактор. Их внутренние типы могут меняться между сборками.

## Документация библиотек

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
