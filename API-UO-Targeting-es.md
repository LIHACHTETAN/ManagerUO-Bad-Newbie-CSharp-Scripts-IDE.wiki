# UO.Targeting

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si hay un cursor de selección de destino activo en el cliente.

## Sintaxis exacta

```text
UO.Targeting() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1 — TargetManager.IsTargeting instalado; 0: no hay ningún cursor activo. También se tiene en cuenta la mira local callback. Este no es serial ni el estado de la cola WaitTarget.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Lee el estado una vez; no espera a que aparezca el cursor.
- Para esperar una mira del servidor después de una acción del juego, use WaitForTarget. Para el resultado local ClientRequest* - WaitForClientTargetResponse.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IsTargeting

Comprueba si hay un cursor de selección de destino activo en el cliente.

Formularios registrados:
```text
UO.Targeting() -> Integer
```

Lee el estado una vez; no espera a que aparezca el cursor.

Fragmento probado C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsTargeting`.

#### 2. IsTargeting

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para esperar una mira del servidor después de una acción del juego, use WaitForTarget. Para el resultado local ClientRequest* - WaitForClientTargetResponse.

Fragmento probado C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsTargeting`.

Integer 1 — TargetManager.IsTargeting instalado; 0: no hay ningún cursor activo. También se tiene en cuenta la mira local callback. Este no es serial ni el estado de la cola WaitTarget.


## Ejemplos

### Mostrar estado

```vb
# Mostrar estado
#
# Comprueba si hay un cursor de selección de destino activo en el cliente.
#
# Integer 1 — TargetManager.IsTargeting instalado; 0: no hay ningún cursor activo. También se tiene en cuenta
# mira local callback. Este no es serial ni el estado de cola WaitTarget.

SUB Main()
    # No hay argumentos.
    # Salidas 1 o 0.

    UO.Print(STR(UO.Targeting()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- Salidas 1 o 0.

### Cancelar cursor abierto

```vb
# Cancelar cursor abierto
#
# Comprueba si hay un cursor de selección de destino activo en el cliente.
#
# Integer 1 — TargetManager.IsTargeting instalado; 0: no hay ningún cursor activo. También se tiene en cuenta
# mira local callback. Este no es serial ni el estado de cola WaitTarget.

SUB Main()
    # La condición es verificada por el cursor activo.
    # CancelTarget en este cliente también borra las respuestas preparadas.

    IF UO.Targeting() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La condición es verificada por el cursor activo.
- CancelTarget en este cliente también borra las respuestas preparadas.

### Después de solicitar una acción de juego

```vb
# Después de solicitar una acción de juego
#
# Comprueba si hay un cursor de selección de destino activo en el cliente.
#
# Integer 1 — TargetManager.IsTargeting instalado; 0: no hay ningún cursor activo. También se tiene en cuenta
# mira local callback. Este no es serial ni el estado de cola WaitTarget.

SUB Main()
    # UseSkill solicita una habilidad, WaitForTarget espera hasta que 3000 ms.
    # TargetToObject responde sólo al servidor activo target; cuando se agota el tiempo la rama no
    # está corriendo.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.Targeting() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- UseSkill solicita una habilidad, WaitForTarget espera hasta que 3000 ms.
- TargetToObject responde sólo al servidor activo target; Si hay un tiempo de espera, la rama no se ejecuta.

---

[ru](API-UO-Targeting) · [en](API-UO-Targeting-en) · [uk](API-UO-Targeting-uk) · [de](API-UO-Targeting-de) · [fr](API-UO-Targeting-fr) · [it](API-UO-Targeting-it) · [es](API-UO-Targeting-es) · [zh-tw](API-UO-Targeting-zh-tw) · [ja](API-UO-Targeting-ja) · [ko](API-UO-Targeting-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
