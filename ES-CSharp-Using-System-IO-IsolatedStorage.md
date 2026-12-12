[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Organiza el almacenamiento de las aplicaciones según los ámbitos de aislamiento.

Tipo representativo `IsolatedStorageFile`.

## Cuándo usarlo

Usa `IsolatedStorageScope` en código de compatibilidad que mantiene un almacén de archivos separado por usuario o ensamblado.

## Disponibilidad en el motor

- Directiva explícita `using System.IO.IsolatedStorage;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.IsolatedStorage.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.IsolatedStorage.dll`

## Ejemplo breve · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## Temas relacionados

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
