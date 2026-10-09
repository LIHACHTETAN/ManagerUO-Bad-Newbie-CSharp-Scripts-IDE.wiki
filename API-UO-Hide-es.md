# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina un elemento cargado u otro carácter de la pantalla ClassicUO. Ayuda a eliminar objetos que interfieren; trabaja con artículos dentro de contenedores y artículos comerciales, equipados en paperdoll y en sus pequeñas ranuras para equipos.

## Sintaxis exacta

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## Parámetros

- `serial` — Numérico serial o su hex/cadena decimal. Esto no es type. Para un objeto con nombre, primero obtenga la cadena numérica mediante GetSerial(name). Sin discusión, aparece un objetivo local.

## Devuelve

Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

## Comportamiento

- Hide() abre una vista local e inmediatamente devuelve el control al script. Haga clic en el elemento en paperdoll, un elemento en un contenedor abierto o un objeto en el mundo. Escape cancela la selección.
- Hide(serial) actúa inmediatamente sobre un objeto cargado conocido. Pase serial de una pila/elemento específico en lugar de graphic/type. La pila seleccionada se oculta por completo, independientemente de Amount.
- El artículo permanece en el contenedor: la cantidad, el propietario, el contenido y el estado del servidor no cambian. FindType/GetContent todavía puede encontrarlo. Ocultar no es un filtro de búsqueda, transferencia, eliminación, habilidad Hiding o invisibilidad del servidor.
- El contenedor normal, la ventana de comercio y la cuadrícula de botín no dibujan el elemento oculto y no aceptan clics/arrastres sobre él. La bandera persiste cuando la ventana se reconstruye y se vuelve a abrir mientras el mismo objeto cargado está en uso.
- El objeto equipado desaparece de paperdoll, de la ranura pequeña y de la imagen del personaje. Permanece equipado: la capa, armadura y estado en el servidor no cambian. La bata oculta ya no se superpone a la ropa interior. La imagen del personaje en el administrador se actualiza usando la misma bandera; la lista del equipo real permanece disponible.
- Hide no esconde su propio carácter, terrestre y estático. El inexistente serial da un mensaje. Ocultar la bolsa en sí no cierra la ventana de contenido que ya está abierta, ni oculta automáticamente cada elemento incluido.
- No hay ningún comando separado Unhide en el API actual. Ocultar pertenece a la instancia del objeto cargado: eliminarlo del mundo del cliente y cargarlo nuevamente (por ejemplo, al volver a conectarse) restablece la bandera. Simplemente cerrar/abrir un cofre no es una forma garantizada de devolver un artículo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. Hide

Llama a RequestInteractiveHideTarget sin argumentos; con serial llama ClientHide.

Devuelve Unit. El comando no llama a la habilidad Hiding.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

En el hilo del juego, comprueba la existencia del objeto y la prohibición de self.

Establece IsLocallyHiddenByScript; el objeto permanece en World.Items/World.Mobiles.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

Crea una mira local con un controlador de selección.

Después de la selección, verifica el objeto y establece la misma bandera; la llamada en sí no bloquea el script.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

La ventana del contenedor lee la bandera del objeto actual cuando busca un golpe del mouse.

El elemento oculto no está seleccionado. Los manejadores individuales también rechazan el último double-click y la captura.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

Comprueba el ocultamiento local antes de generar comandos de dibujo.

Cuando está oculto, devuelve false; El recorte mundial AllowedToDraw no se utiliza como filtro de contenedor.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

El elemento de la cuadrícula de botín busca la misma bandera y la existencia del elemento.

Un objeto oculto o eliminado no acepta clics; AddToRenderLists utiliza la misma verificación para el renderizado.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

Establece una bandera local y solicita una actualización a paperdoll del propietario del artículo equipado.

El elemento oculto ya no se selecciona con el mouse. Los datos del equipo y el servidor no cambian.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

La imagen del objeto equipado marca una bandera local antes de dibujar y manipular el mouse.

El elemento oculto no se dibuja, selecciona ni arrastra; la ranura pequeña utiliza el mismo cheque.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

Determina qué ropa se superpone a las capas inferiores.

Un elemento oculto localmente no se considera oclusivo. FindItemByLayer aún devuelve el equipo equipado real.

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows no mantiene una lista obsoleta separada de serial ocultos. La bandera se lee del objeto cada vez que se accede a él.


## Ejemplos

### Ocultar un objeto en un cofre abierto

```vb
# Ocultar un objeto en un cofre abierto
#
# Elimina un elemento cargado u otro carácter de la pantalla ClassicUO. Ayuda a eliminar el desorden
# objeto; funciona con artículos dentro de contenedores y artículos comerciales, equipados en paperdoll y en
# sus pequeñas ranuras para equipos.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # No hay parámetros. Después de hacer clic, solo desaparece el elemento seleccionado; Contenido del cofre en el servidor.
    # no cambia.

    # Abre el cofre y luego apunta a una pila que esté en el camino.
    # La llamada no espera un clic: las siguientes líneas se ejecutan inmediatamente.
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros. Después de hacer clic, solo desaparece el elemento seleccionado; El contenido del cofre en el servidor no cambia.

### Esconder una pila encontrada en una mochila

```vb
# Esconder una pila encontrada en una mochila
#
# Elimina un elemento cargado u otro carácter de la pantalla ClassicUO. Ayuda a eliminar el desorden
# objeto; funciona con artículos dentro de contenedores y artículos comerciales, equipados en paperdoll y en
# sus pequeñas ranuras para equipos.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # Hide obtiene ID del resultado de la búsqueda, no 0x0EED. Si no hay resultado, la llamada no se ejecuta.
    # Unit de Hide no se puede comparar con true/false.

    # 0x0EED - graphic oro; -1 - cualquier color; backpack - área de búsqueda.
    # FindType devuelve serial como una cadena; una cadena vacía significa "no encontrado".
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # Este es un espectáculo local: la cantidad de oro no ha disminuido.
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Hide obtiene ID del resultado de la búsqueda, no 0x0EED. Si no hay resultado, la llamada no se ejecuta. Unit de Hide no se puede comparar con true/false.

### Ocultar un elemento específico de un objeto guardado

```vb
# Ocultar un elemento específico de un objeto guardado
#
# Elimina un elemento cargado u otro carácter de la pantalla ClassicUO. Ayuda a eliminar el desorden
# objeto; funciona con artículos dentro de contenedores y artículos comerciales, equipados en paperdoll y en
# sus pequeñas ranuras para equipos.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # El objeto nombrado se resuelve primero mediante GetSerial. Marcar Exists significa la presencia en
    # memoria en lugar de ocultación exitosa o transferibilidad.

    # Antes de comenzar, guarde el objeto con el nombre decoration hasta AddObject.
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial proporciona la cadena numérica hex. Hide lo acepta como serial.
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El objeto nombrado se resuelve primero mediante GetSerial. Marcar Exists significa presencia en la memoria, ocultación exitosa o disponibilidad para la migración.

### Retire la bata de la imagen, dejándola puesta.

```vb
# Retire la bata de la imagen, dejándola puesta.
#
# Elimina un elemento cargado u otro carácter de la pantalla ClassicUO. Ayuda a eliminar el desorden
# objeto; funciona con artículos dentro de contenedores y artículos comerciales, equipados en paperdoll y en
# sus pequeñas ranuras para equipos.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # 22 es el número de capa, no serial o type. Primero ObjAtLayer obtiene serial, luego Hide se esconde
    # Imagen de esto exactamente. No se realizan retiros ni traslados del artículo; reapertura
    # paperdoll no cancela el ocultamiento.

    # 22 (0x16): capa Robe para tu personaje.
    # ObjAtLayer devuelve serial del artículo equipado o 0 si la capa está vacía.
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide recibe cosas ID. El personaje mismo y su equipo no cambian en el servidor.
    UO.Hide(robe)
    # En paperdoll ya puedes ver la ropa interior. La bata queda en la capa 22.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 22 es el número de capa, no serial o type. Primero, ObjAtLayer recibe serial, luego Hide oculta la imagen de esta cosa en particular. No se realizan retiros ni traslados del artículo; Al reabrir paperdoll no se muestra.

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
