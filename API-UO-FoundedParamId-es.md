# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el número de la alternativa del patrón de búsqueda coincidente.

## Sintaxis exacta

```text
UO.FoundedParamId() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: índice de 0 en la lista de alternativas no vacías a través de |: success|failed proporciona 0 para success y 1 para failed. Si hay varias alternativas adecuadas, se toma la primera de la plantilla. Sin igualar o tras directo Journal también 0. Este no es el serial del autor, ni el número de línea, ni el type del mensaje.

## Comportamiento

- Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelven -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección.
- Primero verifique el resultado de la búsqueda> 0. El valor 0 por sí solo no confirma el éxito. Los espacios de borde y las alternativas vacías se eliminan antes de la numeración.
- Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633;  En esta adaptación, ID significa alternativa, los campos de autor y tipo están disponibles por separado a través de LineID/LineMsgType.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve el número de la alternativa del patrón de búsqueda coincidente. Buscar y Journal/GetJournal/LastJournalMessage guardan el texto y los campos de un registro en el script actual. Los mensajes nuevos no reemplazan estos campos. Si se expulsa un registro de un diario limitado, los campos retenidos permanecen, pero LineIndex/GetFoundedTextIndex devuelve -1. La siguiente búsqueda o lectura selecciona otra entrada; una búsqueda fallida, un índice no válido y la limpieza a través de este script restablecen la selección. Primero verifique el resultado de la búsqueda> 0. El valor 0 por sí solo no confirma el éxito. Los espacios de borde y las alternativas vacías se eliminan antes de la numeración. Directorios primarios: https://forum.yoko.com.ua/viewtopic.php?p=27633;  En esta adaptación, ID significa alternativo, los campos de autor y tipo están disponibles por separado a través de LineID/LineMsgType.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Integer - índice de 0 en la lista de alternativas no vacías vía |: success|failed da 0 para success y 1 para failed. Si hay varias alternativas adecuadas, se toma la primera de la plantilla. Sin igualar o tras directo Journal también 0. Este no es el serial del autor, ni el número de línea, ni el type del mensaje.


## Ejemplos

### Dos resultados

```vb
# Dos resultados
#
# Devuelve el número de la alternativa del patrón de búsqueda coincidente.
#
# Integer: índice de 0 en la lista de alternativas no vacías a través de |: success|failed
# proporciona 0 para success y 1 para failed. Si hay varias alternativas adecuadas, se toma la
# primera de la plantilla. Sin igualar o tras directo Journal también 0. Este no es el serial
# del autor, ni el número de línea, ni el type del mensaje.

SUB Main()
    # success es una alternativa a 0, failed es una alternativa a 1. El éxito de la búsqueda se
    # comprueba por separado.
    # Esto es un análisis de texto, no una confirmación de la operación del juego por parte del
    # servidor.

    # success es una alternativa a 0, failed es una alternativa a 1. El éxito de la búsqueda se comprueba por separado.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- success es una alternativa a 0, failed es una alternativa a 1. El éxito de la búsqueda se comprueba por separado.
- Esto es un análisis de texto, no una confirmación de la operación del juego por parte del servidor.

### Tres selecciones sin caso

```vb
# Tres selecciones sin caso
#
# Devuelve el número de la alternativa del patrón de búsqueda coincidente.
#
# Integer: índice de 0 en la lista de alternativas no vacías a través de |: success|failed
# proporciona 0 para success y 1 para failed. Si hay varias alternativas adecuadas, se toma la
# primera de la plantilla. Sin igualar o tras directo Journal también 0. Este no es el serial
# del autor, ni el número de línea, ni el type del mensaje.

SUB Main()
    # -1 desactiva el registro. Los resultados 0, 1, 2 corresponden al orden de alternativas.
    # Si la cadena contiene varias opciones, se devuelve el primer patrón coincidente en orden.

    # -1 desactiva el registro. Los resultados 0, 1, 2 corresponden al orden de alternativas.
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- -1 desactiva el registro. Los resultados 0, 1, 2 corresponden al orden de alternativas.
- Si la cadena contiene varias opciones, se devuelve el primer patrón coincidente en orden.

### Guarde el resultado antes de leer otra línea

```vb
# Guarde el resultado antes de leer otra línea
#
# Devuelve el número de la alternativa del patrón de búsqueda coincidente.
#
# Integer: índice de 0 en la lista de alternativas no vacías a través de |: success|failed
# proporciona 0 para success y 1 para failed. Si hay varias alternativas adecuadas, se toma la
# primera de la plantilla. Sin igualar o tras directo Journal también 0. Este no es el serial
# del autor, ni el número de línea, ni el type del mensaje.

SUB Main()
    # Journal(0) invierte la selección y restablece las alternativas de ID, por lo que outcome se
    # almacena de antemano.
    # La nueva llamada getter después de Journal ya no describe el patrón anterior.

    # Journal(0) invierte la selección y restablece las alternativas de ID, por lo que outcome se almacena de antemano.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Journal(0) invierte la selección y restablece las alternativas de ID, por lo que outcome se almacena de antemano.
- La nueva llamada getter después de Journal ya no describe el patrón anterior.

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
