[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# Ejemplos de scripts C#

Todos los ejemplos se guardan como `.csx`. Utilizan datos del juego de la sesión actual.

## mensaje local

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Varias comprobaciones de coordenadas.

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Colecciones y cálculos.

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Lanzar argumentos

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

La sonda automática C# verifica la sintaxis, asíncrono, las llamadas UO y la división de argumentos. La respuesta real del servidor se verifica por separado.
