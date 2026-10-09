# UO.ColorPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Muestra un mensaje local de progreso o una condición de parada. Lo ves tú, no los demás jugadores.

## Sintaxis exacta

```text
UO.ColorPrint(color:Any, msg:Any) -> Unit
```

## Parámetros

- `msg` — Texto del mensaje. Une números explícitamente con CStr; nombres y coordenadas no se sustituyen automáticamente. Las comillas delimitan la cadena y no se envían.
- `color` — Hue de UO, no RGB. Número o cadena hexadecimal; se usan los 16 bits inferiores. No es un graphic/type. Los ejemplos eligen 0x0044. Sin color se usa hue 0x03B2. UO.Print(text, color) recibe primero el texto; UO.ColorPrint(color, text), primero el color.

## Devuelve

Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

## Comportamiento

- La línea aparece abajo a la izquierda del juego y en el diario local, con una copia en la salida del IDE. En el diario unificado del gestor activa mensajes de scripts (script), disponibles también sin ventana de juego. El filtro de mensajes de sistema del servidor (system) no selecciona estas entradas. No envía paquetes de habla. Para texto sobre la cabeza usa UO.CharPrint.
- Imprimir también añade entradas al diario. Guarda el resultado de búsqueda o la última línea antes del diagnóstico. En bucles rápidos informa de cambios, no de cada iteración.
- Sin color se usa hue 0x03B2. UO.Print(text, color) recibe primero el texto; UO.ColorPrint(color, text), primero el color.
- [UO.Print](API-UO-Print-es) · [UO.CharPrint](API-UO-CharPrint-es) · [UO.Say](API-UO-Say-es) · [UO.ConColor](API-UO-ConColor-es)

### Funciones internas: de la llamada al resultado

La línea aparece abajo a la izquierda del juego y en el diario local, con una copia en la salida del IDE. En el diario unificado del gestor activa mensajes de scripts (script), disponibles también sin ventana de juego. El filtro de mensajes de sistema del servidor (system) no selecciona estas entradas. No envía paquetes de habla. Para texto sobre la cabeza usa UO.CharPrint.

#### 1. ColorPrint

Texto del mensaje. Une números explícitamente con CStr; nombres y coordenadas no se sustituyen automáticamente. Las comillas delimitan la cadena y no se envían.

Sin color se usa hue 0x03B2. UO.Print(text, color) recibe primero el texto; UO.ColorPrint(color, text), primero el color.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ColorPrint`.

#### 2. PrintClientMessage

Muestra un mensaje local de progreso o una condición de parada. Lo ves tú, no los demás jugadores.

La línea aparece abajo a la izquierda del juego y en el diario local, con una copia en la salida del IDE. En el diario unificado del gestor activa mensajes de scripts (script), disponibles también sin ventana de juego. El filtro de mensajes de sistema del servidor (system) no selecciona estas entradas. No envía paquetes de habla. Para texto sobre la cabeza usa UO.CharPrint.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PrintClientMessage`.

#### 3. Print

Imprimir también añade entradas al diario. Guarda el resultado de búsqueda o la última línea antes del diagnóstico. En bucles rápidos informa de cambios, no de cada iteración.

Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `Print`.




## Ejemplos

### Informe de progreso

```vb
# Informe de progreso
#
# Muestra un mensaje local de progreso o una condición de parada. Lo ves tú, no los demás
# jugadores.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # processed=12 es una cantidad de ejemplo de objetos ya procesados. CStr la convierte en texto.
    # El ejemplo solo informa del número, no mueve objetos.

    VAR processed = 12
    UO.ColorPrint(0x0044, "Processed item entries: " + CStr(processed))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- processed=12 es una cantidad de ejemplo de objetos ya procesados. CStr la convierte en texto. El ejemplo solo informa del número, no mueve objetos.

### Aviso de sobrepeso

```vb
# Aviso de sobrepeso
#
# Muestra un mensaje local de progreso o una condición de parada. Lo ves tú, no los demás
# jugadores.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # Lee peso y límite. Un máximo cero o desconocido no implica sobrepeso. Si weight >= maximum,
    # imprime una línea y termina Main; no tira objetos.

    VAR weight = UO.Weight()
    VAR maximum = UO.MaxWeight()
    IF maximum > 0 AND weight >= maximum THEN
        UO.ColorPrint(0x0044, "Too heavy: " + CStr(weight) + "/" + CStr(maximum))
        RETURN
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Lee peso y límite. Un máximo cero o desconocido no implica sobrepeso. Si weight >= maximum, imprime una línea y termina Main; no tira objetos.

### Informar solo de cambios de peso

```vb
# Informar solo de cambios de peso
#
# Muestra un mensaje local de progreso o una condición de parada. Lo ves tú, no los demás
# jugadores.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # Main guarda el peso, espera 1000 milisegundos y llama al auxiliar ReportWeight, definido
    # completamente. Solo imprime si el peso cambió y devuelve el nuevo peso. No crea un bucle
    # infinito.

    VAR previous = UO.Weight()
    UO.Wait(1000)
    previous = ReportWeight(previous, UO.Weight())
END SUB

SUB ReportWeight(previous, current)
    IF previous <> current THEN
        UO.ColorPrint(0x0044, "Weight changed: " + CStr(current))
    END IF
    RETURN current
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Main guarda el peso, espera 1000 milisegundos y llama al auxiliar ReportWeight, definido completamente. Solo imprime si el peso cambió y devuelve el nuevo peso. No crea un bucle infinito.

---

[ru](API-UO-ColorPrint) · [en](API-UO-ColorPrint-en) · [uk](API-UO-ColorPrint-uk) · [de](API-UO-ColorPrint-de) · [fr](API-UO-ColorPrint-fr) · [it](API-UO-ColorPrint-it) · [es](API-UO-ColorPrint-es) · [zh-tw](API-UO-ColorPrint-zh-tw) · [ja](API-UO-ColorPrint-ja) · [ko](API-UO-ColorPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
