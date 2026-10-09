# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el número de filas coincidentes de la última búsqueda.

## Sintaxis exacta

```text
UO.LineCount() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer es el número de registros coincidentes en la última área marcada. 0 si no hay coincidencias; con newestOnly=TRUE no más que 1. Este no es el número de líneas en todo el registro, ni el número de apariciones de una subcadena en un mensaje, ni la posición del texto encontrado.

## Comportamiento

- La búsqueda tiene en cuenta límite, tiempo, serial, hue y SetJournalLine de un solo argumento. Direct Journal/GetJournal no vuelve a calcular el contador. La limpieza lo restablece. El contador pertenece al puente del script actual.
- Directorio principal: 

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el número de filas coincidentes de la última búsqueda.

Formularios registrados:
```text
UO.LineCount() -> Any
```

La búsqueda tiene en cuenta límite, tiempo, serial, hue y SetJournalLine de un solo argumento. Direct Journal/GetJournal no vuelve a calcular el contador. La limpieza lo restablece. El contador pertenece al puente del script actual.

Fragmento probado C#:
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Directorio principal: 

Fragmento probado C#:
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `JournalMatchCount`.

Integer es el número de registros coincidentes en la última área marcada. 0 si no hay coincidencias; con newestOnly=TRUE no más que 1. Este no es el número de líneas en todo el registro, ni el número de apariciones de una subcadena en un mensaje, ni la posición del texto encontrado.


## Ejemplos

### Todos los partidos

```vb
# Todos los partidos
#
# Lee el número de filas coincidentes de la última búsqueda.
#
# Integer es el número de registros coincidentes en la última área marcada. 0 en ausencia
# coincidencias; con newestOnly=TRUE no más que 1. Este no es el número de líneas de todo el registro, ni el número
# apariciones de la subcadena en un mensaje y no la posición del texto encontrado.

SUB Main()
    # Busca sin límite y regístrate. Se cuentan las filas, no el número de ore dentro de la fila.
    # result - posición más 1; matches - cantidad separada.

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Busca sin límite y regístrate. Se cuentan las filas, no el número de ore dentro de la fila.
- result - posición más 1; matches - cantidad separada.

### Partidos entre las últimas diez líneas.

```vb
# Partidos entre las últimas diez líneas.
#
# Lee el número de filas coincidentes de la última búsqueda.
#
# Integer es el número de registros coincidentes en la última área marcada. 0 en ausencia
# coincidencias; con newestOnly=TRUE no más que 1. Este no es el número de líneas de todo el registro, ni el número
# apariciones de la subcadena en un mensaje y no la posición del texto encontrado.

SUB Main()
    # 10 — número máximo de líneas a comprobar; Se tiene en cuenta el caso.
    # El número puede ser de 0 a 10, incluso si hay muchas más coincidencias antiguas.

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 10 — número máximo de líneas a comprobar; Se tiene en cuenta el caso.
- El número puede ser de 0 a 10, incluso si hay muchas más coincidencias antiguas.

### Búsqueda de finalización anticipada

```vb
# Búsqueda de finalización anticipada
#
# Lee el número de filas coincidentes de la última búsqueda.
#
# Integer es el número de registros coincidentes en la última área marcada. 0 en ausencia
# coincidencias; con newestOnly=TRUE no más que 1. Este no es el número de líneas de todo el registro, ni el número
# apariciones de la subcadena en un mensaje y no la posición del texto encontrado.

SUB Main()
    # serial/color=-1, time=0/0: los filtros están deshabilitados. TRUE detiene la búsqueda en el primero adecuado
    # línea.
    # checkedMatches es igual a 0 o 1 y no indica el número total de coincidencias en todo el registro.

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- serial/color=-1, time=0/0: los filtros están deshabilitados. TRUE detiene la búsqueda en la primera línea coincidente.
- checkedMatches es igual a 0 o 1 y no indica el número total de coincidencias en todo el registro.

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
