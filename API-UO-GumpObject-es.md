# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Selecciona un servidor existente gump para llamadas posteriores.

## Sintaxis exacta

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## Parámetros

- `id` — Integer: Coincide primero con LocalSerial o ServerSerial, luego con el índice cero en la lista actual gumps. Estos no son botones ID.
- `gumpId` — Integer: Coincide primero con LocalSerial o ServerSerial, luego con el índice cero en la lista actual gumps. Estos no son botones ID.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.
- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para la selección stable utilice el serial/id actual.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Selecciona un servidor existente gump para llamadas posteriores.

Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SelectGump`.

Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para la selección stable utilice el serial/id actual.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Selecciona un servidor existente gump para llamadas posteriores.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Selecciona un servidor existente gump para llamadas posteriores.

    # Selecciona un servidor existente gump para llamadas posteriores.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Selecciona un servidor existente gump para llamadas posteriores.

### Opción explícita

```vb
# Opción explícita
#
# Selecciona un servidor existente gump para llamadas posteriores.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice.
    # 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

    # Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Selecciona un servidor existente gump para llamadas posteriores.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian al abrir/cerrar
    # ventanas; para la selección stable utilice el serial/id actual.

    # Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para la selección stable utilice el serial/id actual.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para la selección stable utilice el serial/id actual.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
