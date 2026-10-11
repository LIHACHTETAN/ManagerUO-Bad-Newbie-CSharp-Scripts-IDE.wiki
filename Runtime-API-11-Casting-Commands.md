[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Команди каста

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-cast"></a>
### [UO.Cast](UO-Topic-magic#uo-cast)

[Магія](UO-Topic-magic)

Надсилає запит на застосування заклинання/навички. Рядкова форма з одним аргументом повертає 1 при прийнятті запиту клієнтом та 0 при невідомому імені або відмові. Це не є підтвердженням успішного ефекту на сервері. Форма з target спочатку ставить за мету чергу, потім відправляє дію. Компактні форми з target=0/-1 шукають персонажа за фільтрами; явний serial використовується безпосередньо. Останній прапор UO.Wait/waitTarget включає очікування витрачання черги target до 1000 мс; при тайм-ауті повертається 0 і черга очищається. Прапор не є тривалістю у мілісекундах.

<a id="api-uo-castability"></a>
### [UO.CastAbility](UO-Topic-magic#uo-castability)

[Магія](UO-Topic-magic)

Активує здатність зброї по її імені або числовому ID. CastAbility є аліасом UseAbility. Повертає 0 при невірному ID/відсутності персонажа; Прийняття запиту не гарантує успішного удару на сервері.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](UO-Topic-magic#uo-casttoobject)

[Магія](UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](UO-Topic-magic#uo-isactivespellability)

[Магія](UO-Topic-magic)

Повертає true , якщо зазначене заклинання чи здатність на даний момент активні на персонажі, інакше false .

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](UO-Topic-magic#uo-ticksspell)

[Магія](UO-Topic-magic)

Повертає збережене значення UO.Timer на момент прийнятого запиту каста. Одиниця - десята частка секунди; не підтверджує результату заклинання.
