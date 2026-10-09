# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

## Sintaxis exacta

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## Parámetros

- `serialValue` — Numere hasta NumberConversions.ToInt, luego unsigned uint, conservando los bits. Para un alias, primero obtenga GetSerial/Hex2Int.

## Devuelve

String - dígitos de base regular 26 con A=0..Z=25. Cero da "A". Este no es hex ni un nombre de objeto.

## Comportamiento

- El algoritmo inserta la letra A + value % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna Excel A1.
- EUO2Inj realiza la conversión inversa a la cadena hex. La codificación no crea un objeto y no lo solicita al cliente.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Inj2EUO

Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

El algoritmo inserta la letra A + value % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna Excel A1.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Inj2EUO`.

#### 2. EUO2Inj

El algoritmo inserta la letra A + value % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna Excel A1.

String - dígitos de base regular 26 con A=0..Z=25. Cero da "A". Este no es hex ni un nombre de objeto.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `EUO2Inj`.

EUO2Inj realiza la conversión inversa a la cadena hex. La codificación no crea un objeto y no lo solicita al cliente.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Codifica el número de bits 32 serial con las letras A..Z para EasyUO.
#
# String - dígitos de base regular 26 con A=0..Z=25. Cero da "A". Este no es hex ni un nombre de objeto.

Sub Main()
    # Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

    # Codifica el número de bits 32 serial con las letras A..Z para EasyUO.
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

### Opción explícita

```vb
# Opción explícita
#
# Codifica el número de bits 32 serial con las letras A..Z para EasyUO.
#
# String - dígitos de base regular 26 con A=0..Z=25. Cero da "A". Este no es hex ni un nombre de objeto.

Sub Main()
    # El algoritmo inserta la letra A + value % 26 a la izquierda y divide uint por 26 a cero. Este es tuyo
    # conversión del proyecto, no el número de columna Excel A1.

    # El algoritmo inserta la letra A + value % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna Excel A1.
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El algoritmo inserta la letra A + value % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna Excel A1.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Codifica el número de bits 32 serial con las letras A..Z para EasyUO.
#
# String - dígitos de base regular 26 con A=0..Z=25. Cero da "A". Este no es hex ni un nombre de objeto.

Sub Main()
    # EUO2Inj realiza la conversión inversa a la cadena hex. La codificación no crea un objeto y no
    # lo solicita al cliente.

    # EUO2Inj realiza la conversión inversa a la cadena hex. La codificación no crea un objeto y no lo solicita al cliente.
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- EUO2Inj realiza la conversión inversa a la cadena hex. La codificación no crea un objeto y no lo solicita al cliente.

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
