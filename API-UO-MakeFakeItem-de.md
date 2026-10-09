# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt oder ändert nur ein lokales Clientelement.

## Genaue Syntax

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Parameter

- `type` — Obligatorisch graphic 1..65535; unbenannter type über ResolveType: Dieser legacy-Zweig verwendet Arg/Integer.
- `serial` — Optionaler Artikel serial. 0 (Standard) weist einen freien ID aus dem lokalen Bereich um 0x7FFEFFFF zu; Ein expliziter item serial kann ein bereits geladenes Element abgleichen und sein lokales Modell ändern.
- `count` — Optionale Menge, Standard 1. Das Nicht-Positiv wird zu 1; maximal 65535.
- `color` — Optional hue, Standard 0; beschränkt auf 0..65535.
- `x` — Optionale Weltkoordinaten, Standard self; Negative verwenden self und beschränken sich dann auf 0..65535. Z ist immer der aktuelle Player.Z.
- `y` — Optionale Weltkoordinaten, Standard self; Negative verwenden self und beschränken sich dann auf 0..65535. Z ist immer der aktuelle Player.Z.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- CreateFakeItem erfordert Player und gültiges graphic/item serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Ordnet ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false und zu IsMulti=false.
- Der Befehl Legacy verwirft den zurückgegebenen serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Erstellt oder ändert nur ein lokales Clientelement.

CreateFakeItem erfordert Player und gültiges graphic/item serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Ordnet ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false und zu IsMulti=false.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem erfordert Player und gültiges graphic/item serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Ordnet ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false und zu IsMulti=false.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CreateFakeItem`.

Der Befehl Legacy verwirft den zurückgegebenen serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Erstellt oder ändert nur ein lokales Clientelement.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Erstellt oder ändert nur ein lokales Clientelement.

    # Erstellt oder ändert nur ein lokales Clientelement.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erstellt oder ändert nur ein lokales Clientelement.

### Explizite Option

```vb
# Explizite Option
#
# Erstellt oder ändert nur ein lokales Clientelement.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # CreateFakeItem erfordert Player und gültiges graphic/item serial. GetOrCreateItem kehrt zurück
    # lokales Modell; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Weist ground container 0xFFFFFFFF zu,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false und
    # IsMulti=false.

    # CreateFakeItem erfordert Player und gültiges graphic/item serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Ordnet ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false und zu IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- CreateFakeItem erfordert Player und gültiges graphic/item serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Ordnet ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false und zu IsMulti=false.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Erstellt oder ändert nur ein lokales Clientelement.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der Befehl Legacy verwirft den zurückgegebenen serial. Wenn 0 eine Fehlermeldung anzeigt. Server
    # Gegenstand wird nicht erstellt: Die Aktion stellt keinen tatsächlichen Gegenstand, keine Beute oder keine Tragerechte bereit. Für
    # Belassen Sie beispielsweise serial=0.

    # Der Befehl Legacy verwirft den zurückgegebenen serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Befehl Legacy verwirft den zurückgegebenen serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
