# str

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Str(value) formatea un escalar Basic como texto.

## Sintaxis exacta

```text
str(value:Decimal) -> String
str(value:Integer) -> String
str(value:String) -> String
```

## Parámetros

- `value` — Un Integer, Decimal o String obligatorio. El tipo real selecciona la sobrecarga. Array, Object y Unit no tienen una sobrecarga Str compatible.

## Devuelve

String: texto numérico independiente del idioma o String original sin cambios. Los positivos no llevan espacio inicial. No hay parámetro de precisión.

## Comportamiento

- Cálculo local sin consultas al juego. Omitir el argumento es un error. Los atributos usan UO.Int()/UO.Str(), no Int()/Str(). Int usa BasicDouble y Math.Floor; Str selecciona InternalSubrutines.Str por tipo y formatea independientemente del idioma.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Str

Str(value) convierte el valor escalar Basic en texto. Ambas funciones se evalúan localmente sin referencia al juego. La ausencia de un argumento es un error. Int() y Str() no leen características: para esto se utilizan UO.Int() y UO.Str(). Int pasa por BasicDouble y Math.Floor; Str selecciona el InternalSubrutines.Str correspondiente con formato independiente del idioma.

```csharp
public int Str() => bridge.Strength;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Str`.

Resultado del comando externo: String: texto numérico en formato independiente del idioma o el String original sin cambios. No se agrega ningún espacio antes de un número positivo. No hay ningún parámetro para el número de caracteres.


## Ejemplos

### Str — 1

```vb
# Str — 1
#
# Str(value) formatea un escalar Basic como texto.
#
# String: texto numérico independiente del idioma o String original sin cambios. Los positivos
# no llevan espacio inicial. No hay parámetro de precisión.

SUB Main()
    # value=42 es Integer. Str produce "42" sin espacio inicial; Main devuelve esa String.

    RETURN Str(42)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=42 es Integer. Str produce "42" sin espacio inicial; Main devuelve esa String.

### Str — 2

```vb
# Str — 2
#
# Str(value) formatea un escalar Basic como texto.
#
# String: texto numérico independiente del idioma o String original sin cambios. Los positivos
# no llevan espacio inicial. No hay parámetro de precisión.

SUB Main()
    # amount=-12.5 es Decimal. Str guarda "-12.5" en text con punto para todos los idiomas. Main
    # devuelve text; amount sigue siendo numérico.

    VAR amount = -12.5
    VAR text = Str(amount)
    RETURN text
END SUB
```

**Explicación de los parámetros y la ejecución:**

- amount=-12.5 es Decimal. Str guarda "-12.5" en text con punto para todos los idiomas. Main devuelve text; amount sigue siendo numérico.

### Str — 3

```vb
# Str — 3
#
# Str(value) formatea un escalar Basic como texto.
#
# String: texto numérico independiente del idioma o String original sin cambios. Los positivos
# no llevan espacio inicial. No hay parámetro de precisión.

SUB Main()
    # ItemLabel recibe name="ore", count=3. Str(name) mantiene el nombre y Str(count) produce "3".
    # La función une los textos con " x"; Main devuelve "ore x3".

    RETURN ItemLabel("ore",3)
END SUB

SUB ItemLabel(name,count)
    RETURN Str(name) + " x" + Str(count)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ItemLabel recibe name="ore", count=3. Str(name) mantiene el nombre y Str(count) produce "3". La función une los textos con " x"; Main devuelve "ore x3".

---

[ru](API-Str) · [en](API-Str-en) · [uk](API-Str-uk) · [de](API-Str-de) · [fr](API-Str-fr) · [it](API-Str-it) · [es](API-Str-es) · [zh-tw](API-Str-zh-tw) · [ja](API-Str-ja) · [ko](API-Str-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
