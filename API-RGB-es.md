# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Empaqueta tres componentes de color en un TColor completo compatible.

## Sintaxis exacta

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## Parámetros

- `red` — Componente rojo 0..255; salirse del alcance es limitado.
- `green` — Componente verde 0..255; salirse del alcance es limitado.
- `blue` — Componente azul 0..255; salirse del alcance es limitado.

## Devuelve

Integer — red | green<<8 | blue<<16, es decir, 0x00BBGGRR. Este no es un índice de paleta UO hue; no lo pase en lugar de hue a comandos que estén esperando una paleta.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BasicRgb

Empaqueta tres componentes de color en un TColor completo compatible. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicRgb`.

Resultado del comando externo: Integer - red | green<<8 | blue<<16, es decir, 0x00BBGGRR. Este no es un índice de paleta UO hue; no lo pase en lugar de hue a comandos que estén esperando una paleta.


## Ejemplos

### figura de tarjeta roja

```vb
# figura de tarjeta roja
#
# Empaqueta tres componentes de color en un TColor completo compatible.
#
# Integer — red | green<<8 | blue<<16, es decir, 0x00BBGGRR. Este no es un índice de paleta UO
# hue; no lo pase en lugar de hue a comandos que estén esperando una paleta.

SUB Main()
    # red=255, green=0, blue=0. El rojo se almacena en el byte bajo.
    # Resultado esperado: 255. result almacena el resultado de la expresión; Print solo lo muestra.

    # red=255, green=0, blue=0. El rojo se almacena en el byte bajo.
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- red=255, green=0, blue=0. El rojo se almacena en el byte bajo.
- Resultado esperado: 255. result almacena el resultado de la expresión; Print solo lo muestra.

### Azul en hex

```vb
# Azul en hex
#
# Empaqueta tres componentes de color en un TColor completo compatible.
#
# Integer — red | green<<8 | blue<<16, es decir, 0x00BBGGRR. Este no es un índice de paleta UO
# hue; no lo pase en lugar de hue a comandos que estén esperando una paleta.

SUB Main()
    # El azul está en el byte más alto de los tres colores.
    # Resultado esperado: cadena FF0000. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # El azul está en el byte más alto de los tres colores.
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El azul está en el byte más alto de los tres colores.
- Resultado esperado: cadena FF0000. result almacena el resultado de la expresión; Print solo lo muestra.

### Limitar componentes no válidos

```vb
# Limitar componentes no válidos
#
# Empaqueta tres componentes de color en un TColor completo compatible.
#
# Integer — red | green<<8 | blue<<16, es decir, 0x00BBGGRR. Este no es un índice de paleta UO
# hue; no lo pase en lugar de hue a comandos que estén esperando una paleta.

SUB Main()
    # El rojo se limita a 255, el verde a 0 y el azul permanece como 0.
    # Resultado esperado: 255. result almacena el resultado de la expresión; Print solo lo muestra.

    # El rojo se limita a 255, el verde a 0 y el azul permanece como 0.
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El rojo se limita a 255, el verde a 0 y el azul permanece como 0.
- Resultado esperado: 255. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
