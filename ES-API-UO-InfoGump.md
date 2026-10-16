[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

## Firmas C#

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

## Comportamiento y resultado

Las consultas Info devuelven datos al script y, con la ventana del juego conectada, abren además una tabla con campos y valores separados, divisores, selección, Ctrl+C y desplazamiento. Sin renderizador no crean controles gráficos. Solo se muestran datos disponibles en el cliente.

InfoGump() e InfoGump last / Info Gump Last Gump leen la última ventana activa del servidor. Un ID selecciona una ventana concreta. El inspector no reemplaza al último gump del servidor. InfoGumps devuelve la lista y la muestra cuando hay renderizador.

## Parámetros

- `gump` — ID o índice de ventana del servidor; -1 elige la última activa.

Configure el prefijo en C# Scripts IDE; # es un ejemplo. Separe parámetros con espacios y use comillas para un solo texto. id significa serial, type significa graphic. xy x y [z] elige el primer objeto cargado en el punto; type solo el primer resultado. El tercer argumento de InfoTile(x,y,map) es el mapa, no Z.

## Comandos del chat

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

## Ejemplos C# completos

Cada bloque es un .csx completo. Sustituya serials, tipos y coordenadas de ejemplo. El orden y los argumentos C# con nombre siguen la firma.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

## Llamadas internas

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
