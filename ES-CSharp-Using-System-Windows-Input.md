[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Define un contrato de comandos que se usa habitualmente en los enlaces de la interfaz de usuario.

Tipo representativo `ICommand`.

## Cuándo usarlo

Enlaza `ICommand` a un botón en una interfaz compatible si `CanExecute` debe decidir cuándo está disponible.

## Disponibilidad en el motor

- Directiva explícita `using System.Windows.Input;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`

## Ejemplo breve · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## Temas relacionados

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
