# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Especifica el contenedor de recepción para el futuro Grab.

## Sintaxis exacta

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Parámetros

- `id` — Opcional serial/alias. "my"/"backpack" - mochila actual. Un ID positivo se almacena sin comprobar su existencia; 0/negativo/sin argumento borra la configuración.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- La cadena está permitida GetObject, excepto my/backpack especial. Bridge.SetReceivingContainer asigna State.ReceivingContainer. El artículo no es transferido por esta llamada.
- Después de la limpieza, Grab usa una mochila sin un propósito explícito. Un ID positivo no confirma por sí solo que el contenedor esté cargado o sea accesible para el servidor.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetReceivingContainer

Especifica el contenedor de recepción para el futuro Grab.

La cadena está permitida GetObject, excepto my/backpack especial. Bridge.SetReceivingContainer asigna State.ReceivingContainer. El artículo no es transferido por esta llamada.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetReceivingContainer`.

#### 2. SetReceivingContainer

La cadena está permitida GetObject, excepto my/backpack especial. Bridge.SetReceivingContainer asigna State.ReceivingContainer. El artículo no es transferido por esta llamada.

Después de la limpieza, Grab usa una mochila sin un propósito explícito. Un ID positivo no confirma por sí solo que el contenedor esté cargado o sea accesible para el servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

Después de la limpieza, Grab usa una mochila sin un propósito explícito. Un ID positivo no confirma por sí solo que el contenedor esté cargado o sea accesible para el servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UnsetReceivingContainer`.

Después de la limpieza, Grab usa una mochila sin un propósito explícito. Un ID positivo no confirma por sí solo que el contenedor esté cargado o sea accesible para el servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Especifica el contenedor de recepción para el futuro Grab.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Especifica el contenedor de recepción para el futuro Grab.

    # Especifica el contenedor de recepción para el futuro Grab.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Especifica el contenedor de recepción para el futuro Grab.

### Opción explícita

```vb
# Opción explícita
#
# Especifica el contenedor de recepción para el futuro Grab.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La cadena está permitida GetObject, excepto my/backpack especial. Bridge.SetReceivingContainer
    # asigna State.ReceivingContainer. El artículo no es transferido por esta llamada.

    # La cadena está permitida GetObject, excepto my/backpack especial. Bridge.SetReceivingContainer asigna State.ReceivingContainer. El artículo no es transferido por esta llamada.
    UO.SetReceivingContainer()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La cadena está permitida GetObject, excepto my/backpack especial. Bridge.SetReceivingContainer asigna State.ReceivingContainer. El artículo no es transferido por esta llamada.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Especifica el contenedor de recepción para el futuro Grab.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Después de la limpieza, Grab usa una mochila sin un propósito explícito. El ID positivo por sí solo no lo es.
    # confirma que el contenedor está cargado o accesible para el servidor.

    # Después de la limpieza, Grab usa una mochila sin un propósito explícito. Un ID positivo no confirma por sí solo que el contenedor esté cargado o sea accesible para el servidor.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Después de la limpieza, Grab usa una mochila sin un propósito explícito. Un ID positivo no confirma por sí solo que el contenedor esté cargado o sea accesible para el servidor.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
