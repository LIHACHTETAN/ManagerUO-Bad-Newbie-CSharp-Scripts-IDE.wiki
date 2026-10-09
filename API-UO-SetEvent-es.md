# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Activa o desactiva el seguimiento de los cambios en el estado del personaje y te permite seleccionar una reacción única o repetida. Por ejemplo, puedes cancelar el target restante una vez después de morir o recibir advertencias de baja resistencia. El controlador se especifica por separado de la condición; el script principal debería continuar ejecutando UO.Wait.

## Sintaxis exacta

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## Parámetros

- `name` — Una cadena con uno de cinco nombres: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. El caso no es importante; el prefijo ev es aceptable, por ejemplo evChangeMana. Se eliminan los espacios en blanco alrededor de los bordes. No existe un catálogo numérico de eventos; un nombre arbitrario no crea un nuevo evento.
- `nameValue` — Mismo nombre de evento que name; este es el nombre del primer parámetro en formato de cuatro argumentos, no un valor opcional.
- `stateValue` — True/1 activa la vigilancia, False/0 se da de baja. Pase valores booleanos sin comillas. En una conversión numérica, cualquier número entero distinto de cero incluye una observación. La desactivación no espera ni detiene un controlador que ya se está ejecutando.
- `repeatOrHandler` — El tercer argumento tiene dos propósitos. Una cadena no numérica y no vacía, como "OnManaChanged", especifica un controlador de repetición automática. Número/Boolean especifica repetición únicamente: False/0 — una operación, True/1 — repetición; no se asigna ningún controlador en este formulario. La cadena "1" también es numérica y no es el nombre del procedimiento. Para un controlador único, utilice cuatro argumentos.
- `repeatValue` — En un formulario con cuatro argumentos: False/0: elimina la suscripción después de la primera transición detectada, True/1: déjala para los próximos cambios. Una suscripción única también se cancela cuando no se encuentra el controlador o el administrador rechaza su lanzamiento; No confunda la detección de un evento con la finalización exitosa de un procedimiento.
- `subNameValue` — La cadena es el nombre del procedimiento accesible cargado SUB sin ningún argumento obligatorio, por ejemplo "OnHealthChanged". Se pasa el nombre, no la llamada entre paréntesis. Una cadena vacía/de espacios en blanco con stateValue=True permite la observación SIN un controlador. Para deshabilitarlo, pase stateValue=False. Se eliminan los prefijos compatibles válidos "exec " y "_exec "; Es preferible un nombre sencillo. El procedimiento debe estar presente en el script cargado, no ser Private, y pasar la prueba con éxito.

## Devuelve

Unit: sin valor. Llamar como línea separada, sin VAR result = y sin comparación con True/1. Completar el registro no confirma que se haya encontrado, iniciado o que el servidor haya realizado alguna acción. Si el nombre del procedimiento no se encuentra en el evento, la llamada no se produce.

## Comportamiento

- Dos argumentos: False desactiva el evento; True permite una observación repetible sin un controlador. Cualquier procedimiento con un nombre coincidente no se sustituye automáticamente. Este formulario no arroja ningún resultado y no reemplaza la verificación HP/Mana/Dead.
- Tres argumentos: una cadena no vacía, no reconocida como un número entero, tratada como un nombre de procedimiento e incluyendo repetición; El valor numérico/Boolean especifica repeat sin un controlador. Para un escenario de trabajo claro, pase el nombre SUB o utilice los cuatro argumentos.
- Los cuatro argumentos especifican explícitamente el nombre del evento, la habilitación, la repetición y el controlador. Ambos parámetros booleanos se escriben sin comillas. FALSE/0 = one-shot: la suscripción se cancela después de la primera transición detectada, no después de que finaliza el controlador.
- El nuevo registro de un evento reemplaza su configuración anterior y recuerda el estado actual como un nuevo punto de referencia. Las suscripciones SetEvent y SetEventProc a un nombre normalizado dentro de un script utilizan un registro y no se acumulan.
- ChangeHitPoints compara el HP self actual con la instantánea anterior; desencadena tanto al perder como al recuperar la salud. ChangeMana y ChangeStamina reaccionan de manera similar en ambas direcciones. No se trata sólo de daño, consumo de maná o fatiga.
- Death se activa cuando se realiza la transición vivo → muerto. Registrar un personaje ya muerto no llama inmediatamente al controlador; morir de nuevo después de la resurrección puede desencadenarlo nuevamente.
- SeeNewPlayer compara el conjunto de mobiles cargados, excluyendo 0 y self. El nombre no significa probar al jugador real: esto incluye NPC y criaturas. Uno o más serial nuevos por verificación provocan un intento de inicio. El regreso del mobile desaparecido del conjunto cargado también puede considerarse una nueva apariencia. ID no se pasa al controlador; los objetos necesarios deben encontrarse por separado.
- UO.Wait divide la espera en intervalos de hasta 25 ms y comprueba si hay eventos después de cada uno; Wait(0) también realiza una verificación. Se trata de sondear el estado disponible en lugar de interceptar cada paquete de red: es posible que se pierdan los cambios rápidos y las devoluciones entre comprobaciones. En un ciclo de cálculo sin UO.Wait o después de completar Main no hay un monitoreo constante.
- El controlador se inicia a través del administrador de procedimientos, por separado del Main en espera. No cuente con que se complete de forma sincrónica ni que comparta el VAR local. Reiniciar un procedimiento que ya se está ejecutando y configurarlo para que prohíba la superposición de procedimientos puede bloquear el inicio. Mantenga a los manejadores breves; Cuando la prohibición de procedimientos paralelos esté habilitada, verifique el estado directamente en el bucle principal.
- Una suscripción hace referencia a una instancia de un script en ejecución. Dispárelo en Main, quién lo creó: el comando del mismo nombre dentro de un controlador lanzado por separado cambiará sus propias suscripciones. Dar de baja el registro no detiene un controlador que ya se está ejecutando. Utilice TRY/FINALLY para salida normal o error manejable; Force Stop también detiene más sondeos de este script.
- Un nombre de evento desconocido que no esté vacío se rechaza con un mensaje del sistema al registrarse. Un nombre vacío no hace nada. La presencia de un controlador se comprueba sólo cuando se activa; Es mejor detectar un error en su nombre de antemano a través de SubExists y verificar el script en IDE.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. SetEvent

Normaliza los nombres y guarda la instantánea inicial a través de CaptureLegacyEventSnapshot.

Un evento no admitido no permanece activo; el nuevo controlador reemplaza al anterior con este nombre.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

Lee HP, mana, stamina, dead y mobiles cargado, excluyendo self y 0.

Crea valores iniciales para detectar cambios posteriores.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

Divide la espera en intervalos de hasta 25 ms. Después de cada llamada DispatchLegacyEvents; La espera cero también realiza una verificación.

El script le brinda al cliente la capacidad de actualizar el estado y manejar la cancelación.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

Compara la nueva imagen con la anterior. Para un grupo de mobiles nuevos, un serial nuevo es suficiente. Actualiza la instantánea y comprueba la presencia del procedimiento.

Cuando se detecta un cambio, llama a bridge.Exec(handler). No se pasan los parámetros del evento; la suscripción recurrente permanece.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

Encuentra el procedimiento cargado y se lo pasa al administrador.

Si no se encuentra el procedimiento, el lanzamiento no se produce.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

Comprueba disponibilidad, opciones, cancelación y límites de lanzamiento simultáneo.

Lanzar asíncrono; Unit no es una confirmación de que el controlador haya completado.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Los formularios con dos y tres argumentos se reducen a SetEvent(name, state, repeat, handler). Los ejemplos siguientes contienen todos los controladores y desactivan las suscripciones al salir.


## Ejemplos

### Cancelar target sin terminar una vez después de la muerte

```vb
SUB OnFirstDeath()
    # El controlador se ejecuta por separado y no recibe argumentos.
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True - habilitar; False - solo el primer cambio vivo -> muerto.
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # También es útil si no hubo fallecimiento: no dejamos activa la suscripción.
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La observación dura ocho segundos. Death no llama inmediatamente a un controlador para un personaje que ya está muerto. En este ejemplo ya no se procesa el segundo evento de muerte después de la resurrección.
- El controlador verifica el cursor activo del objetivo en el momento de la ejecución y solo entonces llama a CancelTarget. En este ejemplo, una cola preparada sin un cursor activo no se cancela. El script no resucita al personaje, no detiene todos los scripts y no finaliza Main. No ejecute el ejemplo si desea mantener el objetivo activo.

### Advertencia de resistencia repetida: forma corta

```vb
SUB OnFatigue()
    # Evento significa cualquier cambio y IF selecciona un valor bajo.
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # La cadena del tercer argumento especifica SUB; repetición habilitada.
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina y ChangeStamina son un nombre normalizado.
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 24 × 250 ms: seis segundos. 10 es nuestro umbral en el controlador, no el argumento adicional SetEvent. El aumento de resistencia también lo provoca el manejador, pero con un valor de 10 no se muestra el mensaje.
- True, "OnFatigue" se diferencia de True, True: esta última opción especifica la repetición sin procedimiento. El script no aumenta la resistencia ni cambia la velocidad del servidor.

### Cambiar de manejador de maná sin acumular suscripciones

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # En la segunda fase, sólo advertimos sobre un valor bajo.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # Reemplace el controlador; OnManaLog ya no se inicia.
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Durante los primeros dos segundos, cada cambio detectado activa OnManaLog. Durante los siguientes tres segundos, se utiliza OnLowMana. El registro de un segundo controlador no lo activa.
- La sustitución no interrumpe el antiguo procedimiento que ya está en marcha. Estos controladores cortos no utilizan variables locales Main. Si la imposición de procedimientos está prohibida, el administrador puede rechazar el lanzamiento; para este modo, verifique Mana directamente en Main.

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
