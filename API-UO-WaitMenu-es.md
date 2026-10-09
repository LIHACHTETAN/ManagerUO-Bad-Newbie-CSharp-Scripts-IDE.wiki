# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Registra hasta tres menu hooks de una sola vez.

## Sintaxis exacta

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## Parámetros

- `prompt` — Fila de plantilla de encabezado server menu. Los pares se pasan en orden encabezado, elemento.
- `MenuCaption` — Fila de plantilla de encabezado server menu. Los pares se pasan en orden encabezado, elemento.
- `prompt1` — Fila de plantilla de encabezado server menu. Los pares se pasan en orden encabezado, elemento.
- `prompt2` — Fila de plantilla de encabezado server menu. Los pares se pasan en orden encabezado, elemento.
- `prompt3` — Fila de plantilla de encabezado server menu. Los pares se pasan en orden encabezado, elemento.
- `choice` — La línea de selección de elementos para el encabezado correspondiente. No los botones ID del gump normal.
- `ElementCaption` — La línea de selección de elementos para el encabezado correspondiente. No los botones ID del gump normal.
- `choice1` — La línea de selección de elementos para el encabezado correspondiente. No los botones ID del gump normal.
- `choice2` — La línea de selección de elementos para el encabezado correspondiente. No los botones ID del gump normal.
- `choice3` — La línea de selección de elementos para el encabezado correspondiente. No los botones ID del gump normal.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Cada par se transmite _manager.AddMenuHook(prompt, choice, false). Los formularios registrados son argumentos 2/4/6. false indica hook desechable; AutoMenu/VendorMenu de dos argumentos utilizan la constante hook.
- No bloquea el script hasta que aparece el menú. El administrador gasta Hook con un menú adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para tener un menú, use WaitingMenu, para hooks - MenuHookPresent.
- En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitMenu

Registra hasta tres menu hooks de una sola vez.

Cada par se transmite _manager.AddMenuHook(prompt, choice, false). Los formularios registrados son argumentos 2/4/6. false indica hook desechable; AutoMenu/VendorMenu de dos argumentos utilizan la constante hook.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitMenu`.

#### 2. WaitMenu

Cada par se transmite _manager.AddMenuHook(prompt, choice, false). Los formularios registrados son argumentos 2/4/6. false indica hook desechable; AutoMenu/VendorMenu de dos argumentos utilizan la constante hook.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitMenu`.

#### 3. ProcessMenuHooks

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `TrySelectYokoItem`.

#### 5. Select

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

En las formas menu/choice, el manager elige el primer menú cuyo título contiene prompt sin distinguir mayúsculas; SessionMenu elige el primer elemento cuyo nombre contiene choice de igual forma. Texto vacío coincide con todo; texto numérico es un fragmento de nombre, no un índice. La selección correcta envía la respuesta y cierra el menú local. Un hook único se elimina solo tras el éxito; uno persistente permanece.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `Select`.

No bloquea el script hasta que aparece el menú. El administrador gasta Hook con un menú adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para tener un menú, use WaitingMenu, para hooks - MenuHookPresent.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Registra hasta tres menu hooks de una sola vez.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Registra hasta tres menu hooks de una sola vez.

    # Registra hasta tres menu hooks de una sola vez.
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Registra hasta tres menu hooks de una sola vez.

### Opción explícita

```vb
# Opción explícita
#
# Registra hasta tres menu hooks de una sola vez.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cada par se transmite _manager.AddMenuHook(prompt, choice, false). Formularios registrados -
    # Argumentos 2/4/6. false denota hook único; AutoMenu/VendorMenu de dos argumentos
    # utilice la constante hook.

    # Cada par se transmite _manager.AddMenuHook(prompt, choice, false). Los formularios registrados son argumentos 2/4/6. false indica hook desechable; AutoMenu/VendorMenu de dos argumentos utilizan la constante hook.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cada par se transmite _manager.AddMenuHook(prompt, choice, false). Los formularios registrados son argumentos 2/4/6. false indica hook desechable; AutoMenu/VendorMenu de dos argumentos utilizan la constante hook.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Registra hasta tres menu hooks de una sola vez.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No bloquea el script hasta que aparece el menú. El administrador gasta Hook con un menú adecuado;
    # el resultado de la ejecución por parte del servidor no se devuelve. Para tener un menú, use WaitingMenu, para
    # hooks — MenuHookPresent.

    # No bloquea el script hasta que aparece el menú. El administrador gasta Hook con un menú adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para tener un menú, use WaitingMenu, para hooks - MenuHookPresent.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No bloquea el script hasta que aparece el menú. El administrador gasta Hook con un menú adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para tener un menú, use WaitingMenu, para hooks - MenuHookPresent.

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
