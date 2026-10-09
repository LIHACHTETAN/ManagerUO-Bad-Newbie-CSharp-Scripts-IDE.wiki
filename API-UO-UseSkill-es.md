# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Le pide al servidor que use la habilidad por su nombre. Exactamente un parámetro: skillName. UO.UseSkill("Hiding") está intentando ocultar su propio personaje. Si la habilidad necesita un objetivo, selecciónelo con la mira del juego o con anticipación con un comando separado WaitTargetObject.

## Sintaxis exacta

```text
UO.UseSkill(skillName:String) -> Integer
```

## Parámetros

- `skillName` — La línea requerida es el nombre exacto en inglés de la habilidad, como "Hiding", "Anatomy" o "Meditation". El caso no es importante; los espacios y guiones bajos no se corrigen automáticamente. El número de habilidad, serial, self, la distancia, notoriety, maxZ y la espera no se transfieren aquí. [Todos los nombres](Skill-Catalog).

## Devuelve

Integer: 1/TRUE - el cliente aceptó la solicitud; 0/FALSE: nombre desconocido o error local. Esto no es un éxito de habilidad, un crecimiento de habilidad o una señal de sigilo. Para sigilo, lea Hidden(). Puede escribir IF UO.UseSkill("Hiding") THEN o comparar con 1/TRUE. Un argumento faltante o adicional es un error de llamada.

## Comportamiento

- Forma única: UO.UseSkill(skillName). No hay segundos parámetros ni posteriores. La búsqueda, el objetivo y la espera se realizan mediante otros comandos.
- Hiding y Meditation no requieren que se seleccione otro objeto. No prepares WaitTargetObject para ellos: la ráfaga restante puede responder a la vista del próximo forastero.
- Anatomy utiliza un alcance. Llame a UseSkill("Anatomy") y seleccione el personaje con el mouse. Para una respuesta automática, ejecute primero WaitTargetObject, luego UseSkill: de esta manera no se perderá la respuesta rápida del servidor.
- UseSkill no crea ni borra la cola target. Si preparó una respuesta, bórrela CancelWaitTarget en caso de falla/tiempo de espera. No ejecute otros escenarios de avistamiento al mismo tiempo.
- Poisoning, Provocation y otras habilidades de varios pasos requieren un procesamiento por separado de objetivos/herramientas adicionales. Un objeto preseleccionado no completa ninguna habilidad.
- El nombre en el diccionario no garantiza el uso sin herramienta. La minería requiere una herramienta; Los hechizos son lanzados por Cast. Las reglas y el éxito los determina el servidor.
- Una solicitud aceptada actualiza TicksSkill. El equipo no espera sigilo, efecto, aumento de habilidades o consumo de cola.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ConvertSkillName

Busca un nombre que no distingue entre mayúsculas y minúsculas en el diccionario integrado.

No convierte el número en título.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

Resuelve el nombre, llama a bridge y actualiza TicksSkill al aceptarlo.

No busca un carácter y no cambia target.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

Comprueba la conexión y pasa la solicitud GameActions.UseSkill a la transmisión del juego.

La aceptación no prueba el éxito en el servidor.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

A continuación se muestran escenarios independientes. UseSkill siempre recibe solo el nombre.


## Ejemplos

### Ocultar a través de Hiding

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # Un ejemplo de pausa, no un parámetro de habilidad.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Hiding es el único argumento. WAIT(1000) da tiempo para una respuesta; Hidden lee la bandera recibida. Devolver 1 de UseSkill no significa que hayas escapado.

### Anatomy con un objetivo preparado por separado

```vb
SUB Main()
    # Primero, selecciona el personaje deseado usando la vista del juego.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Anatomy es el único parámetro UseSkill; mobile se refiere a WaitTargetObject. ASC convierte la cadena hex GetSerial en un número para verificar el rango. 1500: milisegundos de espera en el ejemplo. Finally borra la cola restante; mira el resultado Anatomy en el juego.

### Meditation y monitoreo de maná

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # No interfiera con la meditación con el movimiento u otras actividades.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se llama a Meditation sin objetivo. before almacena el mismo maná, 2000 almacena el período de observación. El crecimiento de maná puede tener otras razones; Esto no es una prueba de meditación ni una promesa de un ritmo fijo de recuperación.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
