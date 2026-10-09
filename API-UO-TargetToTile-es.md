# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.

## Sintaxis exacta

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## Parámetros

- `Tile` — Azulejo Graphic/type, 0..65535, no serial. Cero indica un objetivo de coordenadas sin gráficos especificados.
- `X` — Coordenada mundial X en el mapa actual, 0..65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `x` — Coordenada mundial X en el mapa actual, 0..65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `Y` — Coordenada mundial Y en el mapa actual, 0..65535.
- `y` — Coordenada mundial Y en el mapa actual, 0..65535.
- `Z` — La altura del punto de juego, para la red target use -128..127. Esto no es un piso ni una capa de equipo.
- `z` — La altura del punto de juego, para la red target use -128..127. Esto no es un piso ni una capa de equipo.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Este comando no procesa el ClientRequest* local y otras miras callback.
- Un objetivo con graphic=0 requiere una mira; La mira del objeto no acepta el suelo.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.

Formularios registrados:
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Fragmento probado C#:
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Este comando no procesa las miras locales ClientRequest* y otras callback.

Fragmento probado C#:
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TargetToTile`.

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Responder a vista abierta

```vb
# Responder a vista abierta
#
# Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # Los parámetros dan un ejemplo de un punto real: reemplaza las coordenadas y graphic con los valores deseados.
    # No se agrega nada a la cola de alcance futuro.

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los parámetros dan un ejemplo de un punto real: reemplaza las coordenadas y graphic con los valores deseados.
- No se agrega nada a la cola de alcance futuro.

### Primero espera la vista.

```vb
# Primero espera la vista.
#
# Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # 3000: espera máxima en milisegundos; se debe realizar la acción solicitada por la vista
    # antes.
    # El comando se llama solo después de que aparece la vista; la acción del juego puede entonces terminar
    # fallo del servidor.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 3000: espera máxima en milisegundos; La acción que solicitó la vista debe realizarse previamente.
- El comando se llama solo después de que aparece la vista; La acción del juego puede entonces terminar en una falla del servidor.

### Comprobar si hay respuesta diferida

```vb
# Comprobar si hay respuesta diferida
#
# Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # CancelTarget cierra el ámbito anterior y borra la cola.
    # A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola sigue siendo 0 si es diferente.
    # El guión no lo cambió.

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CancelTarget cierra el ámbito anterior y borra la cola.
- A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola sigue siendo 0 a menos que otro script la haya cambiado.

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
