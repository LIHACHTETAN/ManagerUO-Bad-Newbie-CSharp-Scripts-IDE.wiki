# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda el perfil actual ClassicUO.

## Sintaxis exacta

```text
UO.SaveConfig() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invoke. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SaveConfig

Guarda el perfil actual ClassicUO.

SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invoke. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SaveConfig`.

#### 2. SaveConfig

SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invoke. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SaveConfig`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Guarda el perfil actual ClassicUO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Guarda el perfil actual ClassicUO.

    # Guarda el perfil actual ClassicUO.
    UO.SaveConfig()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda el perfil actual ClassicUO.

### Opción explícita

```vb
# Opción explícita
#
# Guarda el perfil actual ClassicUO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invoke. El comando escribe
    # configuración de perfil local; el camino se toma desde ProfileManager.

    # SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invoke. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invoke. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Guarda el perfil actual ClassicUO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
