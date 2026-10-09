# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Abre una ventana de registro de cliente local.

## Sintaxis exacta

```text
UO.ShowJournal() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Abre una ventana de registro de cliente local.

ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ShowJournal`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Abre una ventana de registro de cliente local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Abre una ventana de registro de cliente local.

    # Abre una ventana de registro de cliente local.
    UO.ShowJournal()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Abre una ventana de registro de cliente local.

### Opción explícita

```vb
# Opción explícita
#
# Abre una ventana de registro de cliente local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.
    # se envía.

    # ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ShowJournal llama a GameActions.OpenJournal(_world). Los registros no se borran y el texto no se envía al servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Abre una ventana de registro de cliente local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
