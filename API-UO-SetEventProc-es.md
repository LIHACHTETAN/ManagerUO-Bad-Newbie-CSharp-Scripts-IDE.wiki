# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Asigna un procedimiento que el cliente ejecutará cuando cambie un estado observado: por ejemplo, cuando se pierda salud, cambie maná o aparezca un nuevo mobile. Le permite separar la reacción del ciclo principal. El registro en sí no activa nada: el script principal debe continuar ejecutando UO.Wait para que el motor compare estados.

## Sintaxis exacta

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## Parámetros

- `Eventname` — Una cadena con uno de cinco nombres: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. El caso no es importante; el prefijo ev es aceptable, por ejemplo evChangeMana. Se eliminan los espacios en blanco alrededor de los bordes. No existe un catálogo numérico de eventos; un nombre arbitrario no crea un nuevo evento.
- `Procname` — La cadena es el nombre del procedimiento accesible cargado SUB sin ningún argumento obligatorio, por ejemplo "OnHealthChanged". Se pasa el nombre, no la llamada entre paréntesis. Una línea vacía o con espacios en blanco cancela esta suscripción. Se eliminan los prefijos compatibles válidos "exec " y "_exec "; Es preferible un nombre sencillo. El procedimiento debe estar presente en el script cargado, no ser Private, y pasar la prueba con éxito.

## Devuelve

Unit: sin valor. Llamar como línea separada, sin VAR result = y sin comparación con True/1. Completar el registro no confirma que se haya encontrado, iniciado o que el servidor haya realizado alguna acción. Si el nombre del procedimiento no se encuentra en el evento, la llamada no se produce.

## Comportamiento

- Ambos argumentos son necesarios. La suscripción es recurrente: los nuevos cambios detectados provocan nuevos intentos de lanzamiento. En un script en ejecución, se asigna un controlador a un nombre de evento normalizado; el nuevo registro lo reemplaza y actualiza la instantánea inicial. SetEventProc(event, "") se da de baja en el mismo script. Para una reacción única, utilice SetEvent(event, True, False, "Handler").
- ChangeHitPoints compara el HP self actual con la instantánea anterior; desencadena tanto al perder como al recuperar la salud. ChangeMana y ChangeStamina reaccionan de manera similar en ambas direcciones. No se trata sólo de daño, consumo de maná o fatiga.
- Death se activa cuando se realiza la transición vivo → muerto. Registrar un personaje ya muerto no llama inmediatamente al controlador; morir de nuevo después de la resurrección puede desencadenarlo nuevamente.
- SeeNewPlayer compara el conjunto de mobiles cargados, excluyendo 0 y self. El nombre no significa probar al jugador real: esto incluye NPC y criaturas. Uno o más serial nuevos por verificación provocan un intento de inicio. El regreso del mobile desaparecido del conjunto cargado también puede considerarse una nueva apariencia. ID no se pasa al controlador; los objetos necesarios deben encontrarse por separado.
- UO.Wait divide la espera en intervalos de hasta 25 ms y comprueba si hay eventos después de cada uno; Wait(0) también realiza una verificación. Se trata de sondear el estado disponible en lugar de interceptar cada paquete de red: es posible que se pierdan los cambios rápidos y las devoluciones entre comprobaciones. En un ciclo de cálculo sin UO.Wait o después de completar Main no hay un monitoreo constante.
- El controlador se inicia a través del administrador de procedimientos, por separado del Main en espera. No cuente con que se complete de forma sincrónica ni que comparta el VAR local. Reiniciar un procedimiento que ya se está ejecutando y configurarlo para que prohíba la superposición de procedimientos puede bloquear el inicio. Mantenga a los manejadores breves; Cuando la prohibición de procedimientos paralelos esté habilitada, verifique el estado directamente en el bucle principal.
- Una suscripción hace referencia a una instancia de un script en ejecución. Dispárelo en Main, quién lo creó: el comando del mismo nombre dentro de un controlador lanzado por separado cambiará sus propias suscripciones. Dar de baja el registro no detiene un controlador que ya se está ejecutando. Utilice TRY/FINALLY para salida normal o error manejable; Force Stop también detiene más sondeos de este script.
- Un nombre de evento desconocido que no esté vacío se rechaza con un mensaje del sistema al registrarse. Un nombre vacío no hace nada. La presencia de un controlador se comprueba sólo cuando se activa; Es mejor detectar un error en su nombre de antemano a través de SubExists y verificar el script en IDE.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Un Procname vacío provoca un disparo vía SetEvent. No vacío habilita una suscripción recurrente.

Devuelve Unit y no llama al controlador durante el registro.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

Normaliza los nombres y guarda la instantánea inicial a través de CaptureLegacyEventSnapshot.

Un evento no admitido no permanece activo; el nuevo controlador reemplaza al anterior con este nombre.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

Lee HP, mana, stamina, dead y mobiles cargado, excluyendo self y 0.

Crea valores iniciales para detectar cambios posteriores.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

Divide la espera en intervalos de hasta 25 ms. Después de cada llamada DispatchLegacyEvents; La espera cero también realiza una verificación.

El script le brinda al cliente la capacidad de actualizar el estado y manejar la cancelación.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

Compara la nueva imagen con la anterior. Para un grupo de mobiles nuevos, un serial nuevo es suficiente. Actualiza la instantánea y comprueba la presencia del procedimiento.

Cuando se detecta un cambio, llama a bridge.Exec(handler). No se pasan los parámetros del evento; la suscripción recurrente permanece.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

Encuentra el procedimiento cargado y se lo pasa al administrador.

Si no se encuentra el procedimiento, el lanzamiento no se produce.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

Comprueba disponibilidad, opciones, cancelación y límites de lanzamiento simultáneo.

Lanzar asíncrono; Unit no es una confirmación de que el controlador haya completado.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

A continuación se muestran guiones independientes con el cuerpo completo de los manipuladores, el tiempo de observación y la limpieza. Cargue un ejemplo completo; Los controladores deben estar visibles en la lista de procedimientos IDE.


## Ejemplos

### Supervise los cambios de estado durante 10 segundos

```vb
SUB OnHealthChanged()
    # Realizado por separado. Volvemos a leer HP, no se reciben argumentos.
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 40 en el controlador es el umbral que seleccionamos, no un parámetro de evento.
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = 10 segundos de observación.
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ChangeHitPoints observa HP de su personaje. OnHealthChanged: nombre SUB debajo/arriba de Main en el mismo archivo cargado. UO.Wait sirve eventos; un segundo argumento vacío desactiva la repetición.
- El cuidador sólo avisa y no selecciona automáticamente el tratamiento. Al cambiar HP 60 → 50 → 70 se realizan dos reacciones; Este no es un contador de visitas.

### Controla tu maná y resistencia durante la preparación.

```vb
SUB OnManaChanged()
    # El propio umbral del guión no garantiza la posibilidad de ningún reparto.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # Eliminamos ambas suscripciones del mismo Main.
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- evChangeMana y ChangeMana son un solo evento. Hay dos suscripciones independientes y dos manejadores diferentes, no dos manejadores con el mismo nombre. Los umbrales 20 y 10 se pueden cambiar.
- La espera dura 5 segundos. También se detecta la recuperación de recursos, pero IF no emite una advertencia cuando el valor ya está por encima del umbral.

### Observe el nuevo mobiles, luego desactive el monitoreo

```vb
SUB OnMobileAppeared()
    # Este no es necesariamente un jugador ni necesariamente un oponente.
    # Obtenemos la lista actual; no es una lista sólo de los nuevos.
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # Esperamos un segundo más: esta suscripción ya no ejecuta el controlador.
    UO.Wait(1000)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- SeeNewPlayer detecta la aparición de serial en el conjunto cargado mobiles, incluido NPC. Cargar cinco criaturas a la vez no garantiza cinco invocaciones.
- GetMobiles(): lectura separada del conjunto actual, no ID del evento. Para seleccionar un enemigo se necesitan condiciones explícitas; el ejemplo no ataca intencionalmente a nadie.

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
