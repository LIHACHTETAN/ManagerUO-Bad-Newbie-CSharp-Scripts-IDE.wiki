[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Laufzeit API – Geräteoperationen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-dress"></a>
### [UO.Dress](DE-UO-Topic-character#uo-dress)

[Charakter](DE-UO-Topic-character)

Stellt ein zuvor gespeichertes benanntes Kleidungsset wieder her.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](DE-UO-Topic-character#uo-dresssavedset)

[Charakter](DE-UO-Topic-character)

Stellt einen durch den Aufruf von UO.SetDress() ohne Namen gespeicherten Satz Kleidungsstücke wieder her.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed)

[Charakter](DE-UO-Topic-character)

Liest oder setzt die Pause zwischen An-/Ausziehvorgängen in der aktuellen Laufzeit. Hilft zu vermeiden, dass eine Reihe von Aktionen für Serverregeln zu schnell gesendet werden.


<a id="api-uo-equip"></a>
### [UO.Equip](DE-UO-Topic-character#uo-equip)

[Charakter](DE-UO-Topic-character)

Rüstet die angegebene Ebene deines Charakters mit dem ausgewählten Gegenstand aus.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](DE-UO-Topic-character#uo-equipdressset)

[Charakter](DE-UO-Topic-character)

Alternativer Name DressSavedSet: Stellt dasselbe unbenannte Kleidungsstück wieder her.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](DE-UO-Topic-character#uo-equipitems)

[Charakter](DE-UO-Topic-character)

Rüste einen Gegenstand oder eine Reihe von Gegenständen aus. Die Schicht jedes Artikels wird durch seine tragbaren Daten bestimmt, sodass der Artikel aus einem Rucksack heraus angelegt werden kann.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](DE-UO-Topic-character#uo-equiplastweapon)

[Charakter](DE-UO-Topic-character)

Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand an.


<a id="api-uo-equipt"></a>
### [UO.EquipT](DE-UO-Topic-character#uo-equipt)

[Charakter](DE-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](DE-UO-Topic-character-Part-2#uo-getequipment)

[Charakter](DE-UO-Topic-character)

Liest die Liste der Geräte auf Objektebenen ungleich Null.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](DE-UO-Topic-items#uo-getlayer)

[Gegenstände](DE-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](DE-UO-Topic-world-geometry#uo-getlayercount)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](DE-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Charakter](DE-UO-Topic-character)

Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](DE-UO-Topic-world-geometry#uo-gettilelayer)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Liest die Equipment-Layer-Nummer aus dem Tiledata-Eintrag.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](DE-UO-Topic-character-Part-4#uo-objatlayer)

[Charakter](DE-UO-Topic-character)

Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](DE-UO-Topic-character-Part-4#uo-objatlayerex)

Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.

Gibt die Seriennummer (ID) des Gegenstands zurück, der in der angegebenen Schicht des angegebenen Mobiltelefons ausgerüstet ist.

<a id="api-uo-setdress"></a>
### [UO.SetDress](DE-UO-Topic-character-Part-4#uo-setdress)

[Charakter](DE-UO-Topic-character)

Merkt sich die aktuell getragene Kleidung und Rüstung zur späteren Wiederherstellung.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](DE-UO-Topic-character-Part-4#uo-setdressspeed)

[Charakter](DE-UO-Topic-character)

Legt eine Pause zwischen Aufforderungen zum Umziehen fest.


<a id="api-uo-undress"></a>
### [UO.Undress](DE-UO-Topic-character-Part-5#uo-undress)

[Charakter](DE-UO-Topic-character)

Entfernt Kleidung und Rüstung aus den Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart, Rucksack, Reittier und Bank werden nicht beeinträchtigt.


<a id="api-uo-unequip"></a>
### [UO.Unequip](DE-UO-Topic-character-Part-5#uo-unequip)

[Charakter](DE-UO-Topic-character)

Entfernt seinen Gegenstand aus der angegebenen Ebene in seinen eigenen Rucksack.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](DE-UO-Topic-character-Part-5#uo-unequipitems)

[Charakter](DE-UO-Topic-character)

Nimmt die aufgeführten persönlichen Gegenstände in den Rucksack auf. ID des Artikels einer anderen Person entfernt Ihren Artikel nicht aus derselben Ebene.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](DE-UO-Topic-character-Part-5#uo-unsetdress)

[Charakter](DE-UO-Topic-character)

Löscht einen Eintrag für ein benanntes Kleidungsstück, ohne die Artikel zu entfernen.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](DE-UO-Topic-character-Part-5#uo-wearitem)

[Charakter](DE-UO-Topic-character)

Rüstet den ausgewählten Gegenstand auf der Zahlenebene deines Charakters aus.
