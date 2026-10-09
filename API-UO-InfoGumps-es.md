# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sin argumento, abre una lista de servidores activos; con un argumento: un inspector detallado del gump seleccionado.

## Sintaxis exacta

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

## Parámetros

- `gump` — Selector de ventana opcional. Integer o cadena numérica: primero busca una coincidencia exacta de GumpID/serial, luego el índice con 0. -1 es el gump seleccionado por este script y, si no está allí, es el último en la lista actual. Otros Integer negativos conservan 32-bit ID. Este es un selector, a diferencia del estricto GumpIndex en NumGump*.

## Devuelve

Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o de Boolean.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El inspector muestra serial/GumpID, posición, dimensiones, páginas, botones y su ButtonID, interruptores, campos de entrada y árbol de control. El texto se puede seleccionar y copiar.
- InfoGump sin argumentos utiliza la última ventana seleccionada. InfoGumps sin argumentos muestra la tabla de índice y ID de todas las ventanas. El argumento de ambos comandos abre un inspector detallado de una ventana.
- Al abrir el inspector detallado, la goma que se está examinando se selecciona para SendGumpSelect(buttonId). Si no hay ventana, se muestra un mensaje; esto no devuelve Boolean.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. InfoGumps

Sin argumento, abre una lista de servidores activos; con un argumento: un inspector detallado del gump seleccionado.

Formularios registrados:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InfoGumps`.

#### 2. InfoGumps

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El inspector muestra serial/GumpID, posición, dimensiones, páginas, botones y su ButtonID, interruptores, campos de entrada y árbol de control. El texto se puede seleccionar y copiar.

Fragmento probado C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InfoGumps`.

#### 3. ShowGumpListInspector

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

InfoGump sin argumentos utiliza la última ventana seleccionada. InfoGumps sin argumentos muestra la tabla de índice y ID de todas las ventanas. El argumento de ambos comandos abre un inspector detallado de una ventana.

Fragmento probado C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ShowGumpListInspector`.

Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o de Boolean.


## Ejemplos

### inspector abierto

```vb
# inspector abierto
#
# Sin argumento, abre una lista de servidores activos; con argumento - inspector detallado
# goma seleccionada.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como una confirmación del servidor o
# Boolean.

SUB Main()
    # Sin argumentos: InfoGump muestra la ventana seleccionada/última, InfoGumps muestra la lista de ventanas.

    UO.InfoGumps()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos: InfoGump muestra la ventana seleccionada/última, InfoGumps muestra la lista de ventanas.

### Investigación específica ID

```vb
# Investigación específica ID
#
# Sin argumento, abre una lista de servidores activos; con argumento - inspector detallado
# goma seleccionada.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como una confirmación del servidor o
# Boolean.

SUB Main()
    # 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza por el último.
    # ventana.

    UO.InfoGumps(0x87654321)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza con la última ventana.

### Ver lista, luego ventana específica

```vb
# Ver lista, luego ventana específica
#
# Sin argumento, abre una lista de servidores activos; con argumento - inspector detallado
# goma seleccionada.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como una confirmación del servidor o
# Boolean.

SUB Main()
    # La primera llamada muestra la lista. Luego se lee GumpID de la primera ventana y se detalla
    # inspector; si ID es el mismo, se seleccionará la primera coincidencia.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La primera llamada muestra la lista. Luego se lee GumpID de la primera ventana y se abre el inspector detallado; si ID es el mismo, se seleccionará la primera coincidencia.

---

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
