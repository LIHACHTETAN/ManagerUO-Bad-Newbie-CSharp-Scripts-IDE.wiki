[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-info)

## Firmas C#

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x = null, object? y = null);
string UO.Info(object? type, object? x, object? y, object? z);
```

## Comportamiento y resultado

El origen determina la presentación: los comandos del chat gráfico abren una tabla con campos, valores, Ctrl+C y desplazamiento. Los scripts C# reciben texto sin ventanas ni cursor de objetivo, aunque el juego esté abierto. Solo se muestran datos conocidos por el cliente.

Info e InfoTile sin argumentos activan un objetivo en el chat gráfico. En un script Info() lee el último objeto objetivo o el jugador; InfoTile() el suelo bajo el jugador. serial, type y coordenadas permiten seleccionar un elemento concreto. El tercer argumento de InfoTile(x,y,map) es el mapa.

## Parámetros

- `serial` — Serial del objeto o alias guardado.
- `type` — ID gráfico; -1 admite cualquier tipo en esa posición.
- `x` — Coordenada X del mundo.
- `y` — Coordenada Y del mundo.
- `z` — Altura Z; la forma corta utiliza 0.

`UO.Info(type: 0x0EED)` lee el objeto cargado más cercano de ese tipo sin cursor de objetivo. Para un objeto contenido, se usa la distancia de su propietario raíz; serial resuelve los empates. El comando no carga objetos desconocidos del servidor. `UO.Info(serial)` sigue indicando serial, no type. Proporciona `x` e `y` juntos; una sola coordenada devuelve una explicación sin abrir el cursor. La forma de chat `#info type 0x0EED` usa la misma búsqueda del objeto más cercano.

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
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
<!-- INFO-TYPE-LOOKUP -->

```csharp
ushort goldType = 0x0EED;
string report = UO.Info(type: goldType);
UO.Print(report);
```

```csharp
int playerX = UO.GetX();
int playerY = UO.GetY();
int playerZ = UO.GetZ();
string report = UO.Info(type: 0x0EED, x: playerX, y: playerY, z: playerZ);
UO.Print(report);
```
