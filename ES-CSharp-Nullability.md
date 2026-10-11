[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, tipos anulables y comprobaciones

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

`T?` para un tipo de valor no permite ningún valor, por ejemplo `int?`. Las anotaciones que aceptan valores NULL en tipos de referencia ayudan al compilador a encontrar referencias potenciales a `null`; no agregan verificación automática del tiempo de ejecución. `?.` realiza acceso condicional, `??` especifica reemplazo, `??=` asigna bajo `null`.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Resultado:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

El operador `!` suprime la advertencia de análisis null, pero no evita la excepción. Para un tipo de valor que acepta valores NULL, marque `HasValue`, utilice un comodín o `GetValueOrDefault`. Un objeto perdido y un cero numérico son estados diferentes.

Documentación oficial: [null, tipos y comprobaciones que aceptan valores NULL - Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

