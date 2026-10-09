# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Carga macros y teclas de acceso rápido guardadas.

## Sintaxis exacta

```text
UO.LoadHotkeys() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- LoadHotkeys llama a _world.Macros.Load a través de Invoke. La tabla de macros actual se reemplaza con datos de perfil local.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Carga macros y teclas de acceso rápido guardadas.

LoadHotkeys llama a _world.Macros.Load a través de Invoke. La tabla de macros actual se reemplaza con datos de perfil local.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys llama a _world.Macros.Load a través de Invoke. La tabla de macros actual se reemplaza con datos de perfil local.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `LoadHotkeys`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Carga macros y teclas de acceso rápido guardadas.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Carga macros y teclas de acceso rápido guardadas.

    # Carga macros y teclas de acceso rápido guardadas.
    UO.LoadHotkeys()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Carga macros y teclas de acceso rápido guardadas.

### Opción explícita

```vb
# Opción explícita
#
# Carga macros y teclas de acceso rápido guardadas.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # LoadHotkeys llama a _world.Macros.Load a través de Invoke. Se reemplaza la tabla de macros actual.
    # datos del perfil local.

    # LoadHotkeys llama a _world.Macros.Load a través de Invoke. La tabla de macros actual se reemplaza con datos de perfil local.
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- LoadHotkeys llama a _world.Macros.Load a través de Invoke. La tabla de macros actual se reemplaza con datos de perfil local.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Carga macros y teclas de acceso rápido guardadas.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
