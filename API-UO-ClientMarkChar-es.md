# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Actualiza las etiquetas de cliente LastTarget y/o LastAttack.

## Sintaxis exacta

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Parámetros

- `actionIndex` — Integer: 1 - LastTarget; 2 - LastAttack; 3 - ambos. Otros valores imprimen un error.
- `id` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- ClientMarkChar modifica los objetivos guardados sin enviar un ataque ni responder al servidor target. Los comandos posteriores pueden usar la nueva etiqueta.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ClientMarkChar

Actualiza las etiquetas del cliente LastTarget y/o LastAttack. En esta etapa se llama `ClientMarkChar`. ClientMarkChar modifica los objetivos guardados sin enviar un ataque ni responder al servidor target. Los comandos posteriores pueden usar la nueva etiqueta.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ClientMarkChar`.

#### 2. ClientMarkChar

El método `ClientMarkChar` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClientMarkChar`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Actualización LastTarget

```vb
# Actualización LastTarget
#
# Actualiza las etiquetas de cliente LastTarget y/o LastAttack.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El objetivo guardado se convierte en tu propio personaje.

    # El objetivo guardado se convierte en tu propio personaje.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El objetivo guardado se convierte en tu propio personaje.

### Actualiza ambas etiquetas

```vb
# Actualiza ambas etiquetas
#
# Actualiza las etiquetas de cliente LastTarget y/o LastAttack.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El último destino se utiliza para ambas etiquetas de cliente.

    # El último destino se utiliza para ambas etiquetas de cliente.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El último destino se utiliza para ambas etiquetas de cliente.

### acción equivocada

```vb
# acción equivocada
#
# Actualiza las etiquetas de cliente LastTarget y/o LastAttack.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Cero no forma parte del conjunto de acciones y genera un mensaje de error.

    # Cero no forma parte del conjunto de acciones y genera un mensaje de error.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cero no forma parte del conjunto de acciones y genera un mensaje de error.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
