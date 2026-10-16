[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

## Firmas C#

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

## Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

Info inspecciona objetos o personajes; InfoTile terreno y estáticos; InfoGump una ventana del servidor; InfoGumps todas las ventanas activas. Sin argumentos Info e InfoTile solicitan un objetivo gráfico. Sin ventana indique serial o coordenadas; el texto sin argumentos es la solicitud de objetivo.

## Parámetros

- `serial` — Serial del objeto o alias guardado.
- `type` — ID gráfico; -1 admite cualquier tipo en esa posición.
- `x` — Coordenada X del mundo.
- `y` — Coordenada Y del mundo.
- `z` — Altura Z; la forma corta utiliza 0.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

## Comandos del chat

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

## Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

## Llamadas internas

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
