[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Laufzeit API – Statusflags

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-alive"></a>
### [UO.Alive](DE-API-UO-Alive)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-dead"></a>
### [UO.Dead](DE-API-UO-Dead)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn der Charakter tot ist, andernfalls false.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](DE-API-UO-GetAlive)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getdead"></a>
### [UO.GetDead](DE-API-UO-GetDead)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](DE-API-UO-GetHidden)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](DE-API-UO-GetPoisoned)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-hidden"></a>
### [UO.Hidden](DE-API-UO-Hidden)

[Charakter](DE-UO-Topic-character)

Wenn das Mobiltelefon ausgeblendet ist, verwenden Sie IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](DE-API-UO-IsAlive)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-isdead"></a>
### [UO.IsDead](DE-API-UO-IsDead)

[Charakter](DE-UO-Topic-character)

Handy ist tot, false otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](DE-API-UO-IsHidden)

[Charakter](DE-UO-Topic-character)

mobile ist versteckt (unsichtbar), false otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](DE-API-UO-IsPoisoned)

[Charakter](DE-UO-Topic-character)

Handy ist vergiftet, false otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](DE-API-UO-Poison)

[Charakter](DE-UO-Topic-character)

Fügt der Giftflasche und dem Giftgegenstand eine Fertigkeitsvergiftung zu.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](DE-API-UO-Poisoned)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn der eigene Charakter derzeit vergiftet ist, andernfalls false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](DE-API-UO-TicksDead)

[Charakter](DE-UO-Topic-character)

Speichert beim ersten Lesen im Todeszustand UO.Timer und gibt diese Bezeichnung zurück. Dabei handelt es sich um Zehntelsekunden, nicht um die Dauer vom Augenblick des Todes an; Das Fehlen eines registrierten Todesfalls ergibt 0.
