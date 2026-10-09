# UO.Undress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Vacía las capas de ropa y armadura 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Conserva manos, pelo, barba, mochila, montura y banco.

## Sintaxis exacta

```text
UO.Undress() -> Integer
```

## Parámetros

Sin parámetros.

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

#### 1. Unequip

Vacía las capas de ropa y armadura 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Conserva manos, pelo, barba, mochila, montura y banco.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Unequip`.

#### 2. UnequipExpected

El runtime resuelve IDs y llama al bridge. Objeto, capa, dueño y envío se verifican en el hilo del juego. EquipItem lee ItemData.Layer; GetLayer sigue siendo la capa actual. UnequipExpected comprueba el serial exacto de self y su mochila. Un PickUp fallido no debe soltar otro objeto sostenido.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UnequipExpected`.

#### 3. PickUp

Aquí PickUp recibe la cantidad completa, comprueba la mano, el estado del personaje y el objeto, y envía la solicitud. La ruta general del ratón también puede abrir el diálogo para dividir pilas.

C# bool: true indica aceptación local (la ruta del ratón puede abrir el diálogo de división), false indica rechazo; no confirma la respuesta del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `PickUp`.

#### 4. DropItem

DropItem comprueba serial y destino, envía la solicitud y establece ItemHold.Dropped. TryMoveItemRequest comprueba el resultado; UnequipExpected lo usa para responder 1/0.

C# void: no devuelve valor.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `DropItem`.




## Ejemplos

### Undress — Un objeto o capa

```vb
# Undress — Un objeto o capa
#
# Vacía las capas de ropa y armadura 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Conserva
# manos, pelo, barba, mochila, montura y banco.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.

SUB Main()
    # Selecciona primero un objeto adecuado: lasttarget es su ID. La capa 1 de Equip/WearItem exige
    # arma de mano derecha. Unequip(1) vacía esa mano; Disarm/Undress usan capas fijas. No hay
    # reintentos automáticos tras rechazo.

    RETURN UO.Undress()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Selecciona primero un objeto adecuado: lasttarget es su ID. La capa 1 de Equip/WearItem exige arma de mano derecha. Unequip(1) vacía esa mano; Disarm/Undress usan capas fijas. No hay reintentos automáticos tras rechazo.

### Undress — Dos objetos e IDs guardados

```vb
# Undress — Dos objetos e IDs guardados
#
# Vacía las capas de ropa y armadura 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Conserva
# manos, pelo, barba, mochila, montura y banco.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.

SUB Main()
    # 0x0F5E es una espada de ejemplo, 0x1B76 un escudo. FindType busca objetos cargados de la
    # mochila; ASC convierte el ID hexadecimal. Al retirar se leen tus capas actuales. Si falta un
    # objeto necesario, termina el caso. El array contiene dos IDs y mueve cada objeto entero.

    VAR first = UO.ObjAtLayerEx(5, UO.Self())
    VAR second = UO.ObjAtLayerEx(4, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    RETURN UO.Undress()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0F5E es una espada de ejemplo, 0x1B76 un escudo. FindType busca objetos cargados de la mochila; ASC convierte el ID hexadecimal. Al retirar se leen tus capas actuales. Si falta un objeto necesario, termina el caso. El array contiene dos IDs y mueve cada objeto entero.

### Undress — Función completa con espera limitada

```vb
# Undress — Función completa con espera limitada
#
# Vacía las capas de ropa y armadura 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Conserva
# manos, pelo, barba, mochila, montura y banco.
#
# Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del
# servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su
# respuesta.

SUB Main()
    # ChangeAndConfirm llama una vez y comprueba hasta 20 veces con pausas de 100 ms. 1: se observó
    # el estado deseado; 0: rechazo o timeout. Es el resultado del auxiliar, no otra función nativa.
    # La propia llamada de acción también puede tardar.

    RETURN ChangeAndConfirm()
END SUB

FUNCTION ChangeAndConfirm()
    IF NOT UO.Undress() THEN
        RETURN 0
    END IF
    DIM layers[16]
    layers[0] = 3
    layers[1] = 4
    layers[2] = 5
    layers[3] = 6
    layers[4] = 7
    layers[5] = 8
    layers[6] = 10
    layers[7] = 12
    layers[8] = 13
    layers[9] = 14
    layers[10] = 17
    layers[11] = 18
    layers[12] = 19
    layers[13] = 20
    layers[14] = 22
    layers[15] = 23
    layers[16] = 24
    FOR attempt = 1 TO 20
        VAR empty = TRUE
        FOR i = 0 TO GetArrayLength(layers) - 1
            IF UO.ObjAtLayerEx(layers[i], UO.Self()) <> 0 THEN
                empty = FALSE
            END IF
        NEXT
        IF empty THEN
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

[ru](API-UO-Undress) · [en](API-UO-Undress-en) · [uk](API-UO-Undress-uk) · [de](API-UO-Undress-de) · [fr](API-UO-Undress-fr) · [it](API-UO-Undress-it) · [es](API-UO-Undress-es) · [zh-tw](API-UO-Undress-zh-tw) · [ja](API-UO-Undress-ja) · [ko](API-UO-Undress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
