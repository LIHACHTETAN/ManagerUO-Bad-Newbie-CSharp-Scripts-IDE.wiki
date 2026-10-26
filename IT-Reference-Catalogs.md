[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Cataloghi: cosa è possibile specificare nei parametri

[Home](IT-Home) · [API per attività](IT-UO-API-by-Topic) · [Tutti i comandi A–Z](IT-Runtime-API-Alphabetical-Index)

Scegli cosa vuoi fare. Il catalogo contiene nomi e significati reali; segui il collegamento al comando: la sua sintassi, i parametri, il risultato e gli esempi completi.

| Problema | Dove andare | Cosa troverai |
| --- | --- | --- |
| Lancia incantesimo | [Tutti gli incantesimi](IT-Spell-Catalog) | 182 record di otto scuole, nomi esatti, ID globale, parole, reagenti e chiamata Cast |
| Scegli una scuola di magia | [Magia](IT-Spells-Magery) · [Negromanzia](IT-Spells-Necromancy) · [Cavalleria](IT-Spells-Chivalry) · [Bushido](IT-Spells-Bushido) · [Ninjitsu](IT-Spells-Ninjitsu) · [Tessitura magica](IT-Spells-Spellweaving) · [Misticismo](IT-Spells-Mysticism) · [Maestria](IT-Spells-Mastery) | Elenco separato della scuola selezionata |
| Usa o prova l'abilità | [Abilità](IT-Skill-Catalog) | Tutti i nomi dei dizionari UseSkill, differenze di attivazione e lettura, indici ed esempi |
| Acquistare o vendere beni | [Elenchi del negozio](IT-Shop-Lists) | Come impostare regole, aprire un negozio ed elaborare un'offerta; in cosa differiscono le regole da GetShopList |
| Seleziona l'articolo o il contenitore | [Oggetti](IT-UO-Topic-items) · [Gol](IT-UO-Topic-targeting) | Seriale, type, contenitori e azioni di targeting |
| Comprendere la costante o il livello | [Costanti e valori speciali](IT-Constants-and-Special-Values) | Livelli di equipaggiamento, nomi di oggetti, indicazioni e valori speciali |

## Situazioni spesso incomprensibili

- **Voglio nascondermi:** [UseSkill("Nascondersi")](IT-UO-Topic-skills#uouseskill-1). Per fare ciò, non aggiungere self, distanza o notorietà.
- **Voglio indirizzare l'abilità a un personaggio:** [UseSkill](IT-UO-Topic-skills#uouseskill-1) prende un nome; il bersaglio prepara WaitTargetObject separatamente.
- **Voglio usare un incantesimo di movimento:** [Cast](IT-UO-Topic-magic#uocast-1) prende il nome da [catalogo degli incantesimi](IT-Spell-Catalog); Per la runa, imposta [bersaglio](IT-UO-Topic-targeting#uowaittargetobject-1) separatamente.
- **Voglio controllare il volo:** [Flying](IT-UO-Topic-character#uoflying) legge lo stato; [ToggleFly](IT-UO-Topic-character-Part-4#uotogglefly) richiede la commutazione.
- **Voglio più notorietà contemporaneamente:** [FindNotoriety](IT-UO-Topic-search-Part-2#uofindnotoriety) spiega la maschera 5|6; Cast non accetta tali filtri.


[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [API](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes)
