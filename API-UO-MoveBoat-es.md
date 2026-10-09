# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita la dirección y velocidad del barco.

## Sintaxis exacta

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## Parámetros

- `Direction` — Integer, los bits 3 de orden bajo establecen la dirección 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer, limitado a 0..255 y reducido a byte; 0 - solicitud de parada. Código de protocolo, no velocidad en celdas/segundo.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.
- No mueve al personaje por Pathfinder, no espera un paso y no devuelve las coordenadas del barco. El servidor puede rechazar la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita la dirección y velocidad del barco.

Bridge.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MoveBoat`.

No mueve al personaje por Pathfinder, no espera un paso y no devuelve las coordenadas del barco. El servidor puede rechazar la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita la dirección y velocidad del barco.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita la dirección y velocidad del barco.

    # Solicita la dirección y velocidad del barco.
    UO.MoveBoat(0, 1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita la dirección y velocidad del barco.

### Opción explícita

```vb
# Opción explícita
#
# Solicita la dirección y velocidad del barco.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(direction&7),
    # clamp(speed,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.

    # Bridge.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.MoveBoat llama a BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). El barco actual y los derechos de control están determinados por el cliente/servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita la dirección y velocidad del barco.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No mueve al personaje por Pathfinder, no espera un paso y no devuelve las coordenadas del barco. Servidor
    # podrá rechazar la solicitud.

    # No mueve al personaje por Pathfinder, no espera un paso y no devuelve las coordenadas del barco. El servidor puede rechazar la solicitud.
    UO.MoveBoat(0, 0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No mueve al personaje por Pathfinder, no espera un paso y no devuelve las coordenadas del barco. El servidor puede rechazar la solicitud.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
