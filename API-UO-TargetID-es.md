# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el ID del cursor de destino actual.

## Sintaxis exacta

```text
UO.TargetID() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer es el bit 32 del ID del cursor, no el serial del último objeto. Si no hay cursor, se devuelve 0. Si se establece el bit más significativo, Integer es negativo; Int2Hex guarda sus bits. El cursorID=0 real y el alcance local también pueden dar 0: verifique la actividad en TargetPresent. En este cliente, no se utiliza la sustitución especial distinta de cero para el cero ID.

## Comportamiento

- LastTarget/GetSerial("lasttarget") se refiere al objeto seleccionado, TargetID se refiere a la solicitud de destino. Estos valores no se pueden reemplazar entre sí.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el ID del cursor de destino actual.

Formularios registrados:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") se refiere al objeto seleccionado, TargetID se refiere a la solicitud de destino. Estos valores no se pueden reemplazar entre sí.

Fragmento probado C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

LastTarget/GetSerial("lasttarget") se refiere al objeto seleccionado, TargetID se refiere a la solicitud de destino. Estos valores no se pueden reemplazar entre sí.

Fragmento probado C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTargetCursorId`.

Integer es el bit 32 del ID del cursor, no el serial del último objeto. Si no hay cursor, se devuelve 0. Si se establece el bit más significativo, Integer es negativo; Int2Hex guarda sus bits. El cursorID=0 real y el alcance local también pueden dar 0: verifique la actividad en TargetPresent. En este cliente, no se utiliza la sustitución especial distinta de cero para el cero ID.


## Ejemplos

### Imprimir ID del cursor activo

```vb
# Imprimir ID del cursor activo
#
# Lee el ID del cursor de destino actual.
#
# Integer es el bit 32 del ID del cursor, no el serial del último objeto. Cuando no hay cursor
# Vuelve 0. Si se establece el bit más significativo, Integer es negativo; Int2Hex guarda sus bits.
# Real cursorID=0 y la vista local también pueden dar 0: verifique TargetPresent para
# determinación de la actividad. En este cliente, la sustitución especial distinta de cero para cero ID no es
# usado.

SUB Main()
    # No hay argumentos.
    # Int2Hex le permite ver todos los bits de ID, incluido el bit más significativo.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- Int2Hex le permite ver todos los bits de ID, incluido el bit más significativo.

### Distinguir entre dos tipos de ID

```vb
# Distinguir entre dos tipos de ID
#
# Lee el ID del cursor de destino actual.
#
# Integer es el bit 32 del ID del cursor, no el serial del último objeto. Cuando no hay cursor
# Vuelve 0. Si se establece el bit más significativo, Integer es negativo; Int2Hex guarda sus bits.
# Real cursorID=0 y la vista local también pueden dar 0: verifique TargetPresent para
# determinación de la actividad. En este cliente, la sustitución especial distinta de cero para cero ID no es
# usado.

SUB Main()
    # cursor - mira ID, objeto object - serial.
    # En TargetToObject se transmite object, no cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- cursor - mira ID, objeto object - serial.
- En TargetToObject se transmite object, no cursor.

### Comprobar después de esperar

```vb
# Comprobar después de esperar
#
# Lee el ID del cursor de destino actual.
#
# Integer es el bit 32 del ID del cursor, no el serial del último objeto. Cuando no hay cursor
# Vuelve 0. Si se establece el bit más significativo, Integer es negativo; Int2Hex guarda sus bits.
# Real cursorID=0 y la vista local también pueden dar 0: verifique TargetPresent para
# determinación de la actividad. En este cliente, la sustitución especial distinta de cero para cero ID no es
# usado.

SUB Main()
    # 1000: tiempo de espera en milisegundos.
    # El signo de ocurrencia es el resultado WaitForTarget; Para ello no se comprueba el signo de cursor.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1000: tiempo de espera en milisegundos.
- El signo de ocurrencia es el resultado WaitForTarget; Para ello no se comprueba el signo de cursor.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
