# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la máscara de bits Entity.Flags de un objeto conocido local.

## Sintaxis exacta

```text
UO.GetFlags(id:Any) -> Integer
```

## Parámetros

- `id` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.

## Devuelve

Integer-Entity.Flags original. Desconocido/faltante Entity devuelve 0; es una máscara, no un resultado lógico.

## Comportamiento

- GetObject resuelve el enlace, luego bridge.World.Get lee Entity.Flags en la transmisión del juego. Un valor nulo podría significar un objeto sin banderas ni modelo; Exists separa estos casos. El comando no solicita una actualización de estado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetFlags

Lee la máscara de bits Entity.Flags de un objeto conocido local. En esta etapa se llama `GetFlags`. GetObject resuelve el enlace, luego bridge.World.Get lee Entity.Flags en la transmisión del juego. Un valor nulo podría significar un objeto sin banderas ni modelo; Exists separa estos casos. El comando no solicita una actualización de estado.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetFlags`.

#### 2. GetFlags

El método `GetFlags` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetFlags`.

Resultado del comando externo: Integer - Entity.Flags original. Desconocido/faltante Entity devuelve 0; es una máscara, no un resultado lógico.


## Ejemplos

### Marcate a ti mismo

```vb
# Marcate a ti mismo
#
# Lee la máscara de bits Entity.Flags de un objeto conocido local.
#
# Integer-Entity.Flags original. Desconocido/faltante Entity devuelve 0; es una máscara, no un
# resultado lógico.

SUB Main()
    # Se muestra la máscara del personaje actual.

    # Se muestra la máscara del personaje actual.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se muestra la máscara del personaje actual.

### Banderas de objetivos conocidos

```vb
# Banderas de objetivos conocidos
#
# Lee la máscara de bits Entity.Flags de un objeto conocido local.
#
# Integer-Entity.Flags original. Desconocido/faltante Entity devuelve 0; es una máscara, no un
# resultado lógico.

SUB Main()
    # La verificación Exists distingue el modelo que falta.

    # La verificación Exists distingue el modelo que falta.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La verificación Exists distingue el modelo que falta.

### Falta serial

```vb
# Falta serial
#
# Lee la máscara de bits Entity.Flags de un objeto conocido local.
#
# Integer-Entity.Flags original. Desconocido/faltante Entity devuelve 0; es una máscara, no un
# resultado lógico.

SUB Main()
    # Un serial nulo normalmente no coincide con Entity y devuelve 0.

    # Un serial nulo normalmente no coincide con Entity y devuelve 0.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un serial nulo normalmente no coincide con Entity y devuelve 0.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
