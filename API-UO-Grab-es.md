# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

## Sintaxis exacta

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## Parámetros

- `id` — Serial/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento se toma exactamente la unidad 1 de este artículo.
- `item` — Serial/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento se toma exactamente la unidad 1 de este artículo.
- `ObjID` — Serial/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento se toma exactamente la unidad 1 de este artículo.
- `amount` — En las formas 2..4, la cantidad es el primer argumento, luego item. 0 significa la pila completa según las reglas de MoveItem; no cambie el pedido con el formulario Grab(item).
- `Count` — En las formas 2..4, la cantidad es el primer argumento, luego item. 0 significa la pila completa según las reglas de MoveItem; no cambie el pedido con el formulario Grab(item).
- `container` — Sólo formularios 3/4: asignación explícita. Sin él: state.ReceivingContainer, si >0, en caso contrario, backpack. Las líneas self/my/backpack en el destino significan una mochila; ground - tierra.
- `timeout` — Sólo la forma 4, milisegundos. Enviado a CompactMoveItem en espera de confirmación; Las coordenadas ground se toman de self, contenedor - 0xFFFF/0xFFFF/0.

## Devuelve

Integer Boolean: 1 - se acepta la elección interactiva, o se acepta/confirma la transferencia según el formulario seleccionado; 0 - falla/artículo no adecuado. Un resultado sin argumentos no significa que el artículo ya haya sido transferido.

## Comportamiento

- CompactGrab conserva la forma histórica de la unidad Grab(item)=1. Los formularios sin timeout usan CompactMoveItem sin forzar una espera de confirmación; el formulario con timeout especifica wait=true.
- Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados. Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas drop.
- amount<=0 solicita toda la pila. Con timeout, un valor negativo pasa a 0 y se realiza al menos una comprobación local; entre comprobaciones se esperan 10 ms. El traslado parcial comprueba la reducción de cantidad del origen; el completo, el destino y, en el suelo, X/Y/Z. Son observaciones del mundo, no una nueva confirmación de protocolo correlacionada; un estado ya coincidente puede dar éxito inmediato. El timeout devuelve 0 aunque la solicitud ya se haya enviado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. CompactGrab

Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

CompactGrab conserva la forma histórica de la unidad Grab(item)=1. Los formularios sin timeout usan CompactMoveItem sin forzar una espera de confirmación; el formulario con timeout especifica wait=true.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab conserva la forma histórica de la unidad Grab(item)=1. Los formularios sin timeout usan CompactMoveItem sin forzar una espera de confirmación; el formulario con timeout especifica wait=true.

Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados. Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas drop.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados. Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas drop.

Integer Boolean: 1 - se acepta la elección interactiva, o se acepta/confirma la transferencia según el formulario seleccionado; 0 - falla/artículo no adecuado. Un resultado sin argumentos no significa que el artículo ya haya sido transferido.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 solicita toda la pila. Con timeout, un valor negativo pasa a 0 y se realiza al menos una comprobación local; entre comprobaciones se esperan 10 ms. El traslado parcial comprueba la reducción de cantidad del origen; el completo, el destino y, en el suelo, X/Y/Z. Son observaciones del mundo, no una nueva confirmación de protocolo correlacionada; un estado ya coincidente puede dar éxito inmediato. El timeout devuelve 0 aunque la solicitud ya se haya enviado.

amount<=0 solicita toda la pila. Con timeout, un valor negativo pasa a 0 y se realiza al menos una comprobación local; entre comprobaciones se esperan 10 ms. El traslado parcial comprueba la reducción de cantidad del origen; el completo, el destino y, en el suelo, X/Y/Z. Son observaciones del mundo, no una nueva confirmación de protocolo correlacionada; un estado ya coincidente puede dar éxito inmediato. El timeout devuelve 0 aunque la solicitud ya se haya enviado.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitForMoveConfirmation`.

Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados. Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas drop.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.
#
# Integer Boolean: 1 - selección interactiva aceptada, o transferencia aceptada/confirmada según
# forma seleccionada; 0 - falla/artículo no adecuado. Un resultado no concluyente no significa
# que el artículo ya ha sido transferido.

Sub Main()
    # Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

    # Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

### Opción explícita

```vb
# Opción explícita
#
# Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.
#
# Integer Boolean: 1 - selección interactiva aceptada, o transferencia aceptada/confirmada según
# forma seleccionada; 0 - falla/artículo no adecuado. Un resultado no concluyente no significa
# que el artículo ya ha sido transferido.

Sub Main()
    # CompactGrab conserva la forma histórica de la unidad Grab(item)=1. Formularios sin uso timeout
    # CompactMoveItem sin espera forzada de confirmación; el formulario con timeout especifica wait=true.

    # CompactGrab conserva la forma histórica de la unidad Grab(item)=1. Los formularios sin timeout usan CompactMoveItem sin forzar una espera de confirmación; el formulario con timeout especifica wait=true.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- CompactGrab conserva la forma histórica de la unidad Grab(item)=1. Los formularios sin timeout usan CompactMoveItem sin forzar una espera de confirmación; el formulario con timeout especifica wait=true.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.
#
# Integer Boolean: 1 - selección interactiva aceptada, o transferencia aceptada/confirmada según
# forma seleccionada; 0 - falla/artículo no adecuado. Un resultado no concluyente no significa
# que el artículo ya ha sido transferido.

Sub Main()
    # Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados.
    # Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos
    # no son coordenadas drop.

    # Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados. Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas drop.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Serial 0 da inmediatamente 0. MoveItem comprueba más a fondo los objetos no resueltos/inapropiados. Las reglas del servidor, stack amount y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas drop.

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
