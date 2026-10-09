# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Restablece el perfil activo a los valores predeterminados.

## Sintaxis exacta

```text
UO.ResetProfile() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ResetProfile llama a ProfileManager.ResetCurrentProfileToDefault; si no hay ningún perfil activo, se muestra un error. Cambia la configuración local, por lo que los valores de usuario guardados pueden perderse.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Restablece el perfil activo a los valores predeterminados.

ResetProfile llama a ProfileManager.ResetCurrentProfileToDefault; si no hay ningún perfil activo, se muestra un error. Cambia la configuración local, por lo que los valores de usuario guardados pueden perderse.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile llama a ProfileManager.ResetCurrentProfileToDefault; si no hay ningún perfil activo, se muestra un error. Cambia la configuración local, por lo que los valores de usuario guardados pueden perderse.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ResetProfile`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Restablece el perfil activo a los valores predeterminados.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Restablece el perfil activo a los valores predeterminados.

    # Restablece el perfil activo a los valores predeterminados.
    UO.ResetProfile()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Restablece el perfil activo a los valores predeterminados.

### Opción explícita

```vb
# Opción explícita
#
# Restablece el perfil activo a los valores predeterminados.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ResetProfile llama a ProfileManager.ResetCurrentProfileToDefault; si no hay ningún perfil activo,
    # se muestra un error. Cambia la configuración local, por lo que guarda los valores del usuario.
    # puede perderse.

    # ResetProfile llama a ProfileManager.ResetCurrentProfileToDefault; si no hay ningún perfil activo, se muestra un error. Cambia la configuración local, por lo que los valores de usuario guardados pueden perderse.
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ResetProfile llama a ProfileManager.ResetCurrentProfileToDefault; si no hay ningún perfil activo, se muestra un error. Cambia la configuración local, por lo que los valores de usuario guardados pueden perderse.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Restablece el perfil activo a los valores predeterminados.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
