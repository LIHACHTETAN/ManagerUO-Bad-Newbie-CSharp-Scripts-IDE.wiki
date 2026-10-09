# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

## Sintassi esatta

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## Parametri

- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `Resource` — Graphic/type elemento da cercare, ResolveType consentito; questo non è il numero di campo resource di Pascal API.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un articolo. Se found != 0, prima bridge.WaitTargetObject(ObjID), poi bridge.UseObject(found).
- Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un articolo. Se found != 0, prima bridge.WaitTargetObject(ObjID), poi bridge.UseObject(found).

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. FindType

In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un articolo. Se found != 0, prima bridge.WaitTargetObject(ObjID), poi bridge.UseObject(found).

Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindType`.

#### 3. WaitTargetObject

Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.

Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

#### 4. UseObject

Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

    # Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un elemento. Se found !=
    # 0, prima bridge.WaitTargetObject(ObjID), poi bridge.UseObject(found).

    # In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un articolo. Se found != 0, prima bridge.WaitTargetObject(ObjID), poi bridge.UseObject(found).
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un articolo. Se found != 0, prima bridge.WaitTargetObject(ObjID), poi bridge.UseObject(found).

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un file separato
    # Pacchetto resource-target; scope=0 seleziona gli elementi con RootContainer=Player.Serial, inclusi
    # contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo è scope0 stesso
    # utilizza RootContainer.

    # Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto resource-target separato; scope=0 seleziona gli articoli con RootContainer=Player.Serial, inclusi contenuti/attrezzature dell'inventario; recursive=true viene trasmesso da bridge, ma questo ramo scope0 stesso utilizza RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
