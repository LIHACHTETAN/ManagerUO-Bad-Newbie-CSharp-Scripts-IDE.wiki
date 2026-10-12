[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Laufzeit API – Statusflags

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-alive"></a>
### [UO.Alive](DE-UO-Topic-character#uo-alive)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-dead"></a>
### [UO.Dead](DE-UO-Topic-character#uo-dead)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn der Charakter tot ist, andernfalls false.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](DE-UO-Topic-character#uo-getalive)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getdead"></a>
### [UO.GetDead](DE-UO-Topic-character#uo-getdead)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](DE-UO-Topic-character-Part-2#uo-gethidden)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](DE-UO-Topic-character-Part-2#uo-getpoisoned)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-hidden"></a>
### [UO.Hidden](DE-UO-Topic-character-Part-3#uo-hidden)

[Charakter](DE-UO-Topic-character)

Wenn das Mobiltelefon ausgeblendet ist, verwenden Sie IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](DE-UO-Topic-character-Part-3#uo-isalive)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-isdead"></a>
### [UO.IsDead](DE-UO-Topic-character-Part-3#uo-isdead)

[Charakter](DE-UO-Topic-character)

Handy ist tot, false otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](DE-UO-Topic-character-Part-3#uo-ishidden)

[Charakter](DE-UO-Topic-character)

mobile ist versteckt (unsichtbar), false otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](DE-UO-Topic-character-Part-3#uo-ispoisoned)

[Charakter](DE-UO-Topic-character)

Handy ist vergiftet, false otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](DE-UO-Topic-character-Part-4#uo-poison)

[Charakter](DE-UO-Topic-character)

Fügt der Giftflasche und dem Giftgegenstand eine Fertigkeitsvergiftung zu.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](DE-UO-Topic-character-Part-4#uo-poisoned)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn der eigene Charakter derzeit vergiftet ist, andernfalls false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](DE-UO-Topic-character-Part-4#uo-ticksdead)

[Charakter](DE-UO-Topic-character)

Speichert beim ersten Lesen im Todeszustand UO.Timer und gibt diese Bezeichnung zurück. Dabei handelt es sich um Zehntelsekunden, nicht um die Dauer vom Augenblick des Todes an; Das Fehlen eines registrierten Todesfalls ergibt 0.
