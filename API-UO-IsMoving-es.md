# UO.IsMoving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba el movimiento de tu personaje.

## Sintaxis exacta

```text
UO.IsMoving() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer Boolean (1/0): 1 - Pathfinder automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IsMoving

Comprueba el movimiento de tu personaje.

Formularios registrados:
```text
UO.IsMoving() -> Integer
```

Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.

Fragmento probado C#:
```csharp
public int IsMoving() => bridge.IsMoving();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsMoving`.

#### 2. IsMoving

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

Fragmento probado C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsMoving`.

Integer Boolean (1/0): 1 - Pathfinder automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.


## Ejemplos

### Comprueba tu propia condición

```vb
# Comprueba tu propia condición
#
# Comprueba el movimiento de tu personaje.
#
# Integer Boolean (1/0): 1 - Pathfinder automático está activo o todavía hay un carácter en la cola
# pasos; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de la meta y no
# número de pasos.

SUB Main()
    # Los paréntesis vacíos dicen self. active - número 1 o 0; El texto del mensaje sirve como ejemplo de procesamiento.
    # ramas.
    # 1: el Pathfinder automático está activo o todavía hay pasos en la cola del personaje; 0 - ambos
    # faltan o el personaje no está cargado. Esto no es una confirmación del logro de la meta o la cantidad.
    # pasos.

    VAR active = UO.IsMoving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los paréntesis vacíos dicen self. active - número 1 o 0; El texto del mensaje sirve como ejemplo de procesamiento de sucursales.
- 1: el Pathfinder automático está activo o todavía hay pasos en la cola del personaje; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de una meta o del número de pasos.

### Consultar según disponibilidad de personajes.

```vb
# Consultar según disponibilidad de personajes.
#
# Comprueba el movimiento de tu personaje.
#
# Integer Boolean (1/0): 1 - Pathfinder automático está activo o todavía hay un carácter en la cola
# pasos; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de la meta y no
# número de pasos.

SUB Main()
    # El comando no tiene ningún argumento de objeto: incluso después de Exists(self) solo lee el suyo propio.
    # condición.
    # Exists(self) verifica la carga de trabajo del jugador por separado del indicador solicitado. Entre cheques
    # el mundo puede cambiar.

    IF UO.Exists('self') THEN
        VAR state = UO.IsMoving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El comando no tiene ningún argumento de objeto: incluso después de Exists(self) solo lee su propio estado.
- Exists(self) verifica la carga de trabajo del jugador por separado del indicador solicitado. El mundo puede cambiar entre cheques.

### Note el cambio de estado sin esperas interminables

```vb
# Note el cambio de estado sin esperas interminables
#
# Comprueba el movimiento de tu personaje.
#
# Integer Boolean (1/0): 1 - Pathfinder automático está activo o todavía hay un carácter en la cola
# pasos; 0: faltan ambos o el personaje no está cargado. Esto no es una confirmación del logro de la meta y no
# número de pasos.

SUB Main()
    # Dos llamadas sin argumentos leen self; WAIT(500): pausa de medio segundo.
    # Se comparan dos instantáneas de banderas. Se pueden omitir las transiciones entre planos; esto no es una suscripción
    # para todos los eventos del servidor.

    VAR before = UO.IsMoving()
    WAIT(500)
    VAR after = UO.IsMoving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Dos llamadas sin argumentos leen self; WAIT(500): pausa de medio segundo.
- Se comparan dos instantáneas de banderas. Se pueden omitir las transiciones entre planos; no es una suscripción a todos los eventos del servidor.

---

[ru](API-UO-IsMoving) · [en](API-UO-IsMoving-en) · [uk](API-UO-IsMoving-uk) · [de](API-UO-IsMoving-de) · [fr](API-UO-IsMoving-fr) · [it](API-UO-IsMoving-it) · [es](API-UO-IsMoving-es) · [zh-tw](API-UO-IsMoving-zh-tw) · [ja](API-UO-IsMoving-ja) · [ko](API-UO-IsMoving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
