# UO.SetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Modo: marcha a pie. Establece el intervalo para ralentizar o restablecer la velocidad estándar. No permite superar la cadencia estándar.

## Sintaxis exacta

```text
UO.SetWalkUnmountTimer(Value:Any) -> Unit
```

## Parámetros

- `Value` — Entero obligatorio en milisegundos, 400..2000. Los valores menores, incluidos cero y negativos, pasan a 400; los superiores a 2000 pasan a 2000.

## Devuelve

Unit: sin valor de retorno. Usar como instrucción independiente. UO.GetWalkUnmountTimer() lee el valor aplicado. Ajustarlo no confirma un paso.

## Comportamiento

- Solo cambia este modo; los otros tres tienen temporizadores separados. La llamada no mueve al personaje, no lo monta ni selecciona caminar o correr.
- El cliente comparte este ajuste entre movimiento manual, rutas del mapa y scripts. Guarde y restaure cualquier cambio temporal; evite cambios simultáneos desde varias rutinas.
- El modo de velocidad del servidor y el vuelo también influyen en el modo de movimiento. Obstáculos, giros, confirmaciones y red pueden aumentar el tiempo. Los fotogramas perdidos no provocan una ráfaga acelerada para compensarlos.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Modo: marcha a pie. Establece el intervalo para ralentizar o restablecer la velocidad estándar. No permite superar la cadencia estándar.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Convierte Value a Integer y lo limita. SetMovementTimers pasa los cuatro intervalos al hilo del juego. ConfigureYokoMovementTimers comprueba de nuevo los límites.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Convierte Value a Integer y lo limita. SetMovementTimers pasa los cuatro intervalos al hilo del juego. ConfigureYokoMovementTimers comprueba de nuevo los límites.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Convierte Value a Integer y lo limita. SetMovementTimers pasa los cuatro intervalos al hilo del juego. ConfigureYokoMovementTimers comprueba de nuevo los límites.

Código del proyecto: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; función `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk aplica el intervalo, el límite de cola y el próximo instante permitido. Más FPS no reducen este intervalo. Ajustarlo no envía paquetes de movimiento.

Código del proyecto: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; función `Walk`.

PlayerMobile.Walk aplica el intervalo, el límite de cola y el próximo instante permitido. Más FPS no reducen este intervalo. Ajustarlo no envía paquetes de movimiento.


## Ejemplos

### Restablecer la velocidad estándar

```vb
# Restablecer la velocidad estándar
#
# Modo: marcha a pie. Establece el intervalo para ralentizar o restablecer la velocidad
# estándar. No permite superar la cadencia estándar.
#
# Unit: sin valor de retorno. Usar como instrucción independiente. UO.GetWalkUnmountTimer() lee
# el valor aplicado. Ajustarlo no confirma un paso.

SUB Main()
    # Value=400 ms restablece este modo sin iniciar una ruta ni alterar los demás.

    # Value=400 ms restablece este modo sin iniciar una ruta ni alterar los demás.
    UO.SetWalkUnmountTimer(400)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=400 ms restablece este modo sin iniciar una ruta ni alterar los demás.

### Ralentizar una solicitud temporalmente

```vb
# Ralentizar una solicitud temporalmente
#
# Modo: marcha a pie. Establece el intervalo para ralentizar o restablecer la velocidad
# estándar. No permite superar la cadencia estándar.
#
# Unit: sin valor de retorno. Usar como instrucción independiente. UO.GetWalkUnmountTimer() lee
# el valor aplicado. Ajustarlo no confirma un paso.

SUB Main()
    # Value=500 añade 100 ms. Direction=2 significa este; Running=FALSE. Elija una dirección libre;
    # para un modo montado ya debe estar sobre la montura. Step devuelve 7 para una solicitud
    # confirmada o un giro sin desplazamiento: no es Boolean ni demuestra cambio de casilla. FINALLY
    # restaura el intervalo tras finalizar normalmente o gestionar un error.

    # Ralentizar una solicitud temporalmente
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(500)
        # Direction=2, Running=FALSE; 7: confirmed / turn only.
        VAR result = UO.Step(2, FALSE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=500 añade 100 ms. Direction=2 significa este; Running=FALSE. Elija una dirección libre; para un modo montado ya debe estar sobre la montura. Step devuelve 7 para una solicitud confirmada o un giro sin desplazamiento: no es Boolean ni demuestra cambio de casilla. FINALLY restaura el intervalo tras finalizar normalmente o gestionar un error.

### Comprobar el límite inferior

```vb
# Comprobar el límite inferior
#
# Modo: marcha a pie. Establece el intervalo para ralentizar o restablecer la velocidad
# estándar. No permite superar la cadencia estándar.
#
# Unit: sin valor de retorno. Usar como instrucción independiente. UO.GetWalkUnmountTimer() lee
# el valor aplicado. Ajustarlo no confirma un paso.

SUB Main()
    # Value=1 se limita a 400. El ejemplo no solicita movimiento y restaura el valor original.

    # Comprobar el límite inferior
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(1)
        VAR applied = UO.GetWalkUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=1 se limita a 400. El ejemplo no solicita movimiento y restaura el valor original.

---

[ru](API-UO-SetWalkUnmountTimer) · [en](API-UO-SetWalkUnmountTimer-en) · [uk](API-UO-SetWalkUnmountTimer-uk) · [de](API-UO-SetWalkUnmountTimer-de) · [fr](API-UO-SetWalkUnmountTimer-fr) · [it](API-UO-SetWalkUnmountTimer-it) · [es](API-UO-SetWalkUnmountTimer-es) · [zh-tw](API-UO-SetWalkUnmountTimer-zh-tw) · [ja](API-UO-SetWalkUnmountTimer-ja) · [ko](API-UO-SetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
