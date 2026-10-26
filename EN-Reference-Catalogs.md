[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Catalogs: what can be specified in the parameters

[Home](EN-Home) · [API by task](EN-UO-API-by-Topic) · [All commands A–Z](EN-Runtime-API-Alphabetical-Index)

Choose what you want to do. The catalog contains real names and meanings; follow the link to the command - its syntax, parameters, result and complete examples.

| Problem | Where to go | What will you find |
| --- | --- | --- |
| Cast Spell | [All Spells](EN-Spell-Catalog) | 182 records of eight schools, exact names, global ID, words, reagents and challenge Cast |
| Choose a school of magic | [Magery](EN-Spells-Magery) · [Necromancy](EN-Spells-Necromancy) · [Chivalry](EN-Spells-Chivalry) · [Bushido](EN-Spells-Bushido) · [Ninjitsu](EN-Spells-Ninjitsu) · [Spellweaving](EN-Spells-Spellweaving) · [Mysticism](EN-Spells-Mysticism) · [Mastery](EN-Spells-Mastery) | Separate shortlist of selected school |
| Use or test skill | [Skills](EN-Skill-Catalog) | All UseSkill dictionary names, activation and reading differences, indexes and examples |
| Buy or sell goods | [Store Listings](EN-Shop-Lists) | How to set up rules, open a store and process an offer; how do the rules differ from GetShopList |
| Select item or container | [Items](EN-UO-Topic-items) · [Goals](EN-UO-Topic-targeting) | Serial, type, containers and targeted actions |
| Understand constant or layer | [Constants and special values](EN-Constants-and-Special-Values) | Equipment Layers, Object Names, Directions and Special Values ​​|

## Often incomprehensible situations

- **I want to hide myself:** [UseSkill("Hiding")](EN-UO-Topic-skills#uouseskill-1). To do this, do not add self, distance or notoriety.
- **I want to direct the skill to a character:** [UseSkill](EN-UO-Topic-skills#uouseskill-1) takes one name; the target prepares WaitTargetObject separately.
- **I want to use a movement spell:** [Cast](EN-UO-Topic-magic#uocast-1) takes the name from [spell catalog](EN-Spell-Catalog); For the rune, set [target](EN-UO-Topic-targeting#uowaittargetobject-1) separately.
- **I want to check the flight:** [Flying](EN-UO-Topic-character#uoflying) reads the status; [ToggleFly](EN-UO-Topic-character-Part-4#uotogglefly) requests switching.
- **I want several notoriety at the same time:** [FindNotoriety](EN-UO-Topic-search-Part-2#uofindnotoriety) explains the mask 5|6; Cast does not accept such filters.


[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [API](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes)
