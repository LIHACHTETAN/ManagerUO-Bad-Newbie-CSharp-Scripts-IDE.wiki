# UO.UOSayColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía al servidor el habla normal del personaje, por ejemplo una petición al banquero o una orden a una mascota.

## Sintaxis exacta

```text
UO.UOSayColor(Text:Any, Color:Any) -> Unit
```

## Parámetros

- `Text` — Texto del mensaje. Une números explícitamente con CStr; nombres y coordenadas no se sustituyen automáticamente. Las comillas delimitan la cadena y no se envían.
- `Color` — Hue de UO, no RGB. Número o cadena hexadecimal; se usan los 16 bits inferiores. No es un graphic/type. Los ejemplos eligen 0x0044. Desde el protocolo 2.0.0 se envía habla Unicode; versiones anteriores usan ASCII. SayU no fuerza Unicode en un protocolo antiguo. Sin color explícito se usa SpeechHue del perfil; 0xFFFF en UO.UOSayColor también lo selecciona. El texto no se ejecuta como código.

## Devuelve

Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

## Comportamiento

- Requiere un personaje conectado. Envía habla normal sin interpretar el prefijo de comandos Basic. bank y Shadow follow me son frases de ejemplo: adáptalas al servidor y al nombre de la mascota. Alcance, permisos y reacción del NPC dependen del servidor; no espera un gump ni garantiza una acción.
- Desde el protocolo 2.0.0 se envía habla Unicode; versiones anteriores usan ASCII. SayU no fuerza Unicode en un protocolo antiguo. Sin color explícito se usa SpeechHue del perfil; 0xFFFF en UO.UOSayColor también lo selecciona. El texto no se ejecuta como código.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Funciones internas: de la llamada al resultado

Requiere un personaje conectado. Envía habla normal sin interpretar el prefijo de comandos Basic. bank y Shadow follow me son frases de ejemplo: adáptalas al servidor y al nombre de la mascota. Alcance, permisos y reacción del NPC dependen del servidor; no espera un gump ni garantiza una acción.

#### 1. ExecuteClientApiCompatibility

Texto del mensaje. Une números explícitamente con CStr; nombres y coordenadas no se sustituyen automáticamente. Las comillas delimitan la cadena y no se envían.

Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. Say

Envía al servidor el habla normal del personaje, por ejemplo una petición al banquero o una orden a una mascota.

Requiere un personaje conectado. Envía habla normal sin interpretar el prefijo de comandos Basic. bank y Shadow follow me son frases de ejemplo: adáptalas al servidor y al nombre de la mascota. Alcance, permisos y reacción del NPC dependen del servidor; no espera un gump ni garantiza una acción.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Say`.

#### 3. Say

Hue de UO, no RGB. Número o cadena hexadecimal; se usan los 16 bits inferiores. No es un graphic/type. Los ejemplos eligen 0x0044.

Desde el protocolo 2.0.0 se envía habla Unicode; versiones anteriores usan ASCII. SayU no fuerza Unicode en un protocolo antiguo. Sin color explícito se usa SpeechHue del perfil; 0xFFFF en UO.UOSayColor también lo selecciona. El texto no se ejecuta como código.

Código del proyecto: `src/ClassicUO.Client/Game/GameActions.cs`; función `Say`.




## Ejemplos

### Pedir al banquero

```vb
# Pedir al banquero
#
# Envía al servidor el habla normal del personaje, por ejemplo una petición al banquero o una
# orden a una mascota.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # Se comprueba Connected antes de enviar. bank es una frase, no un nombre API. Normalmente
    # requiere un NPC adecuado cerca; cambia la frase según tu servidor.

    IF UO.Connected() THEN
        UO.UOSayColor("bank", 0x0044)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se comprueba Connected antes de enviar. bank es una frase, no un nombre API. Normalmente requiere un NPC adecuado cerca; cambia la frase según tu servidor.

### Dar una orden a una mascota por nombre

```vb
# Dar una orden a una mascota por nombre
#
# Envía al servidor el habla normal del personaje, por ejemplo una petición al banquero o una
# orden a una mascota.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # petName es el nombre de tu mascota, aquí Shadow. Forma Shadow follow me para que la mascota te
    # siga. UO.Follow, en cambio, mueve a tu personaje.

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSayColor(petName + " follow me", 0x0044)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- petName es el nombre de tu mascota, aquí Shadow. Forma Shadow follow me para que la mascota te siga. UO.Follow, en cambio, mueve a tu personaje.

### Pedir banco solo con sobrepeso

```vb
# Pedir banco solo con sobrepeso
#
# Envía al servidor el habla normal del personaje, por ejemplo una petición al banquero o una
# orden a una mascota.
#
# Unit: no devuelve valor. Llámalo en una línea independiente; el resultado no es True/False, un
# serial ni una cantidad. El fin de la llamada no confirma una respuesta del servidor.

SUB Main()
    # RequestBankIfHeavy comprueba conexión y límite positivo conocido. Solo con sobrepeso envía
    # bank y devuelve 1 por la petición enviada; en otro caso 0. Es el resultado del auxiliar, no
    # del comando de habla.

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSayColor("bank", 0x0044)
    RETURN 1
END SUB
```

**Explicación de los parámetros y la ejecución:**

- RequestBankIfHeavy comprueba conexión y límite positivo conocido. Solo con sobrepeso envía bank y devuelve 1 por la petición enviada; en otro caso 0. Es el resultado del auxiliar, no del comando de habla.

[Русский](API-UO-UOSayColor) · [English](API-UO-UOSayColor-en) · [Українська](API-UO-UOSayColor-uk) · [Deutsch](API-UO-UOSayColor-de) · [Français](API-UO-UOSayColor-fr) · [Italiano](API-UO-UOSayColor-it) · [Español](API-UO-UOSayColor-es) · [繁體中文](API-UO-UOSayColor-zh-tw) · [日本語](API-UO-UOSayColor-ja) · [한국어](API-UO-UOSayColor-ko)
