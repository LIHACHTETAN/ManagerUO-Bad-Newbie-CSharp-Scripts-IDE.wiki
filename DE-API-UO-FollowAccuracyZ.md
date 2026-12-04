[Українська](API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

# UO.FollowAccuracyZ

[UO API](DE-Runtime-API-Alphabetical-Index) · [UO.Follow](DE-UO-Topic-movement#uo-follow)

Liest oder setzt den maximalen Z-Höhenunterschied für `Follow` anhand der ID eines Charakters oder NPCs.

Verfügbar seit V65.0.6.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Parameter

- `accuracyZ` — Eine ganze Zahl von `0` bis `255`. Der Wert `0` verlangt dieselbe Höhe. Der Standardwert ist `16`.

## Rückgabewert

Ein Aufruf ohne Argument liest die Toleranz. Ein Aufruf mit Argument setzt die Toleranz und gibt den neuen Wert zurück.

## Verhalten

Später gestartete ID-basierte `Follow`-Routen im selben Skriptlauf verwenden diese Toleranz. Eine laufende Route behält ihren Ausgangswert. Beim koordinatenbasierten `Follow` gilt eine exakte Höhe für einen numerischen Z-Wert, während `"all"` jede erreichbare Höhe zulässt. Das Argument `distance` bestimmt weiterhin die X/Y-Toleranz.

Um eine neue Toleranz auf das aktuelle Ziel anzuwenden, setzen Sie den Wert und rufen Sie `UO.Follow(serial, distance, running)` einmal mit derselben ID auf. Ein Wert außerhalb von `0` bis `255` löst einen Skriptfehler aus. Die bisherige Toleranz bleibt gültig.

## Beispiele

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

Wählen Sie zuerst den Charakter oder NPC aus, um `Follow` mit einer Z-Toleranz von 5 zu starten.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](DE-UO-Topic-movement#uo-follow) · [UO.FollowState](DE-API-UO-FollowState)
