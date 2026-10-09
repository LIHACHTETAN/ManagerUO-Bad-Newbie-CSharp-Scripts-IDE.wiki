# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o el último elemento de la lista actual.

## Sintaxis exacta

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## Parámetros

- `identifier` — String no distingue entre mayúsculas y minúsculas. Todos los valores admitidos y tipos de resultados se enumeran en la sección Devoluciones. El nombre desconocido devuelve una cadena vacía.
- `key` — Opcional Integer, predeterminado -1. Índice con 0 para button/text/object/command; Este no es el control ID. Un índice negativo y salirse de los límites da 0 para button o una cadena vacía para los campos de texto. El resto de identifier no utilizan el key.

## Devuelve

El tipo de resultado depende de identifier. Integer: buttonlen — número de botones normales; button - ButtonID según el índice key; textlen — número de elementos de texto disponibles; injid - índice de la ventana actual; replyed - 0 (el historial de respuestas no se almacena); inclient — 1 para una ventana activa encontrada, 0 si está ausente; objectcount: número de controles activos, incluidos los anidados. String: serial y gumpid - hex-cadenas 0xXXXXXXXX; text — texto del elemento en el índice key; object — nombre del tipo de control; command - descripción del control (tipo, page, ID, coordenadas, dimensiones y campos admitidos). Si no hay ventana, el valor numérico identifier da 0, cadena: una cadena vacía. injid=0 también es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. Este no es Array ni Pascal TGumpInfo.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- SelectGump/InfoGump especifica la ventana seleccionada solo en el runtime actual. Si la ventana seleccionada está cerrada, se utiliza el último elemento de la lista actual, que no es necesariamente el elemento más reciente en el tiempo.
- textlen/text se refieren a los controles de texto disponibles, no al grupo de cadenas original del paquete del servidor. object/command se refieren al árbol completo de controles en vivo. Los índices de diferentes listas no se pueden mezclar.
- Cada llamada lee el estado actual por separado. Para serial, GumpID y listas coincidentes, utilice GetGumpInfo.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. LastGump

Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o el último elemento de la lista actual.

Formularios registrados:
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `LastGump`.

#### 2. LastGump

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

SelectGump/InfoGump establece la ventana seleccionada solo en el runtime actual. Si la ventana seleccionada está cerrada, se utiliza el último elemento de la lista actual, que no es necesariamente el elemento más reciente en el tiempo.

Fragmento probado C#:
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `LastGump`.

#### 3. GetGumpValue

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

textlen/text se refieren a los controles de texto disponibles, no al grupo de cadenas original del paquete del servidor. object/command se refieren al árbol completo de controles en vivo. Los índices de diferentes listas no se pueden mezclar.

Fragmento probado C#:
```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpValue`.

El tipo de resultado depende de identifier. Integer: buttonlen — número de botones normales; button - ButtonID según el índice key; textlen — número de elementos de texto disponibles; injid - índice de la ventana actual; replyed - 0 (el historial de respuestas no se almacena); inclient — 1 para una ventana activa encontrada, 0 si está ausente; objectcount: número de controles activos, incluidos los anidados. String: serial y gumpid - hex-cadenas 0xXXXXXXXX; text — texto del elemento en el índice key; object — nombre del tipo de control; command - descripción del control (tipo, page, ID, coordenadas, dimensiones y campos admitidos). Si no hay ventana, el valor numérico identifier da 0, cadena: una cadena vacía. injid=0 también es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. Este no es Array ni Pascal TGumpInfo.


## Ejemplos

### Leer ID de la ventana seleccionada.

```vb
# Leer ID de la ventana seleccionada.
#
# Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o
# el último elemento de la lista actual.
#
# El tipo de resultado depende de identifier. Integer: buttonlen — número de botones normales; button—
# ButtonID por índice key; textlen — número de elementos de texto disponibles; injid - índice actual
# ventanas; replyed - 0 (el historial de respuestas no se almacena); inclient - 1 para ventana activa encontrada, 0
# en ausencia; objectcount: número de controles activos, incluidos los anidados. String: serial y
# gumpid - hex-cadenas 0xXXXXXXXX; text — texto del elemento en el índice key; object - nombre del tipo
# controlar; command - descripción del control (tipo, page, ID, coordenadas, dimensiones y soportes
# campos). Si no hay ventana, el valor numérico identifier da 0, cadena: una cadena vacía. injid=0
# También es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. esto no es
# Array y no Pascal TGumpInfo.

SUB Main()
    # gumpid y serial devuelven filas ya formateadas en hex; No se necesita Hex adicional. vacio
    # Las líneas significan que no hay ventana al leer.

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- gumpid y serial devuelven filas ya formateadas en hex; No se necesita Hex adicional. Las líneas vacías significan que no hay ventana al leer.

### Lista ButtonID

```vb
# Lista ButtonID
#
# Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o
# el último elemento de la lista actual.
#
# El tipo de resultado depende de identifier. Integer: buttonlen — número de botones normales; button—
# ButtonID por índice key; textlen — número de elementos de texto disponibles; injid - índice actual
# ventanas; replyed - 0 (el historial de respuestas no se almacena); inclient - 1 para ventana activa encontrada, 0
# en ausencia; objectcount: número de controles activos, incluidos los anidados. String: serial y
# gumpid - hex-cadenas 0xXXXXXXXX; text — texto del elemento en el índice key; object - nombre del tipo
# controlar; command - descripción del control (tipo, page, ID, coordenadas, dimensiones y soportes
# campos). Si no hay ventana, el valor numérico identifier da 0, cadena: una cadena vacía. injid=0
# También es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. esto no es
# Array y no Pascal TGumpInfo.

SUB Main()
    # buttonlen — número de botones; i es el índice de la fila de 0 a count-1. button - ID para la respuesta, no
    # gráficos y no un índice. Al cambiar de ventana, vuelva a leer la lista.

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- buttonlen — número de botones; i es el índice de la fila de 0 a count-1. button - ID para la respuesta, no gráficos ni índice. Al cambiar de ventana, vuelva a leer la lista.

### Leer texto después de la selección

```vb
# Leer texto después de la selección
#
# Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o
# el último elemento de la lista actual.
#
# El tipo de resultado depende de identifier. Integer: buttonlen — número de botones normales; button—
# ButtonID por índice key; textlen — número de elementos de texto disponibles; injid - índice actual
# ventanas; replyed - 0 (el historial de respuestas no se almacena); inclient - 1 para ventana activa encontrada, 0
# en ausencia; objectcount: número de controles activos, incluidos los anidados. String: serial y
# gumpid - hex-cadenas 0xXXXXXXXX; text — texto del elemento en el índice key; object - nombre del tipo
# controlar; command - descripción del control (tipo, page, ID, coordenadas, dimensiones y soportes
# campos). Si no hay ventana, el valor numérico identifier da 0, cadena: una cadena vacía. injid=0
# También es un primer índice válido: 0 por sí solo no prueba la ausencia de una ventana. esto no es
# Array y no Pascal TGumpInfo.

SUB Main()
    # 0x12345678: ejemplo GumpID/serial, reemplace ID con la forma deseada. text con key=0 lee primero
    # control de texto accesible; esta es una lista diferente a la de button.
    # SelectGump informa la ausencia de la ventana especificada, pero no bloquea la lectura posterior: cuando
    # Si es necesario, verifique por separado el gumpid devuelto.

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x12345678: ejemplo GumpID/serial, reemplace ID con la forma deseada. text con key=0 lee el primer control de texto disponible; esta es una lista diferente a la de button.
- SelectGump informa la ausencia de la ventana especificada, pero no bloquea la lectura posterior: si es necesario, verifique el gumpid devuelto por separado.

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
