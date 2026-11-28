[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Команды каста

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-cast"></a>
### [UO.Cast](RU-UO-Topic-magic#uo-cast)

[Магия](RU-UO-Topic-magic)

Запрашивает применение заклинания по названию. Ровно один параметр: spellName, например UO.Cast("Heal"). Цель выбирается отдельно: мышкой появившимся прицелом либо через WaitTargetObject перед Cast. Принятие запроса не подтверждает успешный эффект.


<a id="api-uo-castability"></a>
### [UO.CastAbility](RU-UO-Topic-magic#uo-castability)

[Магия](RU-UO-Topic-magic)

Переключает выбранную способность текущего оружия через UseAbility: повторный вызов уже выбранной способности снимает выбор.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](RU-UO-Topic-magic#uo-casttoobject)

[Магия](RU-UO-Topic-magic)

Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](RU-UO-Topic-magic#uo-isactivespellability)

[Магия](RU-UO-Topic-magic)

Проверяет, сообщил ли сервер об активном состоянии выбранной способности/заклинания. Полезна перед повторной активацией поддерживаемой способности. Сама ничего не включает, не кастует и не выбирает цель.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](RU-UO-Topic-magic#uo-ticksspell)

[Магия](RU-UO-Topic-magic)

Читает сохранённую отметку TicksSpell.
