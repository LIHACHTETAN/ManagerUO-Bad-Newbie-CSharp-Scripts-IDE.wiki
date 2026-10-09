# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara el objetivo del personaje y usa el objeto.

## Sintaxis exacta

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## Parámetros

- `ItemSerial` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `TargetSerial` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteClientApiCompatibility primero llama a bridge.WaitTargetObject(TargetSerial), luego a bridge.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas directas a bridge no actualizan runtime TicksTarget/TicksUse.
- No verifica el tipo de objetivo/elemento y no espera a cursor. La preparación del objetivo antes de su uso evita que se pierda un target que llega rápidamente, pero el servidor aún determina la validez de la acción.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Prepara el objetivo del personaje y usa el objeto.

ExecuteClientApiCompatibility primero llama a bridge.WaitTargetObject(TargetSerial), luego a bridge.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas directas a bridge no actualizan runtime TicksTarget/TicksUse.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility primero llama a bridge.WaitTargetObject(TargetSerial), luego a bridge.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas directas a bridge no actualizan runtime TicksTarget/TicksUse.

No verifica el tipo de objetivo/elemento y no espera a cursor. La preparación del objetivo antes de su uso evita que se pierda un target que llega rápidamente, pero el servidor aún determina la validez de la acción.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

#### 3. UseObject

No verifica el tipo de objetivo/elemento y no espera a cursor. La preparación del objetivo antes de su uso evita que se pierda un target que llega rápidamente, pero el servidor aún determina la validez de la acción.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

No verifica el tipo de objetivo/elemento y no espera a cursor. La preparación del objetivo antes de su uso evita que se pierda un target que llega rápidamente, pero el servidor aún determina la validez de la acción.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Prepara el objetivo del personaje y usa el objeto.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Prepara el objetivo del personaje y usa el objeto.

    # Prepara el objetivo del personaje y usa el objeto.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Prepara el objetivo del personaje y usa el objeto.

### Opción explícita

```vb
# Opción explícita
#
# Prepara el objetivo del personaje y usa el objeto.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteClientApiCompatibility primero llama a bridge.WaitTargetObject(TargetSerial), luego
    # bridge.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas directas bridge no son
    # actualizar runtime TicksTarget/TicksUse.

    # ExecuteClientApiCompatibility primero llama a bridge.WaitTargetObject(TargetSerial), luego a bridge.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas directas a bridge no actualizan runtime TicksTarget/TicksUse.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility primero llama a bridge.WaitTargetObject(TargetSerial), luego a bridge.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas directas a bridge no actualizan runtime TicksTarget/TicksUse.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Prepara el objetivo del personaje y usa el objeto.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No verifica el tipo de objetivo/elemento y no espera a cursor. Preparar el objetivo antes de su uso.
    # impide pasar un target que llegó rápidamente, pero el servidor aún determina la validez
    # acciones.

    # No verifica el tipo de objetivo/elemento y no espera a cursor. La preparación del objetivo antes de su uso evita que se pierda un target que llega rápidamente, pero el servidor aún determina la validez de la acción.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No verifica el tipo de objetivo/elemento y no espera a cursor. La preparación del objetivo antes de su uso evita que se pierda un target que llega rápidamente, pero el servidor aún determina la validez de la acción.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
