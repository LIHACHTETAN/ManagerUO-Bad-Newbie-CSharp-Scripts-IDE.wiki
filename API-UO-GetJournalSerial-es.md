# UO.GetJournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el campo serial de la fila en el índice actual sin cambiar la entrada seleccionada.

## Sintaxis exacta

```text
UO.GetJournalSerial(index:Integer) -> String
```

## Parámetros

- `index` — Obligatorio Integer es el índice actual: 0 significa la fila más nueva, 1 significa la anterior. Los índices se modifican cuando llegan los mensajes. Este no es un serial, ni una variante ID de la plantilla, ni un resultado positivo de InJournal.

## Devuelve

String - serial del autor como 0x00001234; si el índice 0x00000000 es incorrecto.

## Comportamiento

- Cada llamada lee la posición actual. Para texto y campos consistentes del mismo registro, primero Journal(index), luego GetFoundedText/Line*. Los valores nulos pueden ser datos reales.
- Familia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. La marca de milisegundos es una adaptación a Now() de este runtime.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. JournalSerial

Lee el campo serial de la fila en el índice actual sin cambiar la entrada seleccionada. En esta etapa se llama `JournalSerial`. Cada llamada lee la posición actual. Para texto y campos consistentes del mismo registro, primero Journal(index), luego GetFoundedText/Line*. Los valores nulos pueden ser datos reales. Familia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. La marca de milisegundos es una adaptación a Now() de este runtime.

```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `JournalSerial`.

#### 2. JournalSerial

El método `JournalSerial` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `JournalSerial`.

Resultado del comando externo: String - serial autor como 0x00001234; si el índice 0x00000000 es incorrecto.


## Ejemplos

### Nuevo campo de entrada

```vb
# Nuevo campo de entrada
#
# Lee el campo serial de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# String - serial del autor como 0x00001234; si el índice 0x00000000 es incorrecto.

SUB Main()
    # 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
    # String - serial del autor como 0x00001234; si el índice 0x00000000 es incorrecto.

    # 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 es el índice de la nueva línea. Se comprueba la presencia de un buffer.
- String - serial del autor como 0x00001234; si el índice 0x00000000 es incorrecto.

### Campo de publicación anterior

```vb
# Campo de publicación anterior
#
# Lee el campo serial de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# String - serial del autor como 0x00001234; si el índice 0x00000000 es incorrecto.

SUB Main()
    # 1 es la línea anterior, no serial=1.
    # La entrada GetFoundedText/Line* seleccionada por la búsqueda no cambia.

    # 1 es la línea anterior, no serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalSerial(1)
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
# Lee el campo serial de la fila en el índice actual sin cambiar la entrada seleccionada.
#
# String - serial del autor como 0x00001234; si el índice 0x00000000 es incorrecto.

SUB Main()
    # value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
    # Para volver a leer la línea actual 0, llame al comando nuevamente; Es posible que esta ya sea
    # otra entrada.

    # value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
    VAR value = UO.GetJournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value copia el campo en el momento de la llamada. Esperar no actualiza la variable.
- Para volver a leer la línea actual 0, llame al comando nuevamente; Es posible que esta ya sea otra entrada.

---

[ru](API-UO-GetJournalSerial) · [en](API-UO-GetJournalSerial-en) · [uk](API-UO-GetJournalSerial-uk) · [de](API-UO-GetJournalSerial-de) · [fr](API-UO-GetJournalSerial-fr) · [it](API-UO-GetJournalSerial-it) · [es](API-UO-GetJournalSerial-es) · [zh-tw](API-UO-GetJournalSerial-zh-tw) · [ja](API-UO-GetJournalSerial-ja) · [ko](API-UO-GetJournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
