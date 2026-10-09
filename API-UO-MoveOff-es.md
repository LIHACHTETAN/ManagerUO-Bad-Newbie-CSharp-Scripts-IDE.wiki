# UO.MoveOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Desactiva los pasos clave compatibles con PMove.

## Sintaxis exacta

```text
UO.MoveOff() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- Cambia el indicador MoveEnabled en el estado runtime. Este no es un bloqueo de caracteres universal: NewMoveXY, MoveXYZ, Step y el mouse no están controlados por este indicador.
- MoveOff no detiene un Pathfinder que ya se está ejecutando; requiere MoverStop.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. MoveOff

Desactiva los pasos clave compatibles con PMove.

Formularios registrados:
```text
UO.MoveOff() -> Unit
```

Cambia el indicador MoveEnabled en el estado runtime. Este no es un bloqueo de caracteres universal: NewMoveXY, MoveXYZ, Step y el mouse no están controlados por este indicador.

Fragmento probado C#:
```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `MoveOff`.

#### 2. EnableMove

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

MoveOff no detiene un Pathfinder que ya se está ejecutando; requiere MoverStop.

Fragmento probado C#:
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `EnableMove`.

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Cambiar la resolución de los pasos clave

```vb
# Cambiar la resolución de los pasos clave
#
# Desactiva los pasos clave compatibles con PMove.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # No hay argumentos.
    # Se cambia el indicador PMove, sin valor de retorno.

    UO.MoveOff()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- Se cambia el indicador PMove, sin valor de retorno.

### Permitir explícitamente lo siguiente PMove

```vb
# Permitir explícitamente lo siguiente PMove
#
# Desactiva los pasos clave compatibles con PMove.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # MoveOn incluye pasos clave antes de PMove; MoveOff se apaga después de su finalización normal.
    # Estos son comandos secuenciales; una bandera desactivada no significa una parada de emergencia para todos los procedimientos.

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MoveOn incluye pasos clave antes de PMove; MoveOff se apaga después de su finalización normal.
- Estos son comandos secuenciales; una bandera desactivada no significa una parada de emergencia para todos los procedimientos.

### Desactive los pasos y elimine la ruta automática por separado

```vb
# Desactive los pasos y elimine la ruta automática por separado
#
# Desactiva los pasos clave compatibles con PMove.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # Los dos equipos controlan diferentes mecanismos de movimiento.
    # Move() lee la ruta automática; No lo consideres una prueba de MoveEnabled.

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los dos equipos controlan diferentes mecanismos de movimiento.
- Move() lee la ruta automática; No lo consideres una prueba de MoveEnabled.

---

[ru](API-UO-MoveOff) · [en](API-UO-MoveOff-en) · [uk](API-UO-MoveOff-uk) · [de](API-UO-MoveOff-de) · [fr](API-UO-MoveOff-fr) · [it](API-UO-MoveOff-it) · [es](API-UO-MoveOff-es) · [zh-tw](API-UO-MoveOff-zh-tw) · [ja](API-UO-MoveOff-ja) · [ko](API-UO-MoveOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
