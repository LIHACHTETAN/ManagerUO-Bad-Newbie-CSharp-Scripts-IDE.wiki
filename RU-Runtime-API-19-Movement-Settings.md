[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Настройки движения

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Начальные настройки поиска пути

В новом контексте скрипта `UO.moveHeuristicMult()` равен `120`, а `UO.moveTurnCost()` — `14`. Явное значение, заданное скриптом, сохраняется для его следующих команд движения. Множитель `100` означает обычную оценку расстояния с диагоналями; больший множитель обычно ускоряет поиск, но не гарантирует кратчайшего пути. Меньшее значение может значительно увеличить время расчёта. Стоимость поворота `0` отключает дополнительный штраф за смену направления. Это настройки поиска пути, а не скорости персонажа или ограничения `UO.LimitMove`.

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
### [UO.moveCheckStamina](RU-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Движение](RU-UO-Topic-movement)

Минимальная выносливость для команд движения.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](RU-UO-Topic-movement-Part-2#uo-moveopendoor)

[Движение](RU-UO-Topic-movement)

Попытки открыть двери по ходу движения.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](RU-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Движение](RU-UO-Topic-movement)

Разрешение диагонали между клетками при одной заблокированной боковой клетке.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](RU-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Движение](RU-UO-Topic-movement)

Разрешение попытки прохода сквозь персонажей.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Движение](RU-UO-Topic-movement)

Задаёт интервал шага ходьбы верхом. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Движение](RU-UO-Topic-movement)

Задаёт интервал шага ходьбы пешком. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
<!-- EXECUTION-OWNERSHIP -->

## Состояние выполнения и игровые настройки

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Галочка C# IDE в GUI управляет редактором, а не выполнением движка. Явное разрешение модуля сессии в Manager — отдельное управление.

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
