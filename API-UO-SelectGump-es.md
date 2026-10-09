# UO.SelectGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Selecciona un servidor existente gump para llamadas posteriores.

## Sintaxis exacta

```text
UO.SelectGump(id:Any) -> Unit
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

#### 1. SelectGump

Selecciona un servidor existente gump para llamadas posteriores.

Bridge.SelectGump guarda _selectedServerGump. Si serial no coincide, toma el índice 0..count-1. No encontrado: el gump seleccionado se convierte en null y se muestra un mensaje.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SelectGump`.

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
        UO.SelectGump(0)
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
        UO.SelectGump(serial)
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
        UO.SelectGump(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Gump no se abre y no se envía ninguna respuesta al servidor. Los índices cambian cuando se abren/cierran ventanas; para la selección stable utilice el serial/id actual.

---

[ru](API-UO-SelectGump) · [en](API-UO-SelectGump-en) · [uk](API-UO-SelectGump-uk) · [de](API-UO-SelectGump-de) · [fr](API-UO-SelectGump-fr) · [it](API-UO-SelectGump-it) · [es](API-UO-SelectGump-es) · [zh-tw](API-UO-SelectGump-zh-tw) · [ja](API-UO-SelectGump-ja) · [ko](API-UO-SelectGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
