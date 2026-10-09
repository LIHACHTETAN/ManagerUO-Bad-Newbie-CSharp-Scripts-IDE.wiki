# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elimina il record degli abiti senza toglierli.

## Sintassi esatta

```text
UO.UnsetDress(name:String) -> Unit
```

## Parametri

- `name` — Nome String, ad esempio "travel" o "battle", senza distinzione maiuscole. Archivi abiti/armi separati. Non ID o file. Solo SetDress senza nome salva il completo separato per DressSavedSet/EquipDressSet.

## Restituisce

Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE. Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

## Comportamento

- Abiti: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; armi: 1 e 2. Esclusi capelli, barba, zaino, cavalcatura e banca.
- Salva serial degli oggetti caricati e indossati da self. Lo stesso nome sovrascrive. Gli slot salvati vuoti vengono svuotati nello zaino al ripristino; un completo vuoto rimuove i suoi oggetti.
- Il completo appartiene allo stato runtime. Nessun file creato o trasferimento garantito ad altro profilo/runtime. Persistenza generale del client separata.
- Rimuove solo il record nominato. Oggetti, altri nomi e altro tipo di completo restano. Ripetibile; entrambi gli Unset richiedono nome.
- [UO.SetDress](API-UO-SetDress-it) · [UO.Dress](API-UO-Dress-it) · [UO.DressSavedSet](API-UO-DressSavedSet-it) · [UO.SetArm](API-UO-SetArm-it) · [UO.Arm](API-UO-Arm-it) · [UO.DressSpeed](API-UO-DressSpeed-it)
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

SetEquip legge GetEquips e salva un’istantanea. Equip confronta slot, usa EquipSavedItem o UnequipItem esatto e combina i rifiuti. Invio non equivale a conferma server.

#### 1. UnsetDress

Elimina il record degli abiti senza toglierli.

C# void

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UnsetDress`.




## Esempi

### Uso diretto

```vb
# Uso diretto
#
# Elimina il record degli abiti senza toglierli.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # Elimina il record, non toglie oggetti.

    UO.UnsetDress("travel")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Elimina il record, non toglie oggetti.

### Nomi e modalità

```vb
# Nomi e modalità
#
# Elimina il record degli abiti senza toglierli.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # travel e battle separati; altro tipo di completo invariato.

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- travel e battle separati; altro tipo di completo invariato.

### Funzione completa

```vb
# Funzione completa
#
# Elimina il record degli abiti senza toglierli.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # CleanupSets elimina due nomi propri; prefix crea nomi, non percorsi.

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CleanupSets elimina due nomi propri; prefix crea nomi, non percorsi.

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
