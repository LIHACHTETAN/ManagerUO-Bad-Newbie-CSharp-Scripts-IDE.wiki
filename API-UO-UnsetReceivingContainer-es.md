# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra el contenedor de recepción guardado.

## Sintaxis exacta

```text
UO.UnsetReceivingContainer() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- UnsetReceivingContainer asigna ReceivingContainer=0. El siguiente Grab utiliza una mochila sin un propósito explícito. Los artículos no se transfieren.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. UnsetReceivingContainer

Borra el contenedor de recepción guardado.

UnsetReceivingContainer asigna ReceivingContainer=0. El siguiente Grab utiliza una mochila sin un propósito explícito. Los artículos no se transfieren.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer asigna ReceivingContainer=0. El siguiente Grab utiliza una mochila sin un propósito explícito. Los artículos no se transfieren.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UnsetReceivingContainer`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Borra el contenedor de recepción guardado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Borra el contenedor de recepción guardado.

    # Borra el contenedor de recepción guardado.
    UO.UnsetReceivingContainer()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Borra el contenedor de recepción guardado.

### Opción explícita

```vb
# Opción explícita
#
# Borra el contenedor de recepción guardado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # UnsetReceivingContainer asigna ReceivingContainer=0. Posterior Grab sin explícito
    # El destino utiliza una mochila. Los artículos no se transfieren.

    # UnsetReceivingContainer asigna ReceivingContainer=0. El siguiente Grab utiliza una mochila sin un propósito explícito. Los artículos no se transfieren.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- UnsetReceivingContainer asigna ReceivingContainer=0. El siguiente Grab utiliza una mochila sin un propósito explícito. Los artículos no se transfieren.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Borra el contenedor de recepción guardado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
