[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Tiempo de ejecución API — Configuración de movimiento

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Ajustes iniciales de búsqueda de ruta

En un contexto de script nuevo, `UO.moveHeuristicMult()` vale `120` y `UO.moveTurnCost()` vale `14`. El valor establecido explícitamente por el script se conserva para sus siguientes órdenes de movimiento. El multiplicador `100` utiliza la estimación habitual con diagonales; uno mayor suele acelerar la búsqueda, pero no garantiza la ruta más corta. Un valor menor puede aumentar mucho el tiempo de cálculo. El coste de giro `0` elimina la penalización adicional por cambiar de dirección. Estos ajustes afectan a la búsqueda de ruta, no a la velocidad del personaje ni al límite `UO.LimitMove`.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](ES-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Movimiento](ES-UO-Topic-movement)

Resistencia mínima para comandos de movimiento.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](ES-UO-Topic-movement-Part-2#uo-moveopendoor)

[Movimiento](ES-UO-Topic-movement)

Intenta abrir puertas en el sentido de la marcha.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](ES-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Movimiento](ES-UO-Topic-movement)

Resolución de la diagonal entre celdas con una celda lateral bloqueada.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](ES-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Movimiento](ES-UO-Topic-movement)

Permitir intentos de atravesar personajes.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Movimiento](ES-UO-Topic-movement)

Establece el intervalo de pasos para caminar a caballo. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Movimiento](ES-UO-Topic-movement)

Establece el intervalo de pasos para caminar. Úselo para reducir la velocidad intencionalmente o volver a la velocidad estándar. No puedes acelerar el movimiento más allá del tempo estándar con este comando.
<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
