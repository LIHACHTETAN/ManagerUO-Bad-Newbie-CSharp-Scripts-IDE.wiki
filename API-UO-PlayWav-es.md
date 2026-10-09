# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Reproduce un archivo de audio local.

## Sintaxis exacta

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## Parámetros

- `file` — Ruta al archivo de audio. La ruta absoluta se conserva, la ruta relativa se resuelve a partir de CUOEnviroment.ExecutablePath. La extensión en sí no está marcada: el archivo dice SoundEffect.FromStream.
- `FileName` — Ruta al archivo de audio. La ruta absoluta se conserva, la ruta relativa se resuelve a partir de CUOEnviroment.ExecutablePath. La extensión en sí no está marcada: el archivo dice SoundEffect.FromStream.

## Devuelve

Integer Boolean: 1 - sound.Play() aceptado, 0 - sin archivo, error en la reproducción o error detectado. Este no es el final de la reproducción.

## Comportamiento

- Bridge abre el archivo para leer, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada _sounds y elimina/Dispose los antiguos cuando se alcanza el límite.
- Si un archivo/error no existe, se muestra un mensaje, el resultado es 0. El comando no espera el final del sonido y no transfiere el archivo al servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. PlayWav

Reproduce un archivo de audio local.

Bridge abre el archivo para leer, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada _sounds y elimina/Dispose los antiguos cuando se alcanza el límite.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `PlayWav`.

#### 2. PlayWav

Bridge abre el archivo para leer, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada _sounds y elimina/Dispose los antiguos cuando se alcanza el límite.

Integer Boolean: 1 - sound.Play() aceptado, 0 - sin archivo, error en la reproducción o error detectado. Este no es el final de la reproducción.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PlayWav`.

Si un archivo/error no existe, se muestra un mensaje, el resultado es 0. El comando no espera el final del sonido y no transfiere el archivo al servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Reproduce un archivo de audio local.
#
# Integer Boolean: 1 - sound.Play() aceptado, 0 - sin archivo, error de reproducción o capturado
# error. Este no es el final de la reproducción.

Sub Main()
    # Reproduce un archivo de audio local.

    # Reproduce un archivo de audio local.
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Reproduce un archivo de audio local.

### Opción explícita

```vb
# Opción explícita
#
# Reproduce un archivo de audio local.
#
# Integer Boolean: 1 - sound.Play() aceptado, 0 - sin archivo, error de reproducción o capturado
# error. Este no es el final de la reproducción.

Sub Main()
    # Bridge abre el archivo para leer, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en
    # lista limitada _sounds y elimina/Dispose los antiguos cuando se alcanza el límite.

    # Bridge abre el archivo para leer, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada _sounds y elimina/Dispose los antiguos cuando se alcanza el límite.
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge abre el archivo para leer, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada _sounds y elimina/Dispose los antiguos cuando se alcanza el límite.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Reproduce un archivo de audio local.
#
# Integer Boolean: 1 - sound.Play() aceptado, 0 - sin archivo, error de reproducción o capturado
# error. Este no es el final de la reproducción.

Sub Main()
    # Si un archivo/error no existe, se muestra un mensaje, el resultado es 0. El equipo no espera al final
    # suena y no transfiere el archivo al servidor.

    # Si un archivo/error no existe, se muestra un mensaje, el resultado es 0. El comando no espera el final del sonido y no transfiere el archivo al servidor.
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Si un archivo/error no existe, se muestra un mensaje, el resultado es 0. El comando no espera el final del sonido y no transfiere el archivo al servidor.

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
