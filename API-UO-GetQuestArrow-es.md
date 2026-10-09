# UO.GetQuestArrow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la posición de la flecha de misión del servidor, no la de Track.

## Sintaxis exacta

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## Parámetros

- `point` — Parámetro antiguo opcional: UO.GetQuestArrow(point) no lee ni modifica point. Prefiera UO.GetQuestArrow() y su array.

## Devuelve

Array [exists,x,y], tres enteros. [0] es 1/true con flecha, 0/false sin ella; [1] X, [2] Y. Sin flecha [0,0,0]. Solo [0] es lógico, no el array. Varias flechas: primera guardada, sin selector ID.

## Comportamiento

- Track(0) no quita la flecha del servidor. Los marcadores permanecen sin gráficos y aparecen al abrirlos. Cerrar gráficos conserva; desconectar borra. El servidor puede mover/quitar su flecha. Coordenadas no garantizan acceso.
- Coordenadas de casilla del mapa actual, no píxeles. Sin Z ni mapa. Use un punto válido; no verifica paso, ruta ni sigue objetivos móviles.
- Parámetro antiguo opcional: UO.GetQuestArrow(point) no lee ni modifica point. Prefiera UO.GetQuestArrow() y su array.

### Funciones internas: de la llamada al resultado

SessionCharacterPanels valida paquetes completos y guarda datos en el hilo de sesión. El bridge lee sin gráficos. GetProfile envía 0xB8 y espera hasta 3 segundos cada 25 ms. Track cambia un marcador aparte. ProfileGump/QuestArrowGump muestran los datos; flechas excluidas de GetGumpsCount.

#### 1. GetQuestArrow

Lee la posición de la flecha de misión del servidor, no la de Track.

Array [exists,x,y], tres enteros. [0] es 1/true con flecha, 0/false sin ella; [1] X, [2] Y. Sin flecha [0,0,0]. Solo [0] es lógico, no el array. Varias flechas: primera guardada, sin selector ID.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetQuestArrow`.

#### 2. QuestArrow

Track(0) no quita la flecha del servidor. Los marcadores permanecen sin gráficos y aparecen al abrirlos. Cerrar gráficos conserva; desconectar borra. El servidor puede mover/quitar su flecha. Coordenadas no garantizan acceso.

SessionCharacterPanels valida paquetes completos y guarda datos en el hilo de sesión. El bridge lee sin gráficos. GetProfile envía 0xB8 y espera hasta 3 segundos cada 25 ms. Track cambia un marcador aparte. ProfileGump/QuestArrowGump muestran los datos; flechas excluidas de GetGumpsCount.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; función `QuestArrow`.

Array [exists,x,y], tres enteros. [0] es 1/true con flecha, 0/false sin ella; [1] X, [2] Y. Sin flecha [0,0,0]. Solo [0] es lógico, no el array. Varias flechas: primera guardada, sin selector ID.


## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Lee la posición de la flecha de misión del servidor, no la de Track.
#
# Array [exists,x,y], tres enteros. [0] es 1/true con flecha, 0/false sin ella; [1] X, [2] Y.
# Sin flecha [0,0,0]. Solo [0] es lógico, no el array. Varias flechas: primera guardada, sin
# selector ID.

SUB Main()
    # Compruebe [0] antes de X/Y en [1]/[2]. El array no es serial ni Boolean.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Compruebe [0] antes de X/Y en [1]/[2]. El array no es serial ni Boolean.

### Condición de juego

```vb
# Condición de juego
#
# Lee la posición de la flecha de misión del servidor, no la de Track.
#
# Array [exists,x,y], tres enteros. [0] es 1/true con flecha, 0/false sin ella; [1] X, [2] Y.
# Sin flecha [0,0,0]. Solo [0] es lógico, no el array. Varias flechas: primera guardada, sin
# selector ID.

SUB Main()
    # Copia la coordenada del servidor en Track sin moverse; la copia no sigue actualizaciones del
    # servidor.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Copia la coordenada del servidor en Track sin moverse; la copia no sigue actualizaciones del servidor.

### Función auxiliar completa

```vb
# Función auxiliar completa
#
# Lee la posición de la flecha de misión del servidor, no la de Track.
#
# Array [exists,x,y], tres enteros. [0] es 1/true con flecha, 0/false sin ella; [1] X, [2] Y.
# Sin flecha [0,0,0]. Solo [0] es lógico, no el array. Varias flechas: primera guardada, sin
# selector ID.

SUB Main()
    # ArrowDistance devuelve GetDistance(x,y) o −1 sin flecha. Dentro de dos casillas solo quita
    # Track.

    VAR distance = ArrowDistance()
    IF distance >= 0 AND distance <= 2 THEN
        UO.Track(0)
    END IF
END SUB

FUNCTION ArrowDistance()
    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(arrow[1], arrow[2])
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- ArrowDistance devuelve GetDistance(x,y) o −1 sin flecha. Dentro de dos casillas solo quita Track.

---

[ru](API-UO-GetQuestArrow) · [en](API-UO-GetQuestArrow-en) · [uk](API-UO-GetQuestArrow-uk) · [de](API-UO-GetQuestArrow-de) · [fr](API-UO-GetQuestArrow-fr) · [it](API-UO-GetQuestArrow-it) · [es](API-UO-GetQuestArrow-es) · [zh-tw](API-UO-GetQuestArrow-zh-tw) · [ja](API-UO-GetQuestArrow-ja) · [ko](API-UO-GetQuestArrow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
