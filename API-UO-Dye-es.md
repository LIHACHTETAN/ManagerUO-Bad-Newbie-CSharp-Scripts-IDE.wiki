# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Utiliza el elemento colorante transferido; con el segundo argumento, preestablece el objeto wait-target.

## Sintaxis exacta

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Parámetros

- `dyeObject` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.
- `target` — Objeto opcional/serial del siguiente objetivo. Sin el segundo argumento, no se fija un nuevo objetivo.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- La forma de dos argumentos primero llama a WaitTargetObject(target), luego a UseObject(dyeObject). La forma de un argumento sólo utiliza el sujeto. Esto es enviar acciones; El color, el derecho de coloración y el total los determina el servidor.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Utiliza el elemento colorante transferido; con el segundo argumento, preestablece el objeto wait-target. En esta etapa, se llaman `WaitTargetObject`, `UseObject`, `GetLastObject`. La forma de dos argumentos primero llama a WaitTargetObject(target), luego a UseObject(dyeObject). La forma de un argumento sólo utiliza el sujeto. Esto es enviar acciones; El color, el derecho de coloración y el total los determina el servidor.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

#### 3. WaitTargetObject

El método `WaitTargetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

#### 4. UseObject

El método `UseObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

#### 5. GetLastObject

El método `GetLastObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastObject`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Usar elemento colorante

```vb
# Usar elemento colorante
#
# Utiliza el elemento colorante transferido; con el segundo argumento, preestablece el objeto
# wait-target.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Una llamada de un argumento no especifica un objetivo.

    # Una llamada de un argumento no especifica un objetivo.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una llamada de un argumento no especifica un objetivo.

### Colorea el objetivo seleccionado

```vb
# Colorea el objetivo seleccionado
#
# Utiliza el elemento colorante transferido; con el segundo argumento, preestablece el objeto
# wait-target.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Target se coloca antes de hacer doble clic en dye.

    # Target se coloca antes de hacer doble clic en dye.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Target se coloca antes de hacer doble clic en dye.

### Nombres guardados

```vb
# Nombres guardados
#
# Utiliza el elemento colorante transferido; con el segundo argumento, preestablece el objeto
# wait-target.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El ejemplo utiliza los nombres guardados anteriormente dye y cloth.

    # El ejemplo utiliza los nombres guardados anteriormente dye y cloth.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El ejemplo utiliza los nombres guardados anteriormente dye y cloth.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
