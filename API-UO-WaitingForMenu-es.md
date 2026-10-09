# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

El número requerido de apariciones de server menu es limitado.

## Sintaxis exacta

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Parámetros

- `delay` — Integer timeout en milisegundos, negativo se convierte en 0. Incluso con 0 se realiza una comprobación.
- `delayValue` — Integer timeout en milisegundos, negativo se convierte en 0. Incluso con 0 se realiza una comprobación.
- `menuCount` — Número opcional de apariciones, mínimo 1; predeterminado 1. Este no es el número de elementos del menú.
- `menuCountValue` — Número opcional de apariciones, mínimo 1; predeterminado 1. Este no es el número de elementos del menú.
- `blockMenu` — Un número opcional distinto de cero cierra menu cuando se cumple la condición; 0 lo deja.
- `blockMenuValue` — Un número opcional distinto de cero cierra menu cuando se cumple la condición; 0 lo deja.
- `menuName` — Título exacto opcional, distingue entre mayúsculas y minúsculas; vacío lo permite cualquiera.
- `menuNameValue` — Título exacto opcional, distingue entre mayúsculas y minúsculas; vacío lo permite cualquiera.
- `skillOrSerial` — Último argumento opcional: TriggerWaitAction puede usar primero la habilidad denominada o el objeto denominado serial. De forma predeterminada, 0 no es ninguna acción.

## Devuelve

Integer Boolean: 1 - al menos menuCount se notaron diferentes apariencias y la última tiene el título deseado; 0 - timeout. El menú existente se puede contar inmediatamente.

## Comportamiento

- Después de TriggerWaitAction se lee GetLastMenuIdentity; El nuevo identity aumenta el contador. Un identity vacío restablece la memoria del anterior, por lo que se puede volver a contar el mismo menú después de cerrar/reabrir.
- El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitingForMenu

El número requerido de apariciones de server menu es limitado.

Después de TriggerWaitAction se lee GetLastMenuIdentity; El nuevo identity aumenta el contador. Un identity vacío restablece la memoria del anterior, por lo que se puede volver a contar el mismo menú después de cerrar/reabrir.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitingForMenu`.

#### 2. TriggerWaitAction

Después de TriggerWaitAction se lee GetLastMenuIdentity; El nuevo identity aumenta el contador. Un identity vacío restablece la memoria del anterior, por lo que se puede volver a contar el mismo menú después de cerrar/reabrir.

El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

Integer Boolean: 1 - al menos menuCount se notaron diferentes apariencias y la última tiene el título deseado; 0 - timeout. El menú existente se puede contar inmediatamente.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastMenuCaption`.

El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# El número requerido de apariciones de server menu es limitado.
#
# Integer Boolean: 1 - se notaron un mínimo de menuCount diferentes apariencias y la última tiene la deseada
# título; 0 - timeout. El menú existente se puede contar inmediatamente.

Sub Main()
    # El número requerido de apariciones de server menu es limitado.

    # El número requerido de apariciones de server menu es limitado.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El número requerido de apariciones de server menu es limitado.

### Opción explícita

```vb
# Opción explícita
#
# El número requerido de apariciones de server menu es limitado.
#
# Integer Boolean: 1 - se notaron un mínimo de menuCount diferentes apariencias y la última tiene la deseada
# título; 0 - timeout. El menú existente se puede contar inmediatamente.

Sub Main()
    # Después de TriggerWaitAction se lee GetLastMenuIdentity; El nuevo identity aumenta el contador. vacio
    # identity restablece la memoria del anterior, por lo que el mismo menú después de cerrar/reabrir puede
    # contar de nuevo.

    # Después de TriggerWaitAction se lee GetLastMenuIdentity; El nuevo identity aumenta el contador. Un identity vacío restablece la memoria del anterior, por lo que se puede volver a contar el mismo menú después de cerrar/reabrir.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Después de TriggerWaitAction se lee GetLastMenuIdentity; El nuevo identity aumenta el contador. Un identity vacío restablece la memoria del anterior, por lo que se puede volver a contar el mismo menú después de cerrar/reabrir.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# El número requerido de apariciones de server menu es limitado.
#
# Integer Boolean: 1 - se notaron un mínimo de menuCount diferentes apariencias y la última tiene la deseada
# título; 0 - timeout. El menú existente se puede contar inmediatamente.

Sub Main()
    # El límite count se comprueba únicamente con un identity nuevo. Si coincide, se cierra blockMenu
    # menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

    # El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El límite count se comprueba únicamente con un identity nuevo. Si y coincide, blockMenu cierra menu. Entre controles Wait a 25 ms; el encabezado lo verifica Ordinal, no substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
