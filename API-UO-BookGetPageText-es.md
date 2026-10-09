# UO.BookGetPageText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee una página del último libro abierto.

## Sintaxis exacta

```text
UO.BookGetPageText(Page:Any) -> Any
```

## Parámetros

- `Page` — Número de página desde 1, no ID del libro. El servidor proporciona el total de páginas.

## Devuelve

String: líneas separadas por saltos de línea, sin líneas vacías finales. Vacío también significa libro no abierto, página no recibida o número incorrecto; no demuestra existencia ni permiso de escritura.

## Comportamiento

- Abra primero el libro deseado en el juego. Se usa el último libro abierto, sin argumento ID. Compruebe la selección si hay varios. Get lee datos recibidos y no solicita páginas ausentes.
- El gestor conserva el libro en la sesión incluso sin gráficos. Cerrar y reabrir la vista mantiene libro y borrador. Cerrar el propio libro lo elimina de los abiertos; desconectar borra los libros del servidor.
- Solo se escriben libros editables. Se rechazan páginas inválidas o texto excesivo. BookSetText valida todas las páginas antes de enviar: un error posterior no causa escritura parcial.

### Funciones internas: de la llamada al resultado

El servidor envía cabecera, número de páginas y contenido. SessionBooks valida el paquete completo, guarda datos y actualiza la vista. Basic elige el último libro mediante el bridge; SessionBook lee líneas o valida y envía cambios. ModernBookGump muestra esos datos y conserva borradores al separar los gráficos.

#### 1. GetOpenBook

Abra primero el libro deseado en el juego. Se usa el último libro abierto, sin argumento ID. Compruebe la selección si hay varios. Get lee datos recibidos y no solicita páginas ausentes.

El gestor conserva el libro en la sesión incluso sin gráficos. Cerrar y reabrir la vista mantiene libro y borrador. Cerrar el propio libro lo elimina de los abiertos; desconectar borra los libros del servidor.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetOpenBook`.

#### 2. ReceiveHeader

Solo se escriben libros editables. Se rechazan páginas inválidas o texto excesivo. BookSetText valida todas las páginas antes de enviar: un error posterior no causa escritura parcial.

String: líneas separadas por saltos de línea, sin líneas vacías finales. Vacío también significa libro no abierto, página no recibida o número incorrecto; no demuestra existencia ni permiso de escritura.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; función `ReceiveHeader`.

Abra primero el libro deseado en el juego. Se usa el último libro abierto, sin argumento ID. Compruebe la selección si hay varios. Get lee datos recibidos y no solicita páginas ausentes.


## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Lee una página del último libro abierto.
#
# String: líneas separadas por saltos de línea, sin líneas vacías finales. Vacío también
# significa libro no abierto, página no recibida o número incorrecto; no demuestra existencia ni
# permiso de escritura.

SUB Main()
    # El libro deseado debe estar abierto, con las páginas necesarias recibidas, y ser editable para
    # escribir. 1, 2 y 3 son páginas que deben existir. Nombres y textos son ejemplos.

    VAR text = UO.BookGetPageText(1)
    IF text <> "" THEN
        UO.Print(text)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El libro deseado debe estar abierto, con las páginas necesarias recibidas, y ser editable para escribir. 1, 2 y 3 son páginas que deben existir. Nombres y textos son ejemplos.

### Caso práctico

```vb
# Caso práctico
#
# Lee una página del último libro abierto.
#
# String: líneas separadas por saltos de línea, sin líneas vacías finales. Vacío también
# significa libro no abierto, página no recibida o número incorrecto; no demuestra existencia ni
# permiso de escritura.

SUB Main()
    # El libro deseado debe estar abierto, con las páginas necesarias recibidas, y ser editable para
    # escribir. 1, 2 y 3 son páginas que deben existir. Nombres y textos son ejemplos.

    VAR firstPage = UO.BookGetPageText(1)
    IF firstPage <> "" THEN
        UO.BookSetPageText(3, firstPage)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El libro deseado debe estar abierto, con las páginas necesarias recibidas, y ser editable para escribir. 1, 2 y 3 son páginas que deben existir. Nombres y textos son ejemplos.

### Función auxiliar completa

```vb
# Función auxiliar completa
#
# Lee una página del último libro abierto.
#
# String: líneas separadas por saltos de línea, sin líneas vacías finales. Vacío también
# significa libro no abierto, página no recibida o número incorrecto; no demuestra existencia ni
# permiso de escritura.

SUB Main()
    # El libro deseado debe estar abierto, con las páginas necesarias recibidas, y ser editable para
    # escribir. 1, 2 y 3 son páginas que deben existir. Nombres y textos son ejemplos.

    ReplaceCampNote(2)
END SUB

SUB ReplaceCampNote(page)
    VAR text = UO.BookGetPageText(page)
    IF text = "Camp A" THEN
        UO.BookSetPageText(page, "Camp B")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El libro deseado debe estar abierto, con las páginas necesarias recibidas, y ser editable para escribir. 1, 2 y 3 son páginas que deben existir. Nombres y textos son ejemplos.

---

[ru](API-UO-BookGetPageText) · [en](API-UO-BookGetPageText-en) · [uk](API-UO-BookGetPageText-uk) · [de](API-UO-BookGetPageText-de) · [fr](API-UO-BookGetPageText-fr) · [it](API-UO-BookGetPageText-it) · [es](API-UO-BookGetPageText-es) · [zh-tw](API-UO-BookGetPageText-zh-tw) · [ja](API-UO-BookGetPageText-ja) · [ko](API-UO-BookGetPageText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
