# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cierra la ventana del cliente local del tipo especificado para un objeto específico. Por ejemplo, puedes quitar el muñeco de papel del personaje, su estado o la ventana de la mochila. El comando no cierra el cliente del juego y no responde a los botones del servidor gump.

## Sintaxis exacta

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## Parámetros

- `UIWindowType` — Código de ventana numérico obligatorio: 0 - paperdoll (equipo), 1 - estado de carácter, 2 - perfil, 3 - contenedor. Esta es una lista separada de cuatro códigos, no graphic/type del cuerpo ni ID del servidor gump. Otros números no encuentran la ventana.
- `ID` — Serial del objeto al que pertenece la ventana: self/serial del carácter para tipos 0..2, backpack/serial del contenedor para tipo 3. Acepta un número, una cadena hex o un alias de objeto resoluble. Este no es el número de ventana en la lista InfoGumps. El alias del objeto desconocido se convierte a 0.

## Devuelve

Unit: sin valor. La llamada se escribe en línea aparte, sin VAR result = y sin IF UO.CloseClientUIWindow(...). Si no hay ninguna ventana abierta adecuada, no pasa nada; el comando no devuelve TRUE/FALSE.

## Comportamiento

- Ambos parámetros son obligatorios. Se comparan tanto la clase de ventana como LocalSerial. Llamar con (3, self) no significa mochila: la mochila requiere backpack.
- La omisión afecta a ventanas abiertas de este tipo que aún no han sido destruidas/serial; todas las ventanas coincidentes se cierran en el hilo del juego. Las ventanas restantes permanecen abiertas.
- La interfaz se cierra, los elementos no se eliminan del contenedor y el personaje no desaparece del mundo. Es seguro repetirlo: si la ventana ya está cerrada, no hay coincidencia.
- Para los diálogos del servidor, estudie [UO.CloseSimpleGump](API-UO-CloseSimpleGump-es) y [UO.NumGumpButton](API-UO-NumGumpButton-es); Los códigos 0..3 de este comando no se aplican allí.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Convierte el código de ventana y serial, llama a bridge.CloseClientWindow.

Devuelve Unit independientemente de si hay una ventana.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

En la transmisión del juego, selecciona PaperDollGump, StatusGumpBase, ProfileGump o ContainerGump con el mismo LocalSerial.

Para cada partido, llame a Dispose; El código no compatible no coincide con ninguna ventana.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

No se produce ninguna devolución interna ni número de ventanas cerradas de la llamada BASIC.


## Ejemplos

### Guarda tu muñeca de papel

```vb
SUB Main()
    # 0 - paperdoll, self - serial de tu personaje.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo se cierra la ventana del equipo de tu personaje; su estado, perfil y mochila siguen siendo ventanas separadas.

### Cierra la ventana de la mochila después de trabajar con cosas.

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - contenedor. Transferimos ID de la mochila, no ID del personaje.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Si la mochila no fue abierta, la acción no cambiará nada. Este comando no mueve elementos y no devuelve ningún resultado.

### Eliminar el estado y perfil del personaje seleccionado.

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Mismo serial, pero diferentes tipos de ventanas.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # Primero, selecciona un personaje con el target habitual en el juego.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 - estado, 2 - perfil. id - serial del mobile seleccionado. ASC(text,0) aquí analiza la cadena serial en un número con un 0 de repuesto. El procedimiento de usuario no promete nada sobre la presencia de una ventana; ambas llamadas tienen Unit.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
