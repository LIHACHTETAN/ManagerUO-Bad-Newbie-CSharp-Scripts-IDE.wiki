# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee si hay una ruta automática o pasos de personajes que aún no se han completado.

## Sintaxis exacta

```text
UO.Move() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1 - Pathfinder está activo o los pasos permanecen en la cola de animación de personajes; 0: faltan ambos o el personaje no está cargado. Este no es el número de pasos, el resultado de alcanzar un objetivo anterior o una señal de mantener presionado el mouse.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- El comando solo lee el estado. Si el resultado es distinto de cero, se actualiza el temporizador compatible TicksAnim. Los pasos solicitados por el mouse/teclas también se cuentan mientras permanecen en la cola.
- Para detener la ruta automática, utilice MoverStop. MoveOff controla otros pasos del teclado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Move

Lee si hay una ruta automática o pasos de personajes que aún no se han completado.

Formularios registrados:
```text
UO.Move() -> Integer
```

El comando solo lee el estado. Si el resultado es distinto de cero, se actualiza el temporizador compatible TicksAnim. Los pasos solicitados por el mouse/teclas también se cuentan mientras permanecen en la cola.

Fragmento probado C#:
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Move`.

#### 2. Move

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para detener la ruta automática, utilice MoverStop. MoveOff controla otros pasos del teclado.

Fragmento probado C#:
```csharp
public int Move() => IsMoving();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Move`.

Integer 1 - Pathfinder está activo o los pasos permanecen en la cola de animación de personajes; 0: faltan ambos o el personaje no está cargado. Este no es el número de pasos, el resultado de alcanzar un objetivo anterior o una señal de mantener presionado el mouse.


## Ejemplos

### Mostrar estado

```vb
# Mostrar estado
#
# Lee si hay una ruta automática o pasos de personajes que aún no se han completado.
#
# Integer 1 - Pathfinder está activo o los pasos permanecen en la cola de animación de personajes; 0 - ambos
# faltan o el personaje no está cargado. Este no es el número de pasos, ni el resultado de lograr el anterior.
# objetivos y no una señal de que el mouse está sosteniendo.

SUB Main()
    # No hay argumentos.
    # 0 no prueba que se haya logrado el objetivo: la ruta podría haberse cancelado.

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- 0 no prueba que se haya logrado el objetivo: la ruta podría haberse cancelado.

### Espera limitada para detenerse

```vb
# Espera limitada para detenerse
#
# Lee si hay una ruta automática o pasos de personajes que aún no se han completado.
#
# Integer 1 - Pathfinder está activo o los pasos permanecen en la cola de animación de personajes; 0 - ambos
# faltan o el personaje no está cargado. Este no es el número de pasos, ni el resultado de lograr el anterior.
# objetivos y no una señal de que el mouse está sosteniendo.

SUB Main()
    # 100 espera 50 ms establece el límite aproximado de segundos 5.
    # La realización de esta verificación no inicia ni detiene el movimiento.

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 100 espera 50 ms establece el límite aproximado de segundos 5.
- La realización de esta verificación no inicia ni detiene el movimiento.

### Detener ruta activa

```vb
# Detener ruta activa
#
# Lee si hay una ruta automática o pasos de personajes que aún no se han completado.
#
# Integer 1 - Pathfinder está activo o los pasos permanecen en la cola de animación de personajes; 0 - ambos
# faltan o el personaje no está cargado. Este no es el número de pasos, ni el resultado de lograr el anterior.
# objetivos y no una señal de que el mouse está sosteniendo.

SUB Main()
    # Move() comprueba la actividad, MoverStop() elimina la ruta.
    # El servidor aún puede confirmar los paquetes ya enviados.

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Move() comprueba la actividad, MoverStop() elimina la ruta.
- El servidor aún puede confirmar los paquetes ya enviados.

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
