# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.

## Sintassi esatta

```text
UO.PartyMembersList() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Membri Array Integer serial del Party.Members locale. Sono escluse le voci vuote/Serial=0. L'array potrebbe essere vuoto.

## Comportamento

- Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco. La chiamata non aggiorna il gruppo dal server e non invita membri.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.

Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco. La chiamata non aggiorna il gruppo dal server e non invita membri.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco. La chiamata non aggiorna il gruppo dal server e non invita membri.

Membri Array Integer serial del Party.Members locale. Sono escluse le voci vuote/Serial=0. L'array potrebbe essere vuoto.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyMembersList`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.
#
# Membri Array Integer serial del Party.Members locale. Voci vuote/Serial=0
# sono esclusi. L'array potrebbe essere vuoto.

Sub Main()
    # Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.

    # Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.
#
# Membri Array Integer serial del Party.Members locale. Voci vuote/Serial=0
# sono esclusi. L'array potrebbe essere vuoto.

Sub Main()
    # Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco. Sfida
    # non aggiorna il gruppo dal server e non invita partecipanti.

    # Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco. La chiamata non aggiorna il gruppo dal server e non invita membri.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco. La chiamata non aggiorna il gruppo dal server e non invita membri.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Bridge filtra le voci non vuote di Party.Members e le memorizza serial nell'ordine dell'elenco.
#
# Membri Array Integer serial del Party.Members locale. Voci vuote/Serial=0
# sono esclusi. L'array potrebbe essere vuoto.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
