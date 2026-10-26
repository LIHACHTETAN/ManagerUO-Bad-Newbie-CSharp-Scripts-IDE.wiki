[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Каталоги: что можно указать в параметрах

[Главная](RU-Home) · [API по задачам](RU-UO-API-by-Topic) · [Все команды A–Z](RU-Runtime-API-Alphabetical-Index)

Выберите, что хотите сделать. В каталоге — реальные названия и значения; по ссылке на команду — её синтаксис, параметры, результат и полные примеры.

| Задача | Куда перейти | Что найдёте |
| --- | --- | --- |
| Применить заклинание | [Все заклинания](RU-Spell-Catalog) | 182 записи восьми школ, точные имена, глобальные ID, слова, реагенты и вызов Cast |
| Выбрать школу магии | [Magery](RU-Spells-Magery) · [Necromancy](RU-Spells-Necromancy) · [Chivalry](RU-Spells-Chivalry) · [Bushido](RU-Spells-Bushido) · [Ninjitsu](RU-Spells-Ninjitsu) · [Spellweaving](RU-Spells-Spellweaving) · [Mysticism](RU-Spells-Mysticism) · [Mastery](RU-Spells-Mastery) | Отдельный короткий список выбранной школы |
| Использовать или проверить навык | [Навыки](RU-Skill-Catalog) | Все имена словаря UseSkill, различие активации и чтения, индексы и примеры |
| Купить или продать товары | [Списки магазина](RU-Shop-Lists) | Как настроить правила, открыть магазин и обработать предложение; чем правила отличаются от GetShopList |
| Выбрать вещь или контейнер | [Предметы](RU-UO-Topic-items) · [Цели](RU-UO-Topic-targeting) | Serial, type, контейнеры и действия с прицелом |
| Разобраться с константой или слоем | [Константы и специальные значения](RU-Constants-and-Special-Values) | Слои экипировки, объектные имена, направления и специальные значения |

## Часто непонятные ситуации

- **Хочу скрыться сам:** [UseSkill("Hiding")](RU-UO-Topic-skills#uouseskill-1). Для этого не добавляют self, расстояние или notoriety.
- **Хочу направить навык на персонажа:** [UseSkill](RU-UO-Topic-skills#uouseskill-1) принимает одно название; цель отдельно готовит WaitTargetObject.
- **Хочу применить заклинание перемещения:** [Cast](RU-UO-Topic-magic#uocast-1) принимает название из [каталога заклинаний](RU-Spell-Catalog); для руны отдельно задайте [цель](RU-UO-Topic-targeting#uowaittargetobject-1).
- **Хочу проверить полёт:** [Flying](RU-UO-Topic-character#uoflying) читает состояние; [ToggleFly](RU-UO-Topic-character-Part-4#uotogglefly) запрашивает переключение.
- **Хочу несколько notoriety одновременно:** [FindNotoriety](RU-UO-Topic-search-Part-2#uofindnotoriety) объясняет маску 5|6; Cast такие фильтры не принимает.


[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [API](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes)
