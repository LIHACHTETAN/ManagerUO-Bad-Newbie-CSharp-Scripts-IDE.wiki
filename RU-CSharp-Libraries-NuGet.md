[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# Библиотеки, проекты и NuGet

[Библиотеки движка C#](RU-CSharp-Engine-Libraries)

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Библиотека `.dll` содержит скомпилированные типы. Обычный `.csproj` может ссылаться на другой проект, локальную библиотеку или NuGet-пакет. `using` подключает имена, но не добавляет отсутствующую сборку; зависимость должна быть доступна компилятору и при запуске.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(System.Math.Abs(-3));
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```xml
<ItemGroup>
  <ProjectReference Include="../Shared/Shared.csproj" />
  <Reference Include="LocalLibrary">
    <HintPath>lib/LocalLibrary.dll</HintPath>
  </Reference>
</ItemGroup>
```

В стандартном проекте NuGet-зависимость объявляется как `PackageReference` с выбранной версией. `dotnet restore` восстанавливает пакеты, `dotnet build` компилирует проект. Для работы с `.csproj` нужен SDK; обычный runtime и SDK решают разные задачи.

Для сценария `.csx` существуют директивы `#r` для ссылки на сборку и `#load` для исходного сценария, если они настроены хостом. Способ подключения игрового API и входная точка пользовательского проекта описываются отдельно в шаблонах IDE. Не создавайте второй независимый объект игровой сессии внутри библиотеки.

Официальная документация: [Библиотеки, проекты и NuGet — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
