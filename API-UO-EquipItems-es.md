# UO.EquipItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Equipa un objeto o un array de objetos. La capa viene de los datos vestibles del tile, por lo que funciona desde la mochila.

## Sintaxis exacta

```text
UO.EquipItems(Items:Any) -> Any
```

## Parámetros

- `Items` — ID obligatorio o array de IDs. Entradas enteras o cadenas hexadecimales numéricas. Un valor suelto también admite "lasttarget"/nombre AddObject. DIM items[1] crea dos elementos, índices 0 y 1. No son capas ni types.

## Devuelve

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Requiere objetos cargados y mano de arrastre libre. Retirar exige la mochila real de self, sin alternativa GrabBag. Objetos ausentes, destruidos o inadecuados fallan. UnequipItems no retira objetos ajenos. El lote no es una transacción atómica.
- EquipItems/UnequipItems aplican DressSpeed tras una petición aceptada antes de la siguiente; Disarm/Undress tras cada capa ocupada. Retirar también respeta DropDelay si se acepta. Otros runtimes no cambian; reducir pausas no evita reglas del servidor.
- Número de argumentos incorrecto, capa desconocida o valor no convertible pueden causar error de script en vez de 0. Las instantáneas solo contienen datos cargados. ChangeAndConfirm usa layer=1 para la mano derecha; pasa la capa real para otro objeto.
- En un array, 1 significa todas las operaciones aceptadas; cualquier rechazo da 0. Se siguen procesando las demás, sin deshacer. Array vacío: 1 sin acción. Disarm/Undress también dan 1 si las capas ya están vacías; fallo parcial: 0.
- [UO.EquipItems](API-UO-EquipItems-es) · [UO.UnequipItems](API-UO-UnequipItems-es) · [UO.DressSpeed](API-UO-DressSpeed-es) · [UO.DropDelay](API-UO-DropDelay-es) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-es)

### Funciones internas: de la llamada al resultado

El runtime resuelve IDs y llama al bridge. Objeto, capa, dueño y envío se verifican en el hilo del juego. EquipItem lee ItemData.Layer; GetLayer sigue siendo la capa actual. UnequipExpected comprueba el serial exacto de self y su mochila. Un PickUp fallido no debe soltar otro objeto sostenido.

#### 1. ChangeEquipmentItems

En un array, 1 significa todas las operaciones aceptadas; cualquier rechazo da 0. Se siguen procesando las demás, sin deshacer. Array vacío: 1 sin acción. Disarm/Undress también dan 1 si las capas ya están vacías; fallo parcial: 0.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ChangeEquipmentItems`.

#### 2. TryEquipItem

El runtime resuelve IDs y llama al bridge. Objeto, capa, dueño y envío se verifican en el hilo del juego. EquipItem lee ItemData.Layer; GetLayer sigue siendo la capa actual. UnequipExpected comprueba el serial exacto de self y su mochila. Un PickUp fallido no debe soltar otro objeto sostenido.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TryEquipItem`.

#### 3. PickUp

Aquí PickUp recibe la cantidad completa, comprueba la mano, el estado del personaje y el objeto, y envía la solicitud. La ruta general del ratón también puede abrir el diálogo para dividir pilas.

C# bool: true indica aceptación local (la ruta del ratón puede abrir el diálogo de división), false indica rechazo; no confirma la respuesta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `PickUp`.

#### 4. Equip

Equip comprueba el objeto equipable sostenido, envía la solicitud y establece ItemHold.Dropped. TryEquipItem lee esta marca para producir el resultado UO.

C# void: no devuelve valor.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `Equip`.




## Ejemplos

### EquipItems — Un objeto o capa

```vb
# EquipItems — Un objeto o capa
#
# Equipa un objeto o un array de objetos. La capa viene de los datos vestibles del tile, por lo
# que funciona desde la mochila.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # Selecciona primero un objeto adecuado: lasttarget es su ID. La capa 1 de Equip/WearItem exige
    # arma de mano derecha. Unequip(1) vacía esa mano; Disarm/Undress usan capas fijas. No hay
    # reintentos automáticos tras rechazo.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.EquipItems(item)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Selecciona primero un objeto adecuado: lasttarget es su ID. La capa 1 de Equip/WearItem exige arma de mano derecha. Unequip(1) vacía esa mano; Disarm/Undress usan capas fijas. No hay reintentos automáticos tras rechazo.

### EquipItems — Dos objetos e IDs guardados

```vb
# EquipItems — Dos objetos e IDs guardados
#
# Equipa un objeto o un array de objetos. La capa viene de los datos vestibles del tile, por lo
# que funciona desde la mochila.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # 0x0F5E es una espada de ejemplo, 0x1B76 un escudo. FindType busca objetos cargados de la
    # mochila; ASC convierte el ID hexadecimal. Al retirar se leen tus capas actuales. Si falta un
    # objeto necesario, termina el caso. El array contiene dos IDs y mueve cada objeto entero.

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    DIM items[1]
    items[0] = first
    items[1] = second
    RETURN UO.EquipItems(items)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0F5E es una espada de ejemplo, 0x1B76 un escudo. FindType busca objetos cargados de la mochila; ASC convierte el ID hexadecimal. Al retirar se leen tus capas actuales. Si falta un objeto necesario, termina el caso. El array contiene dos IDs y mueve cada objeto entero.

### EquipItems — Función completa con espera limitada

```vb
# EquipItems — Función completa con espera limitada
#
# Equipa un objeto o un array de objetos. La capa viene de los datos vestibles del tile, por lo
# que funciona desde la mochila.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # ChangeAndConfirm llama una vez y comprueba hasta 20 veces con pausas de 100 ms. 1: se observó
    # el estado deseado; 0: rechazo o timeout. Es el resultado del auxiliar, no otra función nativa.
    # La propia llamada de acción también puede tardar.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.EquipItems(item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- ChangeAndConfirm llama una vez y comprueba hasta 20 veces con pausas de 100 ms. 1: se observó el estado deseado; 0: rechazo o timeout. Es el resultado del auxiliar, no otra función nativa. La propia llamada de acción también puede tardar.

---

[ru](API-UO-EquipItems) · [en](API-UO-EquipItems-en) · [uk](API-UO-EquipItems-uk) · [de](API-UO-EquipItems-de) · [fr](API-UO-EquipItems-fr) · [it](API-UO-EquipItems-it) · [es](API-UO-EquipItems-es) · [zh-tw](API-UO-EquipItems-zh-tw) · [ja](API-UO-EquipItems-ja) · [ko](API-UO-EquipItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
