# UO.NumGumpTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece el texto del campo de entrada en el servidor agrupado por índice.

## Sintaxis exacta

```text
UO.NumGumpTextEntry(GumpIndex:Any, TextEntryID:Any, Value:Any) -> Integer
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.
- `TextEntryID` — Integer es el ID exacto del elemento de la descripción del gump. Este no es el número de serie del elemento; el ID que falta no se reemplaza con un índice.
- `Value` — String - texto nuevo. Una cadena vacía borra el campo; Se conservan las restricciones de longitud/caracteres en el campo mismo.

## Devuelve

Integer (Boolean) — 1, si se encuentra el elemento requerido y su valor final coincide con el especificado; 0 si el índice no es válido, no hay ID/tipo de elemento, o si el campo no aceptó un valor exacto. Restablecer un valor ya establecido también es exitoso.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Cambia el estado local. Los campos y los botones de opción marcados se envían seguidos de la respuesta del botón.
- Al seleccionar un botón de opción se anula la selección del botón de opción adyacente del mismo grupo; Las casillas de verificación habituales son independientes.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Establece el texto del campo de entrada en el servidor agrupado por índice.

Formularios registrados:
```text
UO.NumGumpTextEntry(GumpIndex:Any, TextEntryID:Any, Value:Any) -> Integer
```

Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.

Fragmento probado C#:
```csharp
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Cambia el estado local. Los campos y los botones de opción marcados se envían seguidos de la respuesta del botón.

Fragmento probado C#:
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Al seleccionar un botón de opción se anula la selección del botón de opción adyacente del mismo grupo; Las casillas de verificación habituales son independientes.

Fragmento probado C#:
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TrySetGumpValue`.

Integer (Boolean) — 1, si se encuentra el elemento requerido y su valor final coincide con el especificado; 0 si el índice no es válido, no hay ID/tipo de elemento, o si el campo no aceptó un valor exacto. Restablecer un valor ya establecido también es exitoso.


## Ejemplos

### Establezca el valor y verifique el resultado.

```vb
# Establezca el valor y verifique el resultado.
#
# Establece el texto del campo de entrada en el servidor agrupado por índice.
#
# Integer (Boolean) — 1, si se encuentra el elemento requerido y su valor final coincide
# dado; 0 si el índice no es válido, no hay ID/tipo de elemento, o si el campo no es
# Tomó el valor exacto. Restablecer un valor ya establecido también es exitoso.

SUB Main()
    # 0 — índice de ventana; 33 - exacto TextEntryID; '500' - nuevo valor. Reemplace 33 ID de su
    # Gampa.

    VAR ok = UO.NumGumpTextEntry(0, 33, '500')
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 — índice de ventana; 33 - exacto TextEntryID; '500' - nuevo valor. Reemplace 33 con ID de su gump.

### Borrar valor

```vb
# Borrar valor
#
# Establece el texto del campo de entrada en el servidor agrupado por índice.
#
# Integer (Boolean) — 1, si se encuentra el elemento requerido y su valor final coincide
# dado; 0 si el índice no es válido, no hay ID/tipo de elemento, o si el campo no es
# Tomó el valor exacto. Restablecer un valor ya establecido también es exitoso.

SUB Main()
    # '' borra el campo o lo desmarca. Se devuelve el éxito del cambio, no el nuevo valor del campo.

    VAR ok = UO.NumGumpTextEntry(0, 33, '')
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- '' borra el campo o lo desmarca. Se devuelve el éxito del cambio, no el nuevo valor del campo.

### Complete antes de responder

```vb
# Complete antes de responder
#
# Establece el texto del campo de entrada en el servidor agrupado por índice.
#
# Integer (Boolean) — 1, si se encuentra el elemento requerido y su valor final coincide
# dado; 0 si el índice no es válido, no hay ID/tipo de elemento, o si el campo no es
# Tomó el valor exacto. Restablecer un valor ya establecido también es exitoso.

SUB Main()
    # 100 - ejemplo de confirmación del servidor ButtonID; Necesita ser reemplazado ID de su ventana. 0 en
    # SendGumpSelect(0,100) — índice de ventana.
    # La respuesta puede cerrar el gump y cambiar los índices. sent significa envío local, no
    # el resultado de la operación confirmado por el servidor.

    IF UO.NumGumpTextEntry(0, 33, '500') THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 100 - ejemplo de confirmación del servidor ButtonID; Necesita ser reemplazado ID de su ventana. 0 a SendGumpSelect(0,100) - índice de ventana.
- La respuesta puede cerrar el gump y cambiar los índices. sent significa envío local, resultado de la operación no confirmado por el servidor.

---

[ru](API-UO-NumGumpTextEntry) · [en](API-UO-NumGumpTextEntry-en) · [uk](API-UO-NumGumpTextEntry-uk) · [de](API-UO-NumGumpTextEntry-de) · [fr](API-UO-NumGumpTextEntry-fr) · [it](API-UO-NumGumpTextEntry-it) · [es](API-UO-NumGumpTextEntry-es) · [zh-tw](API-UO-NumGumpTextEntry-zh-tw) · [ja](API-UO-NumGumpTextEntry-ja) · [ko](API-UO-NumGumpTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
