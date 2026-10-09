# UO.WearItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Equipa un objeto en una capa numérica del personaje.

## Sintaxis exacta

```text
UO.WearItem(Layer:Any, ObjID:Any) -> Any
```

## Parámetros

- `layer` — Número de capa: 1 mano derecha, 2 izquierda. Equip/Unequip también aceptan nombres como "Rhand"; WearItem usa números. Debe coincidir con la capa vestible, no con graphic ni ID.
- `Layer` — Número de capa: 1 mano derecha, 2 izquierda. Equip/Unequip también aceptan nombres como "Rhand"; WearItem usa números. Debe coincidir con la capa vestible, no con graphic ni ID.
- `id` — ID del objeto cargado: entero, cadena hexadecimal, "lasttarget" o nombre AddObject. No type. El ejemplo busca el graphic 0x0F5E y usa su ID.
- `ObjID` — ID del objeto cargado: entero, cadena hexadecimal, "lasttarget" o nombre AddObject. No type. El ejemplo busca el graphic 0x0F5E y usa su ID.

## Devuelve

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Requiere objetos cargados y mano de arrastre libre. Retirar exige la mochila real de self, sin alternativa GrabBag. Objetos ausentes, destruidos o inadecuados fallan. UnequipItems no retira objetos ajenos. El lote no es una transacción atómica.
- EquipItems/UnequipItems aplican DressSpeed tras una petición aceptada antes de la siguiente; Disarm/Undress tras cada capa ocupada. Retirar también respeta DropDelay si se acepta. Otros runtimes no cambian; reducir pausas no evita reglas del servidor.
- Número de argumentos incorrecto, capa desconocida o valor no convertible pueden causar error de script en vez de 0. Las instantáneas solo contienen datos cargados. ChangeAndConfirm usa layer=1 para la mano derecha; pasa la capa real para otro objeto.
- [UO.EquipItems](API-UO-EquipItems-es) · [UO.UnequipItems](API-UO-UnequipItems-es) · [UO.DressSpeed](API-UO-DressSpeed-es) · [UO.DropDelay](API-UO-DropDelay-es) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-es)

### Funciones internas: de la llamada al resultado

El runtime resuelve IDs y llama al bridge. Objeto, capa, dueño y envío se verifican en el hilo del juego. EquipItem lee ItemData.Layer; GetLayer sigue siendo la capa actual. UnequipExpected comprueba el serial exacto de self y su mochila. Un PickUp fallido no debe soltar otro objeto sostenido.

#### 1. ExecuteClientApiCompatibility

Equipa un objeto en una capa numérica del personaje.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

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

### WearItem — Un objeto o capa

```vb
# WearItem — Un objeto o capa
#
# Equipa un objeto en una capa numérica del personaje.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.

SUB Main()
    # Selecciona primero un objeto adecuado: lasttarget es su ID. La capa 1 de Equip/WearItem exige
    # arma de mano derecha. Unequip(1) vacía esa mano; Disarm/Undress usan capas fijas. No hay
    # reintentos automáticos tras rechazo.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.WearItem(1, item)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Selecciona primero un objeto adecuado: lasttarget es su ID. La capa 1 de Equip/WearItem exige arma de mano derecha. Unequip(1) vacía esa mano; Disarm/Undress usan capas fijas. No hay reintentos automáticos tras rechazo.

### WearItem — Dos objetos e IDs guardados

```vb
# WearItem — Dos objetos e IDs guardados
#
# Equipa un objeto en una capa numérica del personaje.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.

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
    VAR firstOk = UO.WearItem(1, first)
    VAR secondOk = UO.WearItem(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0F5E es una espada de ejemplo, 0x1B76 un escudo. FindType busca objetos cargados de la mochila; ASC convierte el ID hexadecimal. Al retirar se leen tus capas actuales. Si falta un objeto necesario, termina el caso. El array contiene dos IDs y mueve cada objeto entero.

### WearItem — Función completa con espera limitada

```vb
# WearItem — Función completa con espera limitada
#
# Equipa un objeto en una capa numérica del personaje.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.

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
    IF NOT UO.WearItem(layer, item) THEN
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

[ru](API-UO-WearItem) · [en](API-UO-WearItem-en) · [uk](API-UO-WearItem-uk) · [de](API-UO-WearItem-de) · [fr](API-UO-WearItem-fr) · [it](API-UO-WearItem-it) · [es](API-UO-WearItem-es) · [zh-tw](API-UO-WearItem-zh-tw) · [ja](API-UO-WearItem-ja) · [ko](API-UO-WearItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
