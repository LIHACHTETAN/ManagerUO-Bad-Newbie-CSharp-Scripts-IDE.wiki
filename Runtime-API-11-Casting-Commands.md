[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Команди каста

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-cast"></a>
### [UO.Cast](UO-Topic-magic#uo-cast)

[Магія](UO-Topic-magic)

Запитує застосування заклинання за назвою. Рівно один параметр: spellName, наприклад UO.Cast("Heal"). Мета вибирається окремо: мишкою прицілом, що з'явився, або через WaitTargetObject перед Cast. Прийняття запиту не підтверджує успішного ефекту.


<a id="api-uo-castability"></a>
### [UO.CastAbility](UO-Topic-magic#uo-castability)

[Магія](UO-Topic-magic)

Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної здатності знімає вибір.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](UO-Topic-magic#uo-casttoobject)

[Магія](UO-Topic-magic)

Ставить очікувану об'єктну мету і відправляє заклинання на ім'я або числове ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](UO-Topic-magic#uo-isactivespellability)

[Магія](UO-Topic-magic)

Перевіряє, чи сервер про активний стан обраної здатності/заклинання. Корисна перед повторною активацією здатності, що підтримується. Сама нічого не включає, не кастує та не вибирає мету.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](UO-Topic-magic#uo-ticksspell)

[Магія](UO-Topic-magic)

Читає збережену позначку TicksSpell.
