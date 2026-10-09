# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita el uso de un hechizo por su nombre. Exactamente un parámetro: spellName, por ejemplo UO.Cast("Heal"). El objetivo se selecciona por separado: con el mouse usando la mira que aparece o mediante WaitTargetObject frente a Cast. Aceptar una solicitud no confirma un efecto exitoso.

## Sintaxis exacta

```text
UO.Cast(spellName:String) -> Integer
```

## Parámetros

- `spellName` — La línea requerida es el nombre en inglés del hechizo entre comillas: "Heal", "Cure", "Greater Heal". Los nombres no se traducen junto con la interfaz. El diccionario también reconoce alias integrados y deletrea palabras. El ID numérico, incluida la cadena "29", target, la distancia, notoriety, maxZ y la espera, no son parámetros de Cast. [Todos los nombres y escuelas](Spell-Catalog).

## Devuelve

Integer: 1/TRUE - el cliente aceptó la solicitud; 0/FALSE: el nombre no se reconoce o la solicitud se rechazó localmente. Puede escribir IF UO.Cast("Heal") THEN o comparar con 1/TRUE. Estos no son hechizos ID ni pruebas de curación/daño. Un argumento faltante o adicional provoca un error. El comando no espera apuntar y completar el hechizo.

## Comportamiento

- Forma única: UO.Cast(spellName). No hay argumentos segundos ni posteriores. La búsqueda de un objetivo, la preparación de una respuesta, la espera y la limpieza se realizan mediante comandos separados.
- Para seleccionar manualmente, borre su cola CancelWaitTarget anterior, llame a Cast y haga clic en el objeto deseado con la mira. El propio Cast no borra la cola: el script podría haberlo preparado con antelación.
- Para un objetivo automático, primero llame a WaitTargetObject(serial/alias), luego a Cast(name). Esta orden le permite responder al objetivo rápido del servidor. Para hechizos sin alcance, no prepares una respuesta.
- El servidor determina la disponibilidad, los recursos, el objetivo válido, el alcance y el efecto del hechizo. Un resultado positivo sólo confirma la aceptación local de la solicitud.
- La cola preparada puede permanecer desatendida si falla el servidor. Elimínelo CancelWaitTarget después de una espera limitada o una falla local. No ejecute otros scripts en paralelo con target.
- Una solicitud aceptada actualiza TicksSpell. Cast no espera la animación, curación o modificación de HP. El catálogo ID explica el protocolo interno, pero no reemplaza el nombre en el argumento.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. Cast

Rechaza la designación numérica en lugar del nombre y llama a CastCore.

Devuelve 1/0; Los parámetros target no están registrados.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Resuelve nombres/alias en libros de clientes y diccionario integrado.

El ID interno se utiliza al enviar.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Llama a bridge.Cast y actualiza TicksSpell al momento de la aceptación.

La cola del objetivo no cambia.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Comprueba ID, conexión y muerte, transfiere CastSpell a la transmisión del juego.

Aceptar una solicitud no confirma el efecto.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject a continuación es una función personalizada completa. Tiene sus propios parámetros y UO.Cast solo tiene un nombre dentro.


## Ejemplos

### Cure: seleccione el objetivo con el mouse

```vb
SUB Main()
    # Cure es el único argumento para Cast. Después del lanzamiento, selecciona el personaje con la vista del juego. Comprueba el fallo del servidor y el resultado del juego.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cure es el único argumento para Cast. Después del lanzamiento, selecciona el personaje con la vista del juego. Comprueba el fallo del servidor y el resultado del juego.

### Heal: objetivo separado para ti

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # El objetivo se establece mediante otro comando antes de la solicitud de lanzamiento.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- self — argumento WaitTargetObject; Heal es el único argumento de Cast. 3000: tres segundos para el alcance en este ejemplo, no es garantía de finalización del tratamiento. Finally elimina la respuesta restante incluso si falla.

### Función completa para aliado seleccionado

```vb
SUB Main()
    # Primero, selecciona el personaje que vas a curar.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- spellName, target, cleanupDelayMs: parámetros de su función CastAtObject, sin sobrecargar UO.Cast. Internamente, Cast sólo acepta spellName. ASC convierte la cadena ID en un número; 4000: retraso en el borrado de la cola. TRUE significa aceptación de la solicitud, no éxito del tratamiento.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
