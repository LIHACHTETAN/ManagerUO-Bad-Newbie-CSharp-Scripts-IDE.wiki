# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Abre un inspector de texto detallado del servidor gump.

## Sintaxis exacta

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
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

#### 1. InfoGump

Abre un inspector de texto detallado del servidor gump.

Formularios registrados:
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InfoGump`.

#### 2. InfoGump

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El inspector muestra serial/GumpID, posición, dimensiones, páginas, botones y su ButtonID, interruptores, campos de entrada y árbol de control. El texto se puede seleccionar y copiar.

Fragmento probado C#:
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `InfoGump`.

#### 3. ShowGumpInspector

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

InfoGump sin argumentos utiliza la última ventana seleccionada. InfoGumps sin argumentos muestra la tabla de índice y ID de todas las ventanas. El argumento de ambos comandos abre un inspector detallado de una ventana.

Fragmento probado C#:
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ShowGumpInspector`.

Unit: no devuelve nada. El resultado no puede interpretarse como confirmación del servidor o de Boolean.


## Ejemplos

### inspector abierto

```vb
# inspector abierto
#
# Abre un inspector de texto detallado del servidor gump.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como una confirmación del servidor o
# Boolean.

SUB Main()
    # Sin argumentos: InfoGump muestra la ventana seleccionada/última, InfoGumps muestra la lista de ventanas.

    UO.InfoGump()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos: InfoGump muestra la ventana seleccionada/última, InfoGumps muestra la lista de ventanas.

### Investigación específica ID

```vb
# Investigación específica ID
#
# Abre un inspector de texto detallado del servidor gump.
#
# Unit: no devuelve nada. El resultado no puede interpretarse como una confirmación del servidor o
# Boolean.

SUB Main()
    # 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza por el último.
    # ventana.

    UO.InfoGump(0x87654321)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza con la última ventana.

### Ver lista, luego ventana específica

```vb
# Ver lista, luego ventana específica
#
# Abre un inspector de texto detallado del servidor gump.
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

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
