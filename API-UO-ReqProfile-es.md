# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime el conocido texto de caracteres profile.

## Sintaxis exacta

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Parámetros

- `mobile` — Opcional serial/alias. Sin argumento - "lasttarget". Este no es un perfil de configuración local de ClassicUO.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a GetProfile, luego a SystemMessage. Bridge.GetProfile envía RequestProfile, luego verifica CharacterPanels.Profile.CurrentText por hasta 3 segundos con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con timeout muestra un mensaje y da una línea vacía. Este comando imprime el texto pero no lo devuelve.
- Para el valor String utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Imprime el conocido texto de caracteres profile.

ExecuteLegacyManualAlias llama a GetProfile, luego a SystemMessage. Bridge.GetProfile envía RequestProfile, luego verifica CharacterPanels.Profile.CurrentText por hasta 3 segundos con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con timeout muestra un mensaje y da una línea vacía. Este comando imprime el texto pero no lo devuelve.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias llama a GetProfile, luego a SystemMessage. Bridge.GetProfile envía RequestProfile, luego verifica CharacterPanels.Profile.CurrentText por hasta 3 segundos con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con timeout muestra un mensaje y da una línea vacía. Este comando imprime el texto pero no lo devuelve.

Para el valor String utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetProfile`.

#### 3. GetProfile

Para el valor String utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetProfile`.

Para el valor String utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Imprime el conocido texto de caracteres profile.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Imprime el conocido texto de caracteres profile.

    # Imprime el conocido texto de caracteres profile.
    UO.ReqProfile()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Imprime el conocido texto de caracteres profile.

### Opción explícita

```vb
# Opción explícita
#
# Imprime el conocido texto de caracteres profile.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a GetProfile, luego a SystemMessage. Bridge.GetProfile
    # envía RequestProfile, luego hasta 3 segundos verifica CharacterPanels.Profile.CurrentText con
    # pausa 25 ms. El texto ya existente se puede devolver inmediatamente; cuando timeout muestra un mensaje y da
    # línea vacía. Este comando imprime el texto pero no lo devuelve.

    # ExecuteLegacyManualAlias llama a GetProfile, luego a SystemMessage. Bridge.GetProfile envía RequestProfile, luego verifica CharacterPanels.Profile.CurrentText por hasta 3 segundos con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con timeout muestra un mensaje y da una línea vacía. Este comando imprime el texto pero no lo devuelve.
    UO.ReqProfile("self")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a GetProfile, luego a SystemMessage. Bridge.GetProfile envía RequestProfile, luego verifica CharacterPanels.Profile.CurrentText por hasta 3 segundos con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con timeout muestra un mensaje y da una línea vacía. Este comando imprime el texto pero no lo devuelve.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Imprime el conocido texto de caracteres profile.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Para el valor String utilice UO.GetProfile. La presencia de texto no es evidencia.
    # cambio de nombre exitoso o estado del personaje.

    # Para el valor String utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Para el valor String utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
