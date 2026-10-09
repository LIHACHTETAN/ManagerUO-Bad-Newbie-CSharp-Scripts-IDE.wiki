# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la presencia del grupo actual según el estado Party del cliente.

## Sintaxis exacta

```text
UO.InParty() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1: en Party se conoce un líder distinto de cero, serial. Integer 0: no hay líder. Este no es el número de participantes ni el índice de su propio personaje en la lista.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- Este cliente busca Party.Leader, no solo el número de líneas de lista que no están vacías. Si se acepta la invitación, el estado cambiará después de la actualización del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba la presencia del grupo actual según el estado Party del cliente.

Formularios registrados:
```text
UO.InParty() -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. InParty

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `InParty`.

Integer 1: en Party se conoce un líder distinto de cero, serial. Integer 0: no hay líder. Este no es el número de participantes ni el índice de su propio personaje en la lista.


## Ejemplos

### Secuencia de comandos de rama basada en la disponibilidad del grupo

```vb
# Secuencia de comandos de rama basada en la disponibilidad del grupo
#
# Comprueba la presencia del grupo actual según el estado Party del cliente.
#
# Integer 1: en Party se conoce un líder distinto de cero, serial. Integer 0: no hay líder. este no es un numero
# participantes y no el índice de su propio personaje en la lista.

SUB Main()
    # No hay argumentos. El grupo del personaje actual está marcado.
    # El equipo no crea un grupo y no acepta la invitación.

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. El grupo del personaje actual está marcado.
- El equipo no crea un grupo y no acepta la invitación.

### Guardar estado una vez

```vb
# Guardar estado una vez
#
# Comprueba la presencia del grupo actual según el estado Party del cliente.
#
# Integer 1: en Party se conoce un líder distinto de cero, serial. Integer 0: no hay líder. este no es un numero
# participantes y no el índice de su propio personaje en la lista.

SUB Main()
    # inParty: Boolean numérico, no el número de participantes.
    # La reutilización de una variable no vuelve a leer el grupo modificado.

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- inParty: Boolean numérico, no el número de participantes.
- La reutilización de una variable no vuelve a leer el grupo modificado.

### Espere la actualización no más que unas pocas comprobaciones.

```vb
# Espere la actualización no más que unas pocas comprobaciones.
#
# Comprueba la presencia del grupo actual según el estado Party del cliente.
#
# Integer 1: en Party se conoce un líder distinto de cero, serial. Integer 0: no hay líder. este no es un numero
# participantes y no el índice de su propio personaje en la lista.

SUB Main()
    # No más de 10 pausas durante 200 ms; El ciclo está limitado a aproximadamente dos segundos más la ejecución del comando.
    # Esperar no envía invitaciones ni garantiza la membresía en el grupo.

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No más de 10 pausas durante 200 ms; El ciclo está limitado a aproximadamente dos segundos más la ejecución del comando.
- Esperar no envía invitaciones ni garantiza la membresía en el grupo.

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
