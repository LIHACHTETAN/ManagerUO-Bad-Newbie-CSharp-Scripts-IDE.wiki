# UO.JournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el campo hue de la fila en el índice actual sin cambiar la entrada seleccionada.

## Sintaxis exacta

```text
UO.JournalColor(index:Integer) -> String
```

## Parámetros

- `index` — Obligatorio Integer es el índice actual: 0 significa la fila más nueva, 1 significa la anterior. Los índices se modifican cuando llegan los mensajes. Este no es un serial, ni una variante ID de la plantilla, ni un resultado positivo de InJournal.

## Devuelve

String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.

## Comportamiento

- Cada llamada lee la posición actual. Para texto y campos consistentes del mismo registro, primero Journal(index), luego GetFoundedText/Line*. Los valores nulos pueden ser datos reales.
- Familia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. La marca de milisegundos es una adaptación a Now() de este runtime.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. JournalColor

Lee el campo hue de la fila en el índice actual sin cambiar la entrada seleccionada.

Formularios registrados:
```text
UO.JournalColor(index:Integer) -> String
```

Cada llamada lee la posición actual. Para texto y campos consistentes del mismo registro, primero Journal(index), luego GetFoundedText/Line*. Los valores nulos pueden ser datos reales.

Fragmento probado C#:
```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `JournalColor`.

#### 2. JournalColor

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Familia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. La marca de milisegundos es una adaptación a Now() de este runtime.

Fragmento verificado C#:
```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `JournalColor`.

String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.


## Ejemplos

### Nuevo campo de entrada

```vb
# Nuevo campo de entrada
#
# Lee el campo hue de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.

SUB Main()
    # 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
    # String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
- String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.

### Campo de publicación anterior

```vb
# Campo de publicación anterior
#
# Lee el campo hue de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.

SUB Main()
    # 1 es la línea anterior, no serial=1.
    # La entrada GetFoundedText/Line* seleccionada por la búsqueda no cambia.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalColor(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 es la línea anterior, no serial=1.
- La entrada GetFoundedText/Line* seleccionada por la búsqueda no cambia.

### Guardar valor antes de la siguiente acción

```vb
# Guardar valor antes de la siguiente acción
#
# Lee el campo hue de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# String - UO hue como 0x0044; si el índice 0x0000 es incorrecto. Esto no es RGB.

SUB Main()
    # value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
    # Para volver a leer la línea actual 0, llame al comando nuevamente; ya podría ser otra persona
    # registro.

    VAR value = UO.JournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
- Para volver a leer la línea actual 0, llame al comando nuevamente; Es posible que esta ya sea otra entrada.

---

[ru](API-UO-JournalColor) · [en](API-UO-JournalColor-en) · [uk](API-UO-JournalColor-uk) · [de](API-UO-JournalColor-de) · [fr](API-UO-JournalColor-fr) · [it](API-UO-JournalColor-it) · [es](API-UO-JournalColor-es) · [zh-tw](API-UO-JournalColor-zh-tw) · [ja](API-UO-JournalColor-ja) · [ko](API-UO-JournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
