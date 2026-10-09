# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el texto de la entrada del registro local más reciente.

## Sintaxis exacta

```text
UO.LastMessage() -> String
```

## Parámetros

Sin parámetros.

## Devuelve

String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene texto vacío.

## Comportamiento

- Este getter lee la nueva entrada pero conserva la selección anterior GetFoundedText/Line*. Para seleccionar la última entrada, utilice LastJournalMessage o Journal(0).
- Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. LastMessage

Lee el texto de la entrada del registro local más reciente.

Formularios registrados:
```text
UO.LastMessage() -> String
```

Este getter lee la nueva entrada pero conserva la selección anterior GetFoundedText/Line*. Para seleccionar la última entrada, utilice LastJournalMessage o Journal(0).

Fragmento probado C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `LastMessage`.

#### 2. LastMessage

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorio principal: https://forum.yoko.com.ua/viewtopic.php?p=27633.

Fragmento probado C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `LastMessage`.

String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene texto vacío.


## Ejemplos

### Leer y guardar texto

```vb
# Leer y guardar texto
#
# Lee el texto de la entrada del registro local más reciente.
#
# String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene una cadena vacía
# texto.

SUB Main()
    # No hay argumentos; text copia la última línea actual.
    # La impresión después de la lectura puede convertirse en sí misma en el último mensaje.

    VAR text = UO.LastMessage()
    UO.Print(text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; text copia la última línea actual.
- La impresión después de la lectura puede convertirse en sí misma en el último mensaje.

### Comprobar subcadena

```vb
# Comprobar subcadena
#
# Lee el texto de la entrada del registro local más reciente.
#
# String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene una cadena vacía
# texto.

SUB Main()
    # InStr devuelve la posición de 1 o 0. Sólo se marca la última línea.
    # Para buscar en toda la revista, utilice InJournal.

    VAR text = UO.LastMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- InStr devuelve la posición de 1 o 0. Sólo se marca la última línea.
- Para buscar en toda la revista, utilice InJournal.

### Comparar con el resultado de la búsqueda

```vb
# Comparar con el resultado de la búsqueda
#
# Lee el texto de la entrada del registro local más reciente.
#
# String — texto de la nueva entrada; cadena vacía si no hay ningún registro o la entrada en sí contiene una cadena vacía
# texto.

SUB Main()
    # matched se guarda hasta que se lee latest, por lo que no cambia con una nueva selección.
    # El último mensaje puede ser diferente al encontrado; found > 0 significa búsqueda exitosa.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- matched se guarda hasta que se lee latest, por lo que no cambia con una nueva selección.
- El último mensaje puede ser diferente al encontrado; found > 0 significa búsqueda exitosa.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
