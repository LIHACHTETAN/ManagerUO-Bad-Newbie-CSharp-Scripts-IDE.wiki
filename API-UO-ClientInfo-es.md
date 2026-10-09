# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee información breve sobre el cliente en ejecución.

## Sintaxis exacta

```text
UO.ClientInfo() -> Array
```

## Parámetros

Sin parámetros.

## Devuelve

Array de tres String: [0] - nombre del producto, [1] - versión del cliente en ejecución, [2] - directorio del cliente. Los índices comienzan con 0. Esta no es la cadena JSON ni un diccionario.

## Comportamiento

- Los datos se leen de RuntimeProductName, RuntimeProductVersion y ClientPath. El comando no cambia nada y no envía nada al servidor.
- Utilice GetArrayLength antes de indexar en una función auxiliar general. No confunda la información del cliente con las estadísticas del personaje o la versión del servidor.
- Lee información sobre el cliente actual ClassicUO.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Lee tres propiedades de bridge en el orden indicado.

Crea una nueva matriz de tres cadenas InjectionValue.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

La función no enumera los complementos instalados, el hardware de la computadora ni los scripts disponibles.


## Ejemplos

### Leer los tres campos

```vb
# Leer los tres campos
#
# Lee información breve sobre el cliente en ejecución.
#
# Array de tres String: [0] - nombre del producto, [1] - versión del cliente en ejecución, [2] -
# directorio del cliente. Los índices comienzan con 0. Esta no es la cadena JSON ni un
# diccionario.

SUB Main()
    # 0 - producto, 1 - versión, 2 - catálogo. El valor de la versión se toma al inicio; en el
    # ejemplo no está arreglado.

    # 0 - producto, 1 - versión, 2 - catálogo. El valor de la versión se toma al inicio; en el ejemplo no está arreglado.
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 - producto, 1 - versión, 2 - catálogo. El valor de la versión se toma al inicio; en el ejemplo no está arreglado.

### Recorrer la matriz

```vb
# Recorrer la matriz
#
# Lee información breve sobre el cliente en ejecución.
#
# Array de tres String: [0] - nombre del producto, [1] - versión del cliente en ejecución, [2] -
# directorio del cliente. Los índices comienzan con 0. Esta no es la cadena JSON ni un
# diccionario.

SUB Main()
    # GetArrayLength devuelve el número de campos. El último índice válido es igual a la longitud
    # menos 1.

    # GetArrayLength devuelve el número de campos. El último índice válido es igual a la longitud menos 1.
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetArrayLength devuelve el número de campos. El último índice válido es igual a la longitud menos 1.

### Función completa de obtención de firma del cliente.

```vb
# Función completa de obtención de firma del cliente.
#
# Lee información breve sobre el cliente en ejecución.
#
# Array de tres String: [0] - nombre del producto, [1] - versión del cliente en ejecución, [2] -
# directorio del cliente. Los índices comienzan con 0. Esta no es la cadena JSON ni un
# diccionario.

SUB Main()
    # ClientCaption devuelve una cadena de título y versión. La matriz original no se modifica.

    # ClientCaption devuelve una cadena de título y versión. La matriz original no se modifica.
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- ClientCaption devuelve una cadena de título y versión. La matriz original no se modifica.

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
