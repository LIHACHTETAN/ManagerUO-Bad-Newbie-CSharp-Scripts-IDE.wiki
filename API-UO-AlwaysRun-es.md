# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o cambia la configuración de ejecución constante del perfil actual ClassicUO.

## Sintaxis exacta

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## Parámetros

- `enabled` — `0` desactiva la ejecución constante; cualquier valor distinto de cero lo activa.

## Devuelve

El formulario sin argumentos devuelve `1` si la configuración está habilitada; en caso contrario, `0`. El formulario con un argumento devuelve `Unit`.

## Comportamiento

- El valor se lee del perfil actual. La instalación cambia `AlwaysRun` y guarda el perfil actual. Sin un perfil activo, getter devuelve `0` y setter informa un error en el registro del cliente y no cambia la configuración.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. AlwaysRun

Lee o cambia la configuración de ejecución constante del perfil ClassicUO actual. En esta etapa se llama `AlwaysRun`. El valor se lee del perfil actual. La instalación cambia `AlwaysRun` y guarda el perfil actual. Sin un perfil activo, getter devuelve `0` y setter informa un error en el registro del cliente y no cambia la configuración.

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `AlwaysRun`.

#### 2. AlwaysRun

El método `AlwaysRun` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `AlwaysRun`.

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `AlwaysRun`.

#### 3. AlwaysRun

El método `AlwaysRun` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AlwaysRun`.

#### 4. AlwaysRun

El método `AlwaysRun` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AlwaysRun`.

Resumen del comando externo: el formulario sin argumentos devuelve `1` si la configuración está habilitada; en caso contrario, `0`. El formulario con un argumento devuelve `Unit`.


## Ejemplos

### Lea la configuración; 1 significa que la ejecución constante está habilitada.

```vb
# Lea la configuración; 1 significa que la ejecución constante está habilitada.
#
# Lee o cambia la configuración de ejecución constante del perfil actual ClassicUO.
#
# El formulario sin argumentos devuelve `1` si la configuración está habilitada; en caso
# contrario, `0`. El formulario con un argumento devuelve `Unit`.

SUB Main()
    # Lea la configuración; 1 significa que la ejecución constante está habilitada.

    # Lea la configuración; 1 significa que la ejecución constante está habilitada.
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Lea la configuración; 1 significa que la ejecución constante está habilitada.

### Habilite la ejecución constante y guarde la configuración del perfil actual.

```vb
# Habilite la ejecución constante y guarde la configuración del perfil actual.
#
# Lee o cambia la configuración de ejecución constante del perfil actual ClassicUO.
#
# El formulario sin argumentos devuelve `1` si la configuración está habilitada; en caso
# contrario, `0`. El formulario con un argumento devuelve `Unit`.

SUB Main()
    # Habilite la ejecución constante y guarde la configuración del perfil actual.

    # Habilite la ejecución constante y guarde la configuración del perfil actual.
    UO.AlwaysRun(1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Habilite la ejecución constante y guarde la configuración del perfil actual.

### Deshabilite la ejecución constante solo si está actualmente habilitada.

```vb
# Deshabilite la ejecución constante solo si está actualmente habilitada.
#
# Lee o cambia la configuración de ejecución constante del perfil actual ClassicUO.
#
# El formulario sin argumentos devuelve `1` si la configuración está habilitada; en caso
# contrario, `0`. El formulario con un argumento devuelve `Unit`.

SUB Main()
    # Deshabilite la ejecución constante solo si está actualmente habilitada.

    # Deshabilite la ejecución constante solo si está actualmente habilitada.
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Deshabilite la ejecución constante solo si está actualmente habilitada.

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
