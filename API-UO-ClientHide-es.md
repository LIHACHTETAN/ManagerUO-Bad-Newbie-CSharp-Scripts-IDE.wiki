# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Oculta por serial un artículo cargado u otro carácter solo en la pantalla ClassicUO, incluidos contenedores, paperdoll y artículos equipados.

## Sintaxis exacta

```text
UO.ClientHide(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Serial del objeto cargado específico: Integer o hex/cadena decimal. Esto no es graphic/type. Para el nombre guardado, utilice GetSerial(name). El parámetro es obligatorio; la vista no aparece.

## Devuelve

Integer 1 después de enviar el comando bridge. El resultado histórico no confirma la presencia del objeto: incluso para un serial o self desconocido, bridge genera un error y runtime devuelve 1. No utilice este valor como prueba para ocultarse correctamente. Los metadatos de compatibilidad enumeran Any.

## Comportamiento

- Se requiere exactamente un argumento. Para la selección del mouse use UO.Hide().
- Hide(serial) actúa inmediatamente sobre un objeto cargado conocido. Pase serial de una pila/elemento específico en lugar de graphic/type. La pila seleccionada se oculta por completo, independientemente de Amount.
- El artículo permanece en el contenedor: la cantidad, el propietario, el contenido y el estado del servidor no cambian. FindType/GetContent todavía puede encontrarlo. Ocultar no es un filtro de búsqueda, transferencia, eliminación, habilidad Hiding o invisibilidad del servidor.
- El contenedor normal, la ventana de comercio y la cuadrícula de botín no dibujan el elemento oculto y no aceptan clics/arrastres sobre él. La bandera persiste cuando la ventana se reconstruye y se vuelve a abrir mientras el mismo objeto cargado está en uso.
- El objeto equipado desaparece de paperdoll, de la ranura pequeña y de la imagen del personaje. Permanece equipado: la capa, armadura y estado en el servidor no cambian. La bata oculta ya no se superpone a la ropa interior. La imagen del personaje en el administrador se actualiza usando la misma bandera; la lista del equipo real permanece disponible.
- Hide no esconde su propio carácter, terrestre y estático. El inexistente serial da un mensaje. Ocultar la bolsa en sí no cierra la ventana de contenido que ya está abierta, ni oculta automáticamente cada elemento incluido.
- No hay ningún comando separado Unhide en el API actual. Ocultar pertenece a la instancia del objeto cargado: eliminarlo del mundo del cliente y cargarlo nuevamente (por ejemplo, al volver a conectarse) restablece la bandera. Simplemente cerrar/abrir un cofre no es una forma garantizada de devolver un artículo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

La rama clienthide convierte ObjID y llama a bridge.ClientHide.

Después de transmitir la solicitud, devuelve Integer 1 independientemente del fallo de bridge; Esto no es una confirmación de un encubrimiento.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

Comprueba el objeto cargado y prohíbe ocultar tu propio personaje.

Establece una bandera local para un objeto coincidente; Los datos del artículo permanecen en el mundo del cliente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

Comprueba la bandera al seleccionar un elemento con el mouse.

El elemento oculto no intercepta los clics dentro del contenedor.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

Lee la bandera antes de dibujar el artículo.

El elemento oculto no se agrega a los comandos de dibujo.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

La acción observada es la misma que Hide (serial), pero el contrato de valor de retorno es diferente: Hide devuelve Unit, ClientHide devuelve Integer 1 después de enviar la solicitud.


## Ejemplos

### Ocultar elemento por conocido ID

```vb
# Ocultar elemento por conocido ID
#
# Oculta por serial un artículo cargado u otro carácter solo en la pantalla ClassicUO, incluidos
# contenedores, paperdoll y artículos equipados.
#
# Integer 1 después de enviar el comando bridge. El resultado histórico no confirma la presencia
# del objeto: incluso para un serial o self desconocido, bridge genera un error y runtime
# devuelve 1. No utilice este valor como prueba para ocultarse correctamente. Los metadatos de
# compatibilidad enumeran Any.

SUB Main()
    # ObjID es un artículo específico, no su type. Desaparece del display permaneciendo en su
    # contenedor.

    # Reemplace 0x40001234 con el serial real del artículo cargado.
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID es un artículo específico, no su type. Desaparece del display permaneciendo en su contenedor.

### Ocultar pila encontrada

```vb
# Ocultar pila encontrada
#
# Oculta por serial un artículo cargado u otro carácter solo en la pantalla ClassicUO, incluidos
# contenedores, paperdoll y artículos equipados.
#
# Integer 1 después de enviar el comando bridge. El resultado histórico no confirma la presencia
# del objeto: incluso para un serial o self desconocido, bridge genera un error y runtime
# devuelve 1. No utilice este valor como prueba para ocultarse correctamente. Los metadatos de
# compatibilidad enumeran Any.

SUB Main()
    # FindType busca graphic 0x0EED de cualquier color en backpack. El serial devuelto se transfiere
    # a ClientHide; toda la pila está completamente oculta.

    # FindType busca graphic 0x0EED de cualquier color en backpack. El serial devuelto se transfiere a ClientHide; toda la pila está completamente oculta.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindType busca graphic 0x0EED de cualquier color en backpack. El serial devuelto se transfiere a ClientHide; toda la pila está completamente oculta.

### Usar objeto con nombre

```vb
# Usar objeto con nombre
#
# Oculta por serial un artículo cargado u otro carácter solo en la pantalla ClassicUO, incluidos
# contenedores, paperdoll y artículos equipados.
#
# Integer 1 después de enviar el comando bridge. El resultado histórico no confirma la presencia
# del objeto: incluso para un serial o self desconocido, bridge genera un error y runtime
# devuelve 1. No utilice este valor como prueba para ocultarse correctamente. Los metadatos de
# compatibilidad enumeran Any.

SUB Main()
    # GetSerial resuelve el nombre decoration previamente guardado. Primero se debe cargar el
    # artículo, como abrir su contenedor.

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # No comprobamos ClientHide(...) = 1: esto no es una confirmación de la acción.
        UO.ClientHide(item)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetSerial resuelve el nombre decoration previamente guardado. Primero se debe cargar el artículo, como abrir su contenedor.

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
