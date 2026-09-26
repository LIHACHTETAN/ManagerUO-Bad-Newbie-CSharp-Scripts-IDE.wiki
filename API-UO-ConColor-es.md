# UO.ConColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece el hue UO de los siguientes mensajes de sistema de este runtime.

## Sintaxis exacta

```text
UO.ConColor(color:Any) -> Unit
```

## Parámetros

- `color` — Hue de UO, no RGB. Número o cadena hexadecimal; se usan los 16 bits inferiores. No es un graphic/type. Los ejemplos eligen 0x0044.

## Devuelve

Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

## Comportamiento

- Afecta a los siguientes UO.ClientPrint, UO.AddToJournal y UO.AddToSystemJournal. No recolorea líneas anteriores ni cambia SpeechHue del perfil o UO.Print sin color. No hay un getter del color anterior: guarda tu hue normal en una variable.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Funciones internas: de la llamada al resultado

Establece el hue UO de los siguientes mensajes de sistema de este runtime.

#### 1. ConColor

Hue de UO, no RGB. Número o cadena hexadecimal; se usan los 16 bits inferiores. No es un graphic/type. Los ejemplos eligen 0x0044.

Afecta a los siguientes UO.ClientPrint, UO.AddToJournal y UO.AddToSystemJournal. No recolorea líneas anteriores ni cambia SpeechHue del perfil o UO.Print sin color. No hay un getter del color anterior: guarda tu hue normal en una variable.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ConColor`.

#### 2. SystemMessage

Afecta a los siguientes UO.ClientPrint, UO.AddToJournal y UO.AddToSystemJournal. No recolorea líneas anteriores ni cambia SpeechHue del perfil o UO.Print sin color. No hay un getter del color anterior: guarda tu hue normal en una variable.

Usa el color de sistema de este runtime: inicialmente 0x0440, modificable con UO.ConColor. La entrada es local; el nombre no implica enviar al servidor.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SystemMessage`.




## Ejemplos

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Establece el hue UO de los siguientes mensajes de sistema de este runtime.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # 0x0044 pasa a ser el color de la siguiente línea de sistema. ConColor no imprime nada por sí
    # mismo.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0044 pasa a ser el color de la siguiente línea de sistema. ConColor no imprime nada por sí mismo.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Establece el hue UO de los siguientes mensajes de sistema de este runtime.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # Print simple conserva 0x03B2, mientras que AddToJournal usa 0x0044. Ambos mensajes son
    # locales.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Print simple conserva 0x03B2, mientras que AddToJournal usa 0x0044. Ambos mensajes son locales.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Establece el hue UO de los siguientes mensajes de sistema de este runtime.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # usualHue=0x0440 es un color normal elegido explícitamente, no un valor anterior leído. TRY usa
    # temporalmente 0x0035; FINALLY restaura usualHue y la siguiente línea vuelve al color normal.

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- usualHue=0x0440 es un color normal elegido explícitamente, no un valor anterior leído. TRY usa temporalmente 0x0035; FINALLY restaura usualHue y la siguiente línea vuelve al color normal.

[Русский](API-UO-ConColor) · [English](API-UO-ConColor-en) · [Українська](API-UO-ConColor-uk) · [Deutsch](API-UO-ConColor-de) · [Français](API-UO-ConColor-fr) · [Italiano](API-UO-ConColor-it) · [Español](API-UO-ConColor-es) · [繁體中文](API-UO-ConColor-zh-tw) · [日本語](API-UO-ConColor-ja) · [한국어](API-UO-ConColor-ko)
