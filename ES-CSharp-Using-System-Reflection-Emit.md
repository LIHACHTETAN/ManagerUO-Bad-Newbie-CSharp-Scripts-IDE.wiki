[Українська](CSharp-Using-System-Reflection-Emit) · [Русский](RU-CSharp-Using-System-Reflection-Emit) · [English](EN-CSharp-Using-System-Reflection-Emit) · [Deutsch](DE-CSharp-Using-System-Reflection-Emit) · [Français](FR-CSharp-Using-System-Reflection-Emit) · [Italiano](IT-CSharp-Using-System-Reflection-Emit) · [Español](ES-CSharp-Using-System-Reflection-Emit) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Emit) · [日本語](JA-CSharp-Using-System-Reflection-Emit) · [한국어](KO-CSharp-Using-System-Reflection-Emit)

# `using System.Reflection.Emit;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Crea métodos en tiempo de ejecución y emite IL para el código generado.

Tipo representativo `DynamicMethod`.

## Cuándo usarlo

En un entorno compatible con código dinámico, crea con `DynamicMethod` un pequeño delegado desde IL para llamadas repetidas.

## Disponibilidad en el motor

- Directiva explícita `using System.Reflection.Emit;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

## Ejemplo breve · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

## Temas relacionados

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
