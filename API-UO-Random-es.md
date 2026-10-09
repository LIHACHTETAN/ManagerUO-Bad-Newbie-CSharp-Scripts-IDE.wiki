# UO.Random

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elige un entero pseudoaleatorio. Random(min,max) incluye ambos límites; la forma anterior Random(max) excluye el límite superior.

## Sintaxis exacta

```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

## Parámetros

- `min` — Límite inferior, solo con dos argumentos. Entero con signo de 32 bits entre -2147483648 y 2147483647; debe ser <= max.
- `max` — Dos argumentos: límite superior incluido, cualquier Integer con signo. Un argumento: límite superior excluido, 0..2147483647. Random(0) devuelve 0.

## Devuelve

Integer — un número elegido, no un booleano ni un serial. Dos argumentos: min <= resultado <= max. Un argumento positivo: 0 <= resultado < max. Se permiten repeticiones.

## Comportamiento

- No existe la forma sin argumentos. Límites iguales devuelven ese valor. Límites invertidos o un único argumento negativo causan un error del script; no se intercambian.
- Se admite todo el intervalo con signo de 32 bits sin desbordar max+1. Para fracciones discretas, divida enteros: Random(0,100)/100.0.
- El generador pertenece al runtime del script; las llamadas simultáneas se sincronizan. No hay parámetro seed y es diferente de BASIC Rnd. Guarde el resultado para reutilizarlo.
- La llamada es local: no espera, no mueve ni envía paquetes. Compruebe las coordenadas aleatorias; Random(0)=0 no crea un índice válido en un array vacío.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Random

Devuelve un número entero aleatorio. El nuevo formulario UO.Random(min, max) selecciona el número DE min A max, inclusive. Se mantiene la forma anterior UO.Random(max): selecciona desde 0 hasta max−1. El resultado puede almacenarse en una variable y usarse como retraso, coordenada, índice o condición.

Formularios registrados:
```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

Se admiten exactamente dos formularios: UO.Random(max) y UO.Random(min, max). Una llamada sin argumentos no se registra. Para un rango "desde y hasta", utilice dos argumentos.

Fragmento probado C#:
```csharp
public int Random(int max)
        {
            lock (randomSync) return random.Next(max);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Random`.

#### 2. Random

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Random(5, 5) siempre devuelve 5. Random(10, 1) informa un error de rango: los límites no se intercambian silenciosamente. Random(-10, -1) es correcto porque −10 es menor que −1.

Fragmento probado C#:
```csharp
public int Random(int min, int max)
        {
            if (min > max)
                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");
            if (min == max) return min;
            long count = (long)max - min + 1;
            lock (randomSync)
            {
                if (count <= int.MaxValue)
                    return (int)(min + (long)random.Next((int)count));

                // Inclusive Int32.MaxValue and the full signed range must not
                // overflow. Rejection avoids modulo bias; reuse the four bytes.
                const ulong domain = 1UL << 32;
                ulong limit = domain - domain % (ulong)count;
                uint sample;
                do
                {
                    random.NextBytes(randomRangeBytes);
                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);
                } while (sample >= limit);
                return (int)(min + (long)(sample % (ulong)count));
            }
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Random`.

Integer es un número entero pseudoaleatorio. Con dos argumentos min ≤ resultado ≤ max; Ambas fronteras pueden caer. Con un argumento positivo, 0 ≤ resultado < max. Es aceptable repetir un número previamente sorteado: el equipo no selecciona números sin repeticiones.


## Ejemplos

### Lanzar un dado

```vb
# Lanzar un dado
#
# Elige un entero pseudoaleatorio. Random(min,max) incluye ambos límites; la forma anterior
# Random(max) excluye el límite superior.
#
# Integer — un número elegido, no un booleano ni un serial. Dos argumentos: min <= resultado <=
# max. Un argumento positivo: 0 <= resultado < max. Se permiten repeticiones.

SUB Main()
    # min=1 y max=6 incluyen los seis valores. roll guarda una elección; STR la convierte en texto.
    # Otra llamada puede producir el mismo valor.

    VAR roll = UO.Random(1, 6)
    UO.Print(STR(roll))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- min=1 y max=6 incluyen los seis valores. roll guarda una elección; STR la convierte en texto. Otra llamada puede producir el mismo valor.

### Esperar un intervalo aleatorio

```vb
# Esperar un intervalo aleatorio
#
# Elige un entero pseudoaleatorio. Random(min,max) incluye ambos límites; la forma anterior
# Random(max) excluye el límite superior.
#
# Integer — un número elegido, no un booleano ni un serial. Dos argumentos: min <= resultado <=
# max. Un argumento positivo: 0 <= resultado < max. Se permiten repeticiones.

SUB Main()
    # min=350 y max=700 son límites incluidos en milisegundos. Random calcula delay; UO.Wait(delay)
    # realiza la espera. Respete el retraso mínimo necesario para el servidor.

    VAR delay = UO.Random(350, 700)
    UO.Print(STR(delay))
    UO.Wait(delay)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- min=350 y max=700 son límites incluidos en milisegundos. Random calcula delay; UO.Wait(delay) realiza la espera. Respete el retraso mínimo necesario para el servidor.

### Índices anteriores y límites iguales

```vb
# Índices anteriores y límites iguales
#
# Elige un entero pseudoaleatorio. Random(min,max) incluye ambos límites; la forma anterior
# Random(max) excluye el límite superior.
#
# Integer — un número elegido, no un booleano ni un serial. Dos argumentos: min <= resultado <=
# max. Un argumento positivo: 0 <= resultado < max. Se permiten repeticiones.

SUB Main()
    # Random(10) da 0..9, nunca 10. Random(7,7) siempre da 7. Random(-2,2) puede dar -2,-1,0,1,2.
    # Cada expresión realiza una elección independiente.

    VAR index = UO.Random(10)
    VAR fixedValue = UO.Random(7, 7)
    VAR offset = UO.Random(-2, 2)
    UO.Print(STR(index) + ', ' + STR(fixedValue) + ', ' + STR(offset))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Random(10) da 0..9, nunca 10. Random(7,7) siempre da 7. Random(-2,2) puede dar -2,-1,0,1,2. Cada expresión realiza una elección independiente.

---

[ru](API-UO-Random) · [en](API-UO-Random-en) · [uk](API-UO-Random-uk) · [de](API-UO-Random-de) · [fr](API-UO-Random-fr) · [it](API-UO-Random-it) · [es](API-UO-Random-es) · [zh-tw](API-UO-Random-zh-tw) · [ja](API-UO-Random-ja) · [ko](API-UO-Random-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
