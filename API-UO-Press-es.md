# UO.Press

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sintetiza una o más pulsaciones virtual-key.

## Sintaxis exacta

```text
UO.Press(key:Integer) -> Unit
UO.Press(key:Integer, count:Integer) -> Unit
UO.Press(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Parámetros

- `key` — Integer virtual-key Windows, reducido a byte. Esto no es una cadena de caracteres ni es ID target.
- `count` — Número opcional de repeticiones, predeterminado 1. 0/negativo: sin presionar ni esperar.
- `delay` — Una pausa opcional de milisegundos después de cada pulsación, incluida la última; predeterminado 105. Transmitido por bridge.Wait sin mayor restricción por esta función.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Press reenvía todos los formularios a KeyPress. KeyPress ejecuta el ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envía user32 keybd_event hacia abajo/arriba.
- Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Press

Sintetiza una o más pulsaciones virtual-key.

Press reenvía todos los formularios a KeyPress. KeyPress ejecuta el ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envía user32 keybd_event hacia abajo/arriba.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Press`.

#### 2. KeyPress

Press reenvía todos los formularios a KeyPress. KeyPress ejecuta el ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envía user32 keybd_event hacia abajo/arriba.

Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `KeyPress`.

#### 3. KeyPress

Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `KeyPress`.

#### 4. RequireGameInput

Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequireGameInput`.

Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Sintetiza una o más pulsaciones virtual-key.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sintetiza una o más pulsaciones virtual-key.

    # Sintetiza una o más pulsaciones virtual-key.
    UO.Press(0x70)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sintetiza una o más pulsaciones virtual-key.

### Opción explícita

```vb
# Opción explícita
#
# Sintetiza una o más pulsaciones virtual-key.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Press reenvía todos los formularios a KeyPress. KeyPress ejecuta el ciclo count>0: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge envía user32 keybd_event hacia abajo/arriba.

    # Press reenvía todos los formularios a KeyPress. KeyPress ejecuta el ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envía user32 keybd_event hacia abajo/arriba.
    UO.Press(0x70, 2, 250)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Press reenvía todos los formularios a KeyPress. KeyPress ejecuta el ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envía user32 keybd_event hacia abajo/arriba.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Sintetiza una o más pulsaciones virtual-key.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, lanza RequireGameInput
    # error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no
    # regresa.

    # Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.
    UO.Press(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Requiere gráfico abierto ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja un error. El clic procesa la interfaz/macro actual, el resultado del comando del servidor no se devuelve.

---

[ru](API-UO-Press) · [en](API-UO-Press-en) · [uk](API-UO-Press-uk) · [de](API-UO-Press-de) · [fr](API-UO-Press-fr) · [it](API-UO-Press-it) · [es](API-UO-Press-es) · [zh-tw](API-UO-Press-zh-tw) · [ja](API-UO-Press-ja) · [ko](API-UO-Press-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
