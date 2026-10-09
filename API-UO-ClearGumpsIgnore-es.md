# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra ambos conjuntos de gump ID y gump serial runtime ignorados.

## Sintaxis exacta

```text
UO.ClearGumpsIgnore() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- No cierra las ventanas. Después de borrar, GetGumpInfo puede volver a devolver una instantánea del gump previamente ignorado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Borra ambos conjuntos de gump ID y gump serial runtime ignorados. El estado de `IgnoredGumpIds`, `IgnoredGumpSerials` es leído o modificado. No cierra las ventanas. Después de borrar, GetGumpInfo puede volver a devolver una instantánea del gump previamente ignorado.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Borra ambos conjuntos de gump ID y gump serial runtime ignorados.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borra ambos conjuntos de gump ID y gump serial runtime ignorados.

    # Borra ambos conjuntos de gump ID y gump serial runtime ignorados.
    UO.ClearGumpsIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borra ambos conjuntos de gump ID y gump serial runtime ignorados.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Borra ambos conjuntos de gump ID y gump serial runtime ignorados.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimine la regla de ignorar agregada.

    # Elimine la regla de ignorar agregada.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimine la regla de ignorar agregada.

### Relimpieza

```vb
# Relimpieza
#
# Borra ambos conjuntos de gump ID y gump serial runtime ignorados.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
