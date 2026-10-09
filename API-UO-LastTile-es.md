# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el último objetivo tile guardado.

## Sintaxis exacta

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Parámetros

- `index` — Opcional Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Fuera de rango: 0. Sin índice, se devuelve la fila de todo el registro.

## Devuelve

Sin argumentos String "graphic X Y Z" con campos decimales; con index - Integer de un campo. La entrada faltante/corta se rellena con ceros.

## Comportamiento

- NormalizeLastTile completa los campos faltantes hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una coordenada/graphic real o ningún campo.
- El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. LastTile

Lee el último objetivo tile guardado.

NormalizeLastTile completa los campos faltantes hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una coordenada/graphic real o ningún campo.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile completa los campos faltantes hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una coordenada/graphic real o ningún campo.

El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `NormalizeLastTile`.

#### 3. LastTile

El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.

Sin argumentos String "graphic X Y Z" con campos decimales; con index - Integer de un campo. La entrada faltante/corta se rellena con ceros.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `LastTile`.

El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee el último objetivo tile guardado.
#
# Sin argumentos String "graphic X Y Z" con campos decimales; con index - Integer de un campo.
# La entrada faltante/corta se rellena con ceros.

Sub Main()
    # Lee el último objetivo tile guardado.

    # Lee el último objetivo tile guardado.
    UO.Print(UO.LastTile())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el último objetivo tile guardado.

### Opción explícita

```vb
# Opción explícita
#
# Lee el último objetivo tile guardado.
#
# Sin argumentos String "graphic X Y Z" con campos decimales; con index - Integer de un campo.
# La entrada faltante/corta se rellena con ceros.

Sub Main()
    # NormalizeLastTile completa los campos faltantes hasta cuatro. La línea no contiene map/hue/serial.
    # El valor 0 puede significar una coordenada/graphic real o ningún campo.

    # NormalizeLastTile completa los campos faltantes hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una coordenada/graphic real o ningún campo.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- NormalizeLastTile completa los campos faltantes hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una coordenada/graphic real o ningún campo.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee el último objetivo tile guardado.
#
# Sin argumentos String "graphic X Y Z" con campos decimales; con index - Integer de un campo.
# La entrada faltante/corta se rellena con ceros.

Sub Main()
    # El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda.
    # WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.

    # El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El comando solo lee el objetivo tile guardado; no crea target y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de disponibilidad de registros separada.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
