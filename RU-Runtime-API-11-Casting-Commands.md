[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Команды каста

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-cast"></a>
### [UO.Cast](RU-UO-Topic-magic#uo-cast)

[Магия](RU-UO-Topic-magic)

Отправляет запрос на применение заклинания/навыка. Строковая форма с одним аргументом возвращает 1 при принятии запроса клиентом и 0 при неизвестном имени или отказе. Это не подтверждение успешного эффекта на сервере. Форма с target сначала ставит цель в очередь, затем отправляет действие. Компактные формы с target=0/-1 ищут персонажа по фильтрам; явный serial используется напрямую. Последний флаг UO.Wait/waitTarget включает ожидание расходования очереди target до 1000 мс; при тайм-ауте возвращается 0 и очередь очищается. Флаг не является длительностью в миллисекундах.

<a id="api-uo-castability"></a>
### [UO.CastAbility](RU-UO-Topic-magic#uo-castability)

[Магия](RU-UO-Topic-magic)

Активирует способность оружия по её имени или числовому ID. CastAbility является алиасом UseAbility. Возвращает 0 при неверном ID/отсутствии персонажа; принятие запроса не гарантирует успешный удар на сервере.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](RU-UO-Topic-magic#uo-casttoobject)

[Магия](RU-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](RU-UO-Topic-magic#uo-isactivespellability)

[Магия](RU-UO-Topic-magic)

Возвращает true , если указанное заклинание или способность в данный момент активны на персонаже, иначе false .

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](RU-UO-Topic-magic#uo-ticksspell)

[Магия](RU-UO-Topic-magic)

Возвращает сохранённое значение UO.Timer на момент принятого запроса каста. Единица — десятая доля секунды; не подтверждает результат заклинания.
