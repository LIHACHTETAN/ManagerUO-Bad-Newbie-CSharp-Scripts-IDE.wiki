[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Каталоги: що можна вказати у параметрах

[Home](Home) · [API за завданнями](UO-API-by-Topic) · [Всі команди A–Z](Runtime-API-Alphabetical-Index)

Виберіть, що хочете зробити. У каталозі - реальні назви та значення; за посиланням на команду - її синтаксис, параметри, результат та повні приклади.

| Завдання | Куди перейти | Що знайдете |
| --- | --- | --- |
| Застосувати заклинання | [Всі заклинання](Spell-Catalog) | 182 записи восьми шкіл, точні імена, глобальні ID, слова, реагенти та виклик Cast |
| Вибрати школу магії | [Magery](Spells-Magery) · [Necromancy](Spells-Necromancy) · [Chivalry](Spells-Chivalry) · [Bushido](Spells-Bushido) · [Ninjitsu](Spells-Ninjitsu) · [Spellweaving](Spells-Spellweaving) · [Mysticism](Spells-Mysticism) · [Mastery](Spells-Mastery) | Окремий короткий список вибраної школи |
| Використовувати або перевірити навичку | [Навички](Skill-Catalog) | Усі імена словника UseSkill, відмінність активації та читання, індекси та приклади |
| Купити чи продати товари | [Списки магазину](Shop-Lists) | Як налаштувати правила, відкрити магазин та обробити пропозицію; чим правила відрізняються від GetShopList |
| Вибрати річ чи контейнер | [Предмети](UO-Topic-items) · [Цілі](UO-Topic-targeting) | Serial, type, контейнери та дії з прицілом |
| Розібратися з константою чи шаром | [Константи та спеціальні значення](Constants-and-Special-Values) | Шари екіпірування, об'єктні імена, напрямки та спеціальні значення |

## Часто незрозумілі ситуації

- **Хочу втекти сам:** [UseSkill("Hiding")](UO-Topic-skills#uouseskill-1). Для цього не додають self, відстань або notoriety.
- **Хочу направити навичку на персонажа:** [UseSkill](UO-Topic-skills#uouseskill-1) приймає одну назву; ціль окремо готує WaitTargetObject.
- **Хочу застосувати заклинання переміщення:** [Cast](UO-Topic-magic#uocast-1) приймає назву з [каталогу заклинань](Spell-Catalog); для руни окремо задайте [мету](UO-Topic-targeting#uowaittargetobject-1).
- **Хочу перевірити політ:** [Flying](UO-Topic-character#uoflying) читає стан; [ToggleFly](UO-Topic-character-Part-4#uotogglefly) запитує перемикання.
- **Хочу кілька notoriety одночасно:** [FindNotoriety](UO-Topic-search-Part-2#uofindnotoriety) пояснює маску 5|6; Cast такі фільтри не приймає.


[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes)
