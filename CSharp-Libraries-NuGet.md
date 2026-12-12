[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# Бібліотеки, проекти та NuGet

[Бібліотеки рушія C#](CSharp-Engine-Libraries)

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Бібліотека `.dll` містить складені типи. Звичайний `.csproj` може посилатися на інший проект, локальну бібліотеку або NuGet-пакет. `using` підключає імена, але не додає відсутнє складання; залежність має бути доступна компілятору і під час запуску.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

У стандартному проекті NuGet-залежність оголошується як `PackageReference` з обраною версією. `dotnet restore` відновлює пакети, `dotnet build` компілює проект. Для роботи з `.csproj` потрібен SDK; звичайний runtime і SDK вирішують різні завдання.

Для сценарію `.csx` існують директиви `#r` для посилання на складання і `#load` для вихідного сценарію, якщо вони налаштовані хостом. Спосіб підключення ігрового API та вхідна точка проекту користувача описуються окремо в шаблонах IDE. Не створюйте другий незалежний об'єкт ігрової сесії всередині бібліотеки.

Офіційна документація: [Бібліотеки, проекти та NuGet — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
