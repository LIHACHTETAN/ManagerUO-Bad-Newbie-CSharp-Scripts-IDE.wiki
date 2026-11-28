[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Налаштування руху

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Типові налаштування пошуку шляху

Для нового контексту скрипту `UO.moveHeuristicMult()` дорівнює `120`, а `UO.moveTurnCost()` — `14`. Явне значення, задане скриптом, зберігається для його наступних команд руху. Множник `100` означає звичайну оцінку відстані з діагоналями; більший множник зазвичай прискорює пошук, але не гарантує найкоротшого шляху. Менше значення може суттєво збільшити час розрахунку. Вартість повороту `0` вимикає додатковий штраф за зміну напрямку. Це налаштування пошуку шляху, а не швидкості персонажа чи ліміту `UO.LimitMove`.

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
### [UO.moveCheckStamina](UO-Topic-movement-Part-2#uo-movecheckstamina)

[Рух](UO-Topic-movement)

Мінімальна витривалість для руху команд.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](UO-Topic-movement-Part-2#uo-moveopendoor)

[Рух](UO-Topic-movement)

Спроби відкрити двері під час руху.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](UO-Topic-movement-Part-2#uo-movethroughcorner)

[Рух](UO-Topic-movement)

Роздільна здатність діагоналі між клітинами при одній заблокованій бічній клітині.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](UO-Topic-movement-Part-2#uo-movethroughnpc)

[Рух](UO-Topic-movement)

Дозвіл спроби проходу крізь персонажів.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Рух](UO-Topic-movement)

Задає інтервал кроку ходьби верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Рух](UO-Topic-movement)

Задає інтервал кроку пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
<!-- EXECUTION-OWNERSHIP -->

## Стан виконання та ігрові налаштування

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Галочка C# IDE у GUI керує редактором, а не виконанням рушія. Явний дозвіл модуля сесії в Manager є окремим керуванням.

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)
