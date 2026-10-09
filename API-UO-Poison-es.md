# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.

## Sintaxis exacta

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## Parámetros

- `target` — Opcional serial/alias de destino. Sin argumentos, solo UseSkill("Poisoning"). Con argumento - UseSkillAtTarget("Poisoning", target).

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- El comando legacy registrado no es resistencia al veneno ni estado de veneno getter. La rama llama a la habilidad y la descarta 1/0.
- En un formulario con gol, UseSkillAtTarget comprueba si hay un serial positivo, prepara el gol antes de solicitar la habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.

El comando legacy registrado no es resistencia al veneno ni estado de veneno getter. La rama llama a la habilidad y la descarta 1/0.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

El comando legacy registrado no es resistencia al veneno ni estado de veneno getter. La rama llama a la habilidad y la descarta 1/0.

En un formulario con gol, UseSkillAtTarget comprueba si hay un serial positivo, prepara el gol antes de solicitar la habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UseSkillAtTarget`.

#### 3. UseSkillCore

En un formulario con gol, UseSkillAtTarget comprueba si hay un serial positivo, prepara el gol antes de solicitar la habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UseSkillCore`.

En un formulario con gol, UseSkillAtTarget comprueba si hay un serial positivo, prepara el gol antes de solicitar la habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.

    # Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.
    UO.Poison()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.

### Opción explícita

```vb
# Opción explícita
#
# Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El comando legacy registrado no es resistencia o estado de veneno getter
    # envenenamiento La rama llama a la habilidad y la descarta 1/0.

    # El comando legacy registrado no es resistencia al veneno ni estado de veneno getter. La rama llama a la habilidad y la descarta 1/0.
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El comando legacy registrado no es resistencia al veneno ni estado de veneno getter. La rama llama a la habilidad y la descarta 1/0.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Utiliza la habilidad Poisoning, si es necesario, en un objetivo determinado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En el formulario con la portería UseSkillAtTarget comprueba el positivo serial, prepara la portería antes de la petición.
    # habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.

    # En un formulario con gol, UseSkillAtTarget comprueba si hay un serial positivo, prepara el gol antes de solicitar la habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En un formulario con gol, UseSkillAtTarget comprueba si hay un serial positivo, prepara el gol antes de solicitar la habilidad; si la habilidad no es aceptada, cancela target. No se garantiza el envenenamiento del objetivo por parte del servidor.

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
