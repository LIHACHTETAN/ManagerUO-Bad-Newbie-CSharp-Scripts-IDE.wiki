# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve una fracción pseudoaleatoria con control de secuencia.

## Sintaxis exacta

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## Parámetros

- `seedMode` — Número opcional. >0 o ausencia - el siguiente número; 0 - repite el último (lo crea la primera vez que se llama); <0: reinicializa la secuencia usando este valor y devuelve su primer número.

## Devuelve

Decimal en el medio intervalo [0,1): 0 es aceptable, 1 no se devuelve. Este no es un todo aleatorio. La secuencia pertenece al actual runtime y no está destinada a criptografía.

## Comportamiento

- Un valor negativo reinicia el generador cada vez. Para continuar después de Rnd(-123), llame a Rnd() o Rnd(1), en lugar de Rnd(-123) nuevamente.
- Para números enteros en el rango inclusivo, utilice Random(min,max).

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BasicRnd

Devuelve una fracción pseudoaleatoria con control de secuencia. Un valor negativo reinicia el generador cada vez. Para continuar después de Rnd(-123), llame a Rnd() o Rnd(1), en lugar de Rnd(-123) nuevamente. Para números enteros en el rango inclusivo, utilice Random(min,max).

```csharp
private double BasicRnd() => BasicRnd(1d);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicRnd`.

#### 2. BasicRnd

El método `BasicRnd` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicRnd`.

#### 3. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

#### 4. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: Decimal en el medio intervalo [0,1): 0 es aceptable, 1 no se devuelve. Este no es un todo aleatorio. La secuencia pertenece al actual runtime y no está destinada a criptografía.


## Ejemplos

### Nueva fracción aleatoria

```vb
# Nueva fracción aleatoria
#
# Devuelve una fracción pseudoaleatoria con control de secuencia.
#
# Decimal en el medio intervalo [0,1): 0 es aceptable, 1 no se devuelve. Este no es un todo
# aleatorio. La secuencia pertenece al actual runtime y no está destinada a criptografía.

SUB Main()
    # No hay argumentos: se toma el siguiente elemento de la secuencia.
    # El resultado es nada menos que 0 y estrictamente inferior a 1.

    # No hay argumentos: se toma el siguiente elemento de la secuencia.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos: se toma el siguiente elemento de la secuencia.
- El resultado es nada menos que 0 y estrictamente inferior a 1.

### Repetir el último resultado

```vb
# Repetir el último resultado
#
# Devuelve una fracción pseudoaleatoria con control de secuencia.
#
# Decimal en el medio intervalo [0,1): 0 es aceptable, 1 no se devuelve. Este no es un todo
# aleatorio. La secuencia pertenece al actual runtime y no está destinada a criptografía.

SUB Main()
    # seedMode=0 repite el resultado ya creado.
    # La comparación arrojará 1 si entre estas líneas no hubo otra llamada a Rnd en el mismo
    # runtime.

    # seedMode=0 repite el resultado ya creado.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- seedMode=0 repite el resultado ya creado.
- La comparación arrojará 1 si entre estas líneas no hubo otra llamada a Rnd en el mismo runtime.

### Secuencia reproducible

```vb
# Secuencia reproducible
#
# Devuelve una fracción pseudoaleatoria con control de secuencia.
#
# Decimal en el medio intervalo [0,1): 0 es aceptable, 1 no se devuelve. Este no es un todo
# aleatorio. La secuencia pertenece al actual runtime y no está destinada a criptografía.

SUB Main()
    # -123 restablece la secuencia; una llamada sin argumento la continúa.
    # El primero y repeated coincidirán. El reinicio repetido no produce second.

    # -123 restablece la secuencia; una llamada sin argumento la continúa.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- -123 restablece la secuencia; una llamada sin argumento la continúa.
- El primero y repeated coincidirán. El reinicio repetido no produce second.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
