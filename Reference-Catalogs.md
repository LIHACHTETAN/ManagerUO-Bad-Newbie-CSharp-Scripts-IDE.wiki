# Каталоги: что можно указать в параметрах

[Home](Home) · [API по задачам](UO-API-by-Topic) · [Все команды A–Z](Runtime-API-Alphabetical-Index)

Выберите, что хотите сделать. В каталоге — реальные названия и значения; по ссылке на команду — её синтаксис, параметры, результат и полные примеры.

| Задача | Куда перейти | Что найдёте |
| --- | --- | --- |
| Применить заклинание | [Все заклинания](Spell-Catalog) | 182 записи восьми школ, точные имена, глобальные ID, слова, реагенты и вызов Cast |
| Выбрать школу магии | [Magery](Spells-Magery) · [Necromancy](Spells-Necromancy) · [Chivalry](Spells-Chivalry) · [Bushido](Spells-Bushido) · [Ninjitsu](Spells-Ninjitsu) · [Spellweaving](Spells-Spellweaving) · [Mysticism](Spells-Mysticism) · [Mastery](Spells-Mastery) | Отдельный короткий список выбранной школы |
| Использовать или проверить навык | [Навыки](Skill-Catalog) | Все имена словаря UseSkill, различие активации и чтения, индексы и примеры |
| Купить или продать товары | [Списки магазина](Shop-Lists) | Как настроить правила, открыть магазин и обработать предложение; чем правила отличаются от GetShopList |
| Выбрать вещь или контейнер | [Предметы](UO-Topic-items) · [Цели](UO-Topic-targeting) | Serial, type, контейнеры и действия с прицелом |
| Разобраться с константой или слоем | [Константы и специальные значения](Constants-and-Special-Values) | Слои экипировки, объектные имена, направления и специальные значения |

## Часто непонятные ситуации

- **Хочу скрыться сам:** [UseSkill("Hiding")](API-UO-UseSkill). Для этого не добавляют self, расстояние или notoriety.
- **Хочу направить навык на персонажа:** [UseSkill](API-UO-UseSkill) принимает одно название; цель отдельно готовит WaitTargetObject.
- **Хочу применить заклинание перемещения:** [Cast](API-UO-Cast) принимает название из [каталога заклинаний](Spell-Catalog); для руны отдельно задайте [цель](API-UO-WaitTargetObject).
- **Хочу проверить полёт:** [Flying](API-UO-Flying) читает состояние; [ToggleFly](API-UO-ToggleFly) запрашивает переключение.
- **Хочу несколько notoriety одновременно:** [FindNotoriety](API-UO-FindNotoriety) объясняет маску 5|6; Cast такие фильтры не принимает.

Полнота содержания всего справочника ещё проверяется. [Открытые замечания](Runtime-API-Documentation-Gaps) публикуются отдельно; наличие ссылки не означает завершённой проверки каждой карточки.

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)
