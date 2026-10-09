# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Coloca un objetivo de objeto en espera y envía un hechizo por nombre o número ID.

## Sintaxis exacta

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## Parámetros

- `SpellName` — String con el nombre del hechizo, incluyendo underscore en lugar de un espacio, o el numérico ID para bridge.Cast.
- `ObjID` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.

## Devuelve

Integer/resultado lógico 1 - el cliente aceptó la solicitud Cast; 0: solicitud rechazada. El servidor no confirma el éxito del hechizo.

## Comportamiento

- La forma de cadena pasa por CastAtTarget; la forma numérica pone WaitTargetObject, luego bridge.Cast. Si Cast falla, el objetivo pendiente se cancela. Tras la aceptación, ticksSpell se actualiza.
- Bridge rechaza spellId no positivo, sin conexión y con carácter inactivo. El cronómetro marca el envío, no el final del reparto; el resultado del impacto sobre el objeto depende del servidor.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Coloca un objetivo de objeto en espera y envía un hechizo por nombre o número ID. En esta etapa, se llama a `Cast`, `CancelTarget`. La forma de cadena pasa por CastAtTarget; la forma numérica pone WaitTargetObject, luego bridge.Cast. Si Cast falla, el objetivo pendiente se cancela. Tras la aceptación, ticksSpell se actualiza. Bridge rechaza spellId no positivo, sin conexión y con carácter inactivo. El cronómetro marca el envío, no el final del reparto; el resultado del impacto sobre el objeto depende del servidor.

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

El método `CastAtTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Cast`.

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CastAtTarget`.

#### 3. CastAtTarget

El método `CastAtTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `Cast`, `CancelTarget`.

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CastAtTarget`.

#### 4. Timer

El método `Timer` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Timer`.

#### 5. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 6. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `WaitTargetObject`.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 7. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 8. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `WaitTargetObject`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 9. Cast

El método `Cast` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Cast`.

#### 10. CancelTarget

El método `CancelTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelTarget`.

#### 11. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

#### 12. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

Resultado del comando externo: Integer/resultado lógico 1 - el cliente aceptó la solicitud Cast; 0: solicitud rechazada. El servidor no confirma el éxito del hechizo.


## Ejemplos

### Date un capricho

```vb
# Date un capricho
#
# Coloca un objetivo de objeto en espera y envía un hechizo por nombre o número ID.
#
# Integer/resultado lógico 1 - el cliente aceptó la solicitud Cast; 0: solicitud rechazada. El
# servidor no confirma el éxito del hechizo.

SUB Main()
    # Heal convierte a self en el objetivo del siguiente cursor del servidor.

    # Heal convierte a self en el objetivo del siguiente cursor del servidor.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Heal convierte a self en el objetivo del siguiente cursor del servidor.

### Numérico ID

```vb
# Numérico ID
#
# Coloca un objetivo de objeto en espera y envía un hechizo por nombre o número ID.
#
# Integer/resultado lógico 1 - el cliente aceptó la solicitud Cast; 0: solicitud rechazada. El
# servidor no confirma el éxito del hechizo.

SUB Main()
    # La forma numérica pasa ID 4 al cliente; 1 significa enviar una solicitud.

    # La forma numérica pasa ID 4 al cliente; 1 significa enviar una solicitud.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La forma numérica pasa ID 4 al cliente; 1 significa enviar una solicitud.

### Verificar objeto seleccionado

```vb
# Verificar objeto seleccionado
#
# Coloca un objetivo de objeto en espera y envía un hechizo por nombre o número ID.
#
# Integer/resultado lógico 1 - el cliente aceptó la solicitud Cast; 0: solicitud rechazada. El
# servidor no confirma el éxito del hechizo.

SUB Main()
    # La verificación de existencia local ayuda a evitar el uso de lasttarget faltante.

    # La verificación de existencia local ayuda a evitar el uso de lasttarget faltante.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La verificación de existencia local ayuda a evitar el uso de lasttarget faltante.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
