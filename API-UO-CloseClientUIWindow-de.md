# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schließt das lokale Clientfenster des angegebenen Typs für ein bestimmtes Objekt. Sie können beispielsweise die Papierpuppe des Charakters, seinen Status oder das Rucksackfenster entfernen. Der Befehl schließt den Spielclient nicht und reagiert nicht auf die Schaltflächen des Servers gump.

## Genaue Syntax

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## Parameter

- `UIWindowType` — Obligatorischer numerischer Fenstercode: 0 – paperdoll (Ausrüstung), 1 – Zeichenstatus, 2 – Profil, 3 – Container. Dies ist eine separate Liste mit vier Codes, nicht graphic/type des Körpers und nicht ID des Servers gump. Andere Nummern finden das Fenster nicht.
- `ID` — Serial des Objekts, zu dem das Fenster gehört: self/serial des Zeichens für die Typen 0..2, backpack/serial des Containers für den Typ 3. Akzeptiert eine Zahl, eine hex-Zeichenfolge oder einen auflösbaren Objektalias. Dies ist nicht die Fensternummer in der Liste InfoGumps. Der Alias ​​des unbekannten Objekts wird in 0 konvertiert.

## Rückgabewert

Unit – kein Wert. Der Aufruf wird in eine separate Zeile geschrieben, ohne VAR result = und ohne IF UO.CloseClientUIWindow(...). Wenn kein passendes offenes Fenster vorhanden ist, passiert nichts; Der Befehl gibt kein TRUE/FALSE zurück.

## Verhalten

- Beide Parameter sind erforderlich. Es werden sowohl die Fensterklasse als auch LocalSerial verglichen. Das Aufrufen mit (3, self) bedeutet nicht, dass ein Rucksack erforderlich ist: Der Rucksack erfordert backpack.
- Der Bypass betrifft geöffnete Fenster dieses Typs, die noch nicht zerstört wurden/serial; Alle passenden Fenster im Spielthread werden geschlossen. Die restlichen Fenster bleiben geöffnet.
- Die Schnittstelle wird geschlossen, Gegenstände werden nicht aus dem Container entfernt und der Charakter verschwindet nicht aus der Welt. Man kann es getrost wiederholen: Wenn das Fenster bereits geschlossen ist, gibt es keine Übereinstimmung.
- Studieren Sie für Serverdialoge [UO.CloseSimpleGump](API-UO-CloseSimpleGump-de) und [UO.NumGumpButton](API-UO-NumGumpButton-de); Die Codes 0..3 dieses Befehls gelten dort nicht.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Konvertiert Fenstercode und serial, ruft bridge.CloseClientWindow auf.

Gibt Unit zurück, unabhängig davon, ob ein Fenster vorhanden ist.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

Wählt im Spielstream PaperDollGump, StatusGumpBase, ProfileGump oder ContainerGump mit demselben LocalSerial aus.

Rufen Sie für jede Übereinstimmung Dispose auf; Nicht unterstützter Code stimmt mit keinem Fenster überein.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

Der BASIC-Aufruf führt zu keiner internen Rückgabe oder Anzahl geschlossener Fenster.


## Beispiele

### Leg deine Papierpuppe weg

```vb
SUB Main()
    # 0 - paperdoll, self - serial deines Charakters.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Lediglich das Fenster für die Ausrüstung deines Charakters schließt sich; Sein Status, sein Profil und sein Rucksack bleiben separate Fenster.

### Schließen Sie das Rucksackfenster, nachdem Sie mit Dingen gearbeitet haben

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - Behälter. Wir übertragen ID des Rucksacks, nicht ID des Charakters.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wenn der Rucksack nicht geöffnet wurde, ändert die Aktion nichts. Dieser Befehl verschiebt keine Elemente und gibt kein Ergebnis zurück.

### Entfernen Sie den Status und das Profil des ausgewählten Charakters

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Gleicher serial, aber unterschiedliche Fenstertypen.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # Wählen Sie zunächst einen Charakter mit dem im Spiel üblichen target aus.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1 – Status, 2 – Profil. id - serial des ausgewählten mobile. ASC(text,0) analysiert hier die Zeichenfolge serial in eine Zahl mit einem Ersatz-0. Das Benutzerverfahren verspricht nichts über das Vorhandensein eines Fensters; beide Anrufe haben Unit.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
