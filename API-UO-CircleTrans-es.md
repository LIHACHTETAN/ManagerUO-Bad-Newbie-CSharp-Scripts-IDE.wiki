# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o cambia la configuración del círculo de transparencia del perfil activo.

## Sintaxis exacta

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Parámetros

- `enabled` — Integer: 0 se desactiva, cualquier valor distinto de cero se activa. Sin argumento, la configuración es de sólo lectura.

## Devuelve

Sin argumento Integer 1/0; el formulario con un argumento devuelve Unit.

## Comportamiento

- La lectura en ausencia de un perfil da 0. Una entrada sin perfil imprime un error; si hay un perfil, cambia UseCircleOfTransparency y guarda el perfil. Esta es una personalización visual del cliente.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. CircleTrans

Lee o cambia la configuración del círculo de transparencia del perfil activo. En esta etapa se llama `CircleTrans`. La lectura en ausencia de un perfil da 0. Una entrada sin perfil imprime un error; si hay un perfil, cambia UseCircleOfTransparency y guarda el perfil. Esta es una personalización visual del cliente.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CircleTrans`.

#### 2. CircleTrans

El método `CircleTrans` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `CircleTrans`.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CircleTrans`.

#### 3. CircleTrans

El método `CircleTrans` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CircleTrans`.

#### 4. CircleTrans

El método `CircleTrans` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CircleTrans`.

Resultado del comando externo: Sin argumento Integer 1/0; el formulario con un argumento devuelve Unit.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Lee o cambia la configuración del círculo de transparencia del perfil activo.
#
# Sin argumento Integer 1/0; el formulario con un argumento devuelve Unit.

SUB Main()
    # La lectura no cambia el perfil.

    # La lectura no cambia el perfil.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La lectura no cambia el perfil.

### Habilitar transparencia

```vb
# Habilitar transparencia
#
# Lee o cambia la configuración del círculo de transparencia del perfil activo.
#
# Sin argumento Integer 1/0; el formulario con un argumento devuelve Unit.

SUB Main()
    # La grabación mantiene activado el círculo de transparencia.

    # La grabación mantiene activado el círculo de transparencia.
    UO.CircleTrans(1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La grabación mantiene activado el círculo de transparencia.

### Restaurar valor anterior

```vb
# Restaurar valor anterior
#
# Lee o cambia la configuración del círculo de transparencia del perfil activo.
#
# Sin argumento Integer 1/0; el formulario con un argumento devuelve Unit.

SUB Main()
    # La bandera guardada se restaura después de un cambio temporal de configuración.

    # La bandera guardada se restaura después de un cambio temporal de configuración.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La bandera guardada se restaura después de un cambio temporal de configuración.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
