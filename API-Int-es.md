# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Int(value) redondea un número Basic hacia menos infinito.

## Sintaxis exacta

```text
Int(value:Any) -> Integer
```

## Parámetros

- `value` — Un Integer/Decimal o texto numérico obligatorio. El separador es el punto en cualquier idioma. Texto inválido, Array, Object y Unit se convierten en 0; comprueba las entradas con IsNumeric.

## Devuelve

Integer: floor(value), por ejemplo 2.9 -> 2, -2.9 -> -3. El resultado debe caber en Int32 con signo; evita valores no finitos y fuera de rango. Después del redondeo, el resultado debe ser finito y estar entre -2147483648 y 2147483647. NaN, infinito y resultados fuera del intervalo generan un error capturable con TRY/CATCH; FINALLY se ejecuta. Una asignación fallida conserva el valor anterior. El número no se limita ni se sustituye por el mínimo Integer. Se aplica a CInt, CLng, Int y Fix; el texto no válido sigue convirtiéndose en 0.

## Comportamiento

- Cálculo local sin consultas al juego. Omitir el argumento es un error. Los atributos usan UO.Int()/UO.Str(), no Int()/Str(). Int usa BasicDouble y Math.Floor; Str selecciona InternalSubrutines.Str por tipo y formatea independientemente del idioma.
- Después del redondeo, el resultado debe ser finito y estar entre -2147483648 y 2147483647. NaN, infinito y resultados fuera del intervalo generan un error capturable con TRY/CATCH; FINALLY se ejecuta. Una asignación fallida conserva el valor anterior. El número no se limita ni se sustituye por el mínimo Integer. Se aplica a CInt, CLng, Int y Fix; el texto no válido sigue convirtiéndose en 0.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Register

Int(value) redondea el número Basic hacia menos infinito. Ambas funciones se evalúan localmente sin referencia al juego. La ausencia de un argumento es un error. Int() y Str() no leen características: para esto se utilizan UO.Int() y UO.Str(). Int pasa por BasicDouble y Math.Floor; Str selecciona el InternalSubrutines.Str correspondiente con formato independiente del idioma. Después del redondeo, el resultado debe ser definitivo y ubicarse en -2147483648..2147483647. NaN, infinito y exceder este rango causan un error de tiempo de ejecución disponible en TRY/CATCH; FINALLY está funcionando. Si ocurre un error, la asignación no cambia el valor anterior de la variable. El número no se corta ni se reemplaza con el mínimo Integer. Esta regla es común para CInt, CLng, Int y Fix; El texto incorrecto se convierte a 0 según la misma regla.

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: Integer: floor(value), por ejemplo 2.9 -> 2, -2.9 -> -3. El número redondeado debe encajar en el Int32 firmado; no utilice infinito, NaN y exceso de rango. Después del redondeo, el resultado debe ser definitivo y ubicarse en -2147483648..2147483647. NaN, infinito y exceder este rango causan un error de tiempo de ejecución disponible en TRY/CATCH; FINALLY se está ejecutando. Si ocurre un error, la asignación no cambia el valor anterior de la variable. El número no se corta ni se reemplaza con el mínimo Integer. Esta regla es común para CInt, CLng, Int y Fix; El texto incorrecto se convierte a 0 según la misma regla.


## Ejemplos

### Int — 1

```vb
# Int — 1
#
# Int(value) redondea un número Basic hacia menos infinito.
#
# Integer: floor(value), por ejemplo 2.9 -> 2, -2.9 -> -3. El resultado debe caber en Int32 con
# signo; evita valores no finitos y fuera de rango. Después del redondeo, el resultado debe ser
# finito y estar entre -2147483648 y 2147483647. NaN, infinito y resultados fuera del intervalo
# generan un error capturable con TRY/CATCH; FINALLY se ejecuta. Una asignación fallida conserva
# el valor anterior. El número no se limita ni se sustituye por el mínimo Integer. Se aplica a
# CInt, CLng, Int y Fix; el texto no válido sigue convirtiéndose en 0.

SUB Main()
    # value=2.9. Redondear hacia abajo produce Integer 2, que devuelve Main.

    RETURN Int(2.9)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=2.9. Redondear hacia abajo produce Integer 2, que devuelve Main.

### Int — 2

```vb
# Int — 2
#
# Int(value) redondea un número Basic hacia menos infinito.
#
# Integer: floor(value), por ejemplo 2.9 -> 2, -2.9 -> -3. El resultado debe caber en Int32 con
# signo; evita valores no finitos y fuera de rango. Después del redondeo, el resultado debe ser
# finito y estar entre -2147483648 y 2147483647. NaN, infinito y resultados fuera del intervalo
# generan un error capturable con TRY/CATCH; FINALLY se ejecuta. Una asignación fallida conserva
# el valor anterior. El número no se limita ni se sustituye por el mínimo Integer. Se aplica a
# CInt, CLng, Int y Fix; el texto no válido sigue convirtiéndose en 0.

SUB Main()
    # value=-2.9. Redondear hacia abajo da -3; truncar hacia cero daría -2. Main devuelve Integer
    # -3.

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=-2.9. Redondear hacia abajo da -3; truncar hacia cero daría -2. Main devuelve Integer -3.

### Int — 3

```vb
# Int — 3
#
# Int(value) redondea un número Basic hacia menos infinito.
#
# Integer: floor(value), por ejemplo 2.9 -> 2, -2.9 -> -3. El resultado debe caber en Int32 con
# signo; evita valores no finitos y fuera de rango. Después del redondeo, el resultado debe ser
# finito y estar entre -2147483648 y 2147483647. NaN, infinito y resultados fuera del intervalo
# generan un error capturable con TRY/CATCH; FINALLY se ejecuta. Una asignación fallida conserva
# el valor anterior. El número no se limita ni se sustituye por el mínimo Integer. Se aplica a
# CInt, CLng, Int y Fix; el texto no válido sigue convirtiéndose en 0.

SUB Main()
    # WholeUnits recibe total=27 y size=5. size<=0 devuelve 0; en otro caso Int(total/size) redondea
    # 5.4 hacia abajo. Main devuelve 5 unidades completas. Se define la función y sus dos
    # parámetros.

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WholeUnits recibe total=27 y size=5. size<=0 devuelve 0; en otro caso Int(total/size) redondea 5.4 hacia abajo. Main devuelve 5 unidades completas. Se define la función y sus dos parámetros.

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
