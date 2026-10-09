# UO.SaveHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda macros y teclas de acceso rápido.

## Sintaxis exacta

```text
UO.SaveHotkeys() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SaveHotkeys llama a _world.Macros.Save a través de Invoke. Se guarda la tabla de macros local del perfil actual.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Guarda macros y teclas de acceso rápido.

SaveHotkeys llama a _world.Macros.Save a través de Invoke. Se guarda la tabla de macros local del perfil actual.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SaveHotkeys

SaveHotkeys llama a _world.Macros.Save a través de Invoke. Se guarda la tabla de macros local del perfil actual.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SaveHotkeys`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Guarda macros y teclas de acceso rápido.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Guarda macros y teclas de acceso rápido.

    # Guarda macros y teclas de acceso rápido.
    UO.SaveHotkeys()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda macros y teclas de acceso rápido.

### Opción explícita

```vb
# Opción explícita
#
# Guarda macros y teclas de acceso rápido.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # SaveHotkeys llama a _world.Macros.Save a través de Invoke. Se guarda la tabla de macros local
    # perfil actual.

    # SaveHotkeys llama a _world.Macros.Save a través de Invoke. Se guarda la tabla de macros local del perfil actual.
    UO.Print(UO.ProfileName())
    UO.SaveHotkeys()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- SaveHotkeys llama a _world.Macros.Save a través de Invoke. Se guarda la tabla de macros local del perfil actual.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Guarda macros y teclas de acceso rápido.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.SaveHotkeys()
    UO.LoadHotkeys()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-SaveHotkeys) · [en](API-UO-SaveHotkeys-en) · [uk](API-UO-SaveHotkeys-uk) · [de](API-UO-SaveHotkeys-de) · [fr](API-UO-SaveHotkeys-fr) · [it](API-UO-SaveHotkeys-it) · [es](API-UO-SaveHotkeys-es) · [zh-tw](API-UO-SaveHotkeys-zh-tw) · [ja](API-UO-SaveHotkeys-ja) · [ko](API-UO-SaveHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
