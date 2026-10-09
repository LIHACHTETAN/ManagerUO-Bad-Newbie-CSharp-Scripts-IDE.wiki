# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Utiliza un vendedor o registra un menu hook permanente.

## Sintaxis exacta

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## Parámetros

- `vendor` — Formulario con un argumento: serial/alias del objeto vendedor.
- `menu` — Un formulario con dos argumentos: un título y un elemento menu, ambos como texto. Esta es una operación diferente; el primer argumento no es serial.
- `choice` — Un formulario con dos argumentos: un título y un elemento menu, ambos como texto. Esta es una operación diferente; el primer argumento no es serial.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Un argumento llama a bridge.UseObject. Los dos argumentos llaman a bridge.AddMenuHook(menu,choice,true), donde true significa hook iterable.
- No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.
- En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Utiliza un vendedor o registra un menu hook permanente.

Un argumento llama a bridge.UseObject. Los dos argumentos llaman a bridge.AddMenuHook(menu,choice,true), donde true significa hook iterable.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

Un argumento llama a bridge.UseObject. Los dos argumentos llaman a bridge.AddMenuHook(menu,choice,true), donde true significa hook iterable.

No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AddMenuHook`.

#### 3. UseObject

No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

#### 4. ProcessMenuHooks

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `TrySelectYokoItem`.

#### 6. Select

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `Select`.

No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Utiliza un vendedor o registra un menu hook permanente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Utiliza un vendedor o registra un menu hook permanente.

    # Utiliza un vendedor o registra un menu hook permanente.
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Utiliza un vendedor o registra un menu hook permanente.

### Opción explícita

```vb
# Opción explícita
#
# Utiliza un vendedor o registra un menu hook permanente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Un argumento llama a bridge.UseObject. Dos argumentos llaman
    # bridge.AddMenuHook(menu,choice,true), donde true significa hook repetible.

    # Un argumento llama a bridge.UseObject. Los dos argumentos llaman a bridge.AddMenuHook(menu,choice,true), donde true significa hook iterable.
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Un argumento llama a bridge.UseObject. Los dos argumentos llaman a bridge.AddMenuHook(menu,choice,true), donde true significa hook iterable.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Utiliza un vendedor o registra un menu hook permanente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor;
    # El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.

    # No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; El hook registrado es válido para los siguientes menús aplicables hasta que se cancele.

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
