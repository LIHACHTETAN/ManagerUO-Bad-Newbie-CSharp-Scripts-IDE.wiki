# UO.ClientPrintEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Dibuja un texto que solo tú ves sobre un objeto cargado, como una marca del objetivo o un aviso sobre tu personaje. No es habla ni un mensaje inferior de la ventana.

## Sintaxis exacta

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```

## Parámetros

- `SenderID` — Serial del objeto, no graphic/type ni coordenadas. UO.CharPrint con tres argumentos también resuelve self, lasttarget y nombres guardados. SenderID de UO.ClientPrintEx necesita un número como UO.Hex2Int(UO.GetSerial("self")); no resuelve alias de texto.
- `Color` — Hue UO, no RGB. Usa los 16 bits inferiores, por ejemplo 0x0044. -1 se convierte en 0xFFFF, no en «cualquier color». ConColor no interviene.
- `Font` — Índice de fuente UO, no puntos ni nombre de fuente Windows. Limitado a 0..255; la disponibilidad depende de los archivos del juego. Los ejemplos usan 3.
- `Text` — Texto del mensaje. Une números explícitamente con CStr; nombres y coordenadas no se sustituyen automáticamente. Las comillas delimitan la cadena y no se envían.

## Devuelve

Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

## Comportamiento

- El objeto debe existir en el mundo cargado y no estar destruido. Texto vacío u objetivo ausente no se dibujan. No carga objetos del servidor. Otros jugadores y el servidor no reciben el texto. Sin ventana gráfica no se ve esta etiqueta; usa el registro de sistema del gestor para diagnósticos.
- UO.CharPrint(color, msg) elige tu personaje; UO.CharPrint(id, color, msg), el objeto indicado. Ambos usan fuente 3. UO.ClientPrintEx exige los cuatro argumentos: SenderID, Color, Font, Text.
- Índice de fuente UO, no puntos ni nombre de fuente Windows. Limitado a 0..255; la disponibilidad depende de los archivos del juego. Los ejemplos usan 3.
- GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el número 0. No compares directamente la cadena "0x00000000" con el entero 0.
- [UO.Print](API-UO-Print-es) · [UO.CharPrint](API-UO-CharPrint-es) · [UO.ClientPrintEx](API-UO-ClientPrintEx-es) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-es)

### Funciones internas: de la llamada al resultado

Dibuja un texto que solo tú ves sobre un objeto cargado, como una marca del objetivo o un aviso sobre tu personaje. No es habla ni un mensaje inferior de la ventana.

#### 1. ExecuteClientApiCompatibility

Serial del objeto, no graphic/type ni coordenadas. UO.CharPrint con tres argumentos también resuelve self, lasttarget y nombres guardados. SenderID de UO.ClientPrintEx necesita un número como UO.Hex2Int(UO.GetSerial("self")); no resuelve alias de texto.

UO.CharPrint(color, msg) elige tu personaje; UO.CharPrint(id, color, msg), el objeto indicado. Ambos usan fuente 3. UO.ClientPrintEx exige los cuatro argumentos: SenderID, Color, Font, Text.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CharPrintEx

Hue UO, no RGB. Usa los 16 bits inferiores, por ejemplo 0x0044. -1 se convierte en 0xFFFF, no en «cualquier color». ConColor no interviene. Índice de fuente UO, no puntos ni nombre de fuente Windows. Limitado a 0..255; la disponibilidad depende de los archivos del juego. Los ejemplos usan 3.

El objeto debe existir en el mundo cargado y no estar destruido. Texto vacío u objetivo ausente no se dibujan. No carga objetos del servidor. Otros jugadores y el servidor no reciben el texto. Sin ventana gráfica no se ve esta etiqueta; usa el registro de sistema del gestor para diagnósticos.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CharPrintEx`.

#### 3. Print

Texto del mensaje. Une números explícitamente con CStr; nombres y coordenadas no se sustituyen automáticamente. Las comillas delimitan la cadena y no se envían.

Dibuja un texto que solo tú ves sobre un objeto cargado, como una marca del objetivo o un aviso sobre tu personaje. No es habla ni un mensaje inferior de la ventana.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `Print`.




## Ejemplos

### UO.ClientPrintEx — 1

```vb
# UO.ClientPrintEx — 1
#
# Dibuja un texto que solo tú ves sobre un objeto cargado, como una marca del objetivo o un
# aviso sobre tu personaje. No es habla ni un mensaje inferior de la ventana.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # La forma corta muestra Ready sobre tu personaje. ClientPrintEx obtiene su serial con
    # UO.Hex2Int(UO.GetSerial("self")) y especifica fuente 3. No activa ningún modo de juego.
    # GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el
    # número 0. No compares directamente la cadena "0x00000000" con el entero 0.

    UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La forma corta muestra Ready sobre tu personaje. ClientPrintEx obtiene su serial con UO.Hex2Int(UO.GetSerial("self")) y especifica fuente 3. No activa ningún modo de juego.
- GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el número 0. No compares directamente la cadena "0x00000000" con el entero 0.

### UO.ClientPrintEx — 2

```vb
# UO.ClientPrintEx — 2
#
# Dibuja un texto que solo tú ves sobre un objeto cargado, como una marca del objetivo o un
# aviso sobre tu personaje. No es habla ni un mensaje inferior de la ventana.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # target es el serial del último objetivo. Cero significa que no hay objetivo que marcar en este
    # ejemplo. Selected target es solo una etiqueta local: no ataca ni responde al cursor del
    # servidor.
    # GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el
    # número 0. No compares directamente la cadena "0x00000000" con el entero 0.

    VAR target = UO.Hex2Int(UO.GetSerial("lasttarget"))
    IF target <> 0 THEN
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- target es el serial del último objetivo. Cero significa que no hay objetivo que marcar en este ejemplo. Selected target es solo una etiqueta local: no ataca ni responde al cursor del servidor.
- GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el número 0. No compares directamente la cadena "0x00000000" con el entero 0.

### UO.ClientPrintEx — 3

```vb
# UO.ClientPrintEx — 3
#
# Dibuja un texto que solo tú ves sobre un objeto cargado, como una marca del objetivo o un
# aviso sobre tu personaje. No es habla ni un mensaje inferior de la ventana.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # ShowWeightWarning está declarada por completo abajo. Compara peso con un límite positivo
    # conocido y avisa sobre el personaje solo con sobrecarga. No tira objetos; CStr convierte el
    # peso en texto.
    # GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el
    # número 0. No compares directamente la cadena "0x00000000" con el entero 0.

    ShowWeightWarning(UO.Weight(), UO.MaxWeight())
END SUB

SUB ShowWeightWarning(weight, maximum)
    IF maximum > 0 AND weight >= maximum THEN
        UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + CStr(weight))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ShowWeightWarning está declarada por completo abajo. Compara peso con un límite positivo conocido y avisa sobre el personaje solo con sobrecarga. No tira objetos; CStr convierte el peso en texto.
- GetSerial devuelve texto hexadecimal. Hex2Int lo convierte en Integer antes de comparar con el número 0. No compares directamente la cadena "0x00000000" con el entero 0.

---

[ru](API-UO-ClientPrintEx) · [en](API-UO-ClientPrintEx-en) · [uk](API-UO-ClientPrintEx-uk) · [de](API-UO-ClientPrintEx-de) · [fr](API-UO-ClientPrintEx-fr) · [it](API-UO-ClientPrintEx-it) · [es](API-UO-ClientPrintEx-es) · [zh-tw](API-UO-ClientPrintEx-zh-tw) · [ja](API-UO-ClientPrintEx-ja) · [ko](API-UO-ClientPrintEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
