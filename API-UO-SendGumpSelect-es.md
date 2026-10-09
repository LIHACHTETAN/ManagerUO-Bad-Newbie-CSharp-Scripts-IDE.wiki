# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía ButtonID para el servidor seleccionado.

## Sintaxis exacta

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## Parámetros

- `triggerId` — Integer o cadena numérica - servidor ButtonID. 0 generalmente significa cierre/fallo, pero la acción exacta la determina el servidor. No se requiere un ButtonID visible en el árbol.
- `gumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar. Se utiliza únicamente en forma de dos argumentos (gumpIndex, triggerId).
- `serial` — En formas de argumentos 3/4: 32 numérico de bits serial. 0 o -1 desactiva el filtro serial; los números restantes, incluidos los negativos con el bit más significativo, se comparan exactamente.
- `gumpId` — En formas de argumentos 3/4: 32 numérico de bits GumpID. 0 o -1 desactiva el filtro GumpID. Se permiten cadenas Hex; Los nombres AddObject no están permitidos aquí.
- `timeout` — Cuarto argumento opcional, Integer milisegundos para esperar un par ID coincidente. De forma predeterminada, 0 es un intento inmediato; negativo se limita a 0. Intervalo de repetición de prueba 20 ms.

## Devuelve

Integer - 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana antes de que expire el tiempo de espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Un argumento selecciona el gump previamente seleccionado por este script; si está cerrado/no seleccionado, el último elemento de la lista actual. Dos argumentos especifican un índice estricto. Tres/cuatro: un par de ID con filtros.
- La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SendGumpSelect

Envía ButtonID para el servidor seleccionado.

Formularios registrados:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SendGumpSelect`.

#### 2. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Un argumento selecciona el gump previamente seleccionado por este script; si está cerrado/no seleccionado, el último elemento de la lista actual. Dos argumentos especifican un índice estricto. Tres/cuatro: un par de ID con filtros.

Fragmento probado C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SendGumpSelect`.

#### 3. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SendGumpSelect`.

#### 4. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SendGumpSelect`.

#### 5. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SendGumpSelect`.

#### 6. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SendGumpSelect`.

#### 7. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SendGumpSelect`.

#### 8. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SendGumpSelect`.

#### 9. SendGumpSelect

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La selección y la llamada de una respuesta se producen en una solicitud de hilo del juego. La espera se cancela deteniendo el procedimiento. No confunda una respuesta directa del servidor con un cambio de página: el botón SwitchPage requiere NumGumpButton.

Fragmento probado C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SendGumpSelect`.

Integer - 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana antes de que expire el tiempo de espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.


## Ejemplos

### Responder a la ventana seleccionada

```vb
# Responder a la ventana seleccionada
#
# Envía ButtonID para el servidor seleccionado.
#
# Integer - 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana
# antes de que expire la espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

SUB Main()
    # SelectGump selecciona tipo/serial 0x12345678 o reporta ausencia; 100 - ButtonID.
    # Si ya no hay una ventana seleccionada, el formulario de un argumento utiliza la última ventana disponible. Para
    # Para una identidad estricta, utilice el formulario con dos ID.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- SelectGump selecciona tipo/serial 0x12345678 o reporta ausencia; 100 - ButtonID.
- Si ya no hay una ventana seleccionada, el formulario de un argumento utiliza la última ventana disponible. Para una identidad estricta, utilice un formulario con dos ID.

### Responder al primer elemento de la lista

```vb
# Responder al primer elemento de la lista
#
# Envía ButtonID para el servidor seleccionado.
#
# Integer - 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana
# antes de que expire la espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

SUB Main()
    # 0 - índice, 100 - ButtonID. Esto no es serial=0 ni GumpID=100.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 - índice, 100 - ButtonID. Esto no es serial=0 ni GumpID=100.

### Responder específicamente a la ventana de la foto.

```vb
# Responder específicamente a la ventana de la foto.
#
# Envía ButtonID para el servidor seleccionado.
#
# Integer - 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana
# antes de que expire la espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. Cambiar el índice no redirigirá la respuesta
    # a otro tipo/propietario.
    # Serial/GumpID con valores 0/-1 son filtros sin restricción; los pares idénticos no lo son
    # distinguir entre instancias reabiertas.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. Cambiar el índice no redirigirá la respuesta a un tipo/propietario diferente.
- Serial/GumpID con valores 0/-1 son filtros sin restricción; los pares idénticos no distinguen las instancias reabiertas.

### Esperar un tipo específico

```vb
# Esperar un tipo específico
#
# Envía ButtonID para el servidor seleccionado.
#
# Integer - 1, si se encuentra un servidor activo y se llama a la respuesta; 0 si no se encuentra la ventana
# antes de que expire la espera. No devuelve el ID seleccionado y no espera a que el servidor confirme el resultado.

SUB Main()
    # 0 desactiva el filtro serial; 0x87654321 — ID exacto con el bit más significativo; 100 - botón; 2000—
    # espera máxima en ms. No utilizado como wildcard incondicional.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 desactiva el filtro serial; 0x87654321 - ID exacto con el bit más significativo; 100 - botón; 2000: espera máxima en ms. No utilizado como wildcard incondicional.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
