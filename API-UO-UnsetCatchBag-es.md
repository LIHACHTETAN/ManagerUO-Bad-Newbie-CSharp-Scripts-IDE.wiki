# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra el contenedor de recepción para Grab.

## Sintaxis exacta

```text
UO.UnsetCatchBag() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a UnsetReceivingContainer; bridge asigna ReceivingContainer=0. El siguiente Grab usa una mochila. Esto no es quitar la bolsa.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Borra el contenedor de recepción para Grab.

ExecuteLegacyManualAlias llama a UnsetReceivingContainer; bridge asigna ReceivingContainer=0. El siguiente Grab usa una mochila. Esto no es quitar la bolsa.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias llama a UnsetReceivingContainer; bridge asigna ReceivingContainer=0. El siguiente Grab usa una mochila. Esto no es quitar la bolsa.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UnsetReceivingContainer`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Borra el contenedor de recepción para Grab.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Borra el contenedor de recepción para Grab.

    # Borra el contenedor de recepción para Grab.
    UO.UnsetCatchBag()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Borra el contenedor de recepción para Grab.

### Opción explícita

```vb
# Opción explícita
#
# Borra el contenedor de recepción para Grab.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a UnsetReceivingContainer; bridge asigna
    # ReceivingContainer=0. El siguiente Grab usa una mochila. Esto no es quitar la bolsa.

    # ExecuteLegacyManualAlias llama a UnsetReceivingContainer; bridge asigna ReceivingContainer=0. El siguiente Grab usa una mochila. Esto no es quitar la bolsa.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a UnsetReceivingContainer; bridge asigna ReceivingContainer=0. El siguiente Grab usa una mochila. Esto no es quitar la bolsa.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Borra el contenedor de recepción para Grab.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
