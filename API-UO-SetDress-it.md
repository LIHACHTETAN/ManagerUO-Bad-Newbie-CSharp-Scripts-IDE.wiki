# UO.SetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Memorizza abiti e armatura indossati.

## Sintassi esatta

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```

## Parametri

- `name` — Nome String, ad esempio "travel" o "battle", senza distinzione maiuscole. Archivi abiti/armi separati. Non ID o file. Solo SetDress senza nome salva il completo separato per DressSavedSet/EquipDressSet.

## Restituisce

Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE. Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

## Comportamento

- Abiti: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; armi: 1 e 2. Esclusi capelli, barba, zaino, cavalcatura e banca.
- Salva serial degli oggetti caricati e indossati da self. Lo stesso nome sovrascrive. Gli slot salvati vuoti vengono svuotati nello zaino al ripristino; un completo vuoto rimuove i suoi oggetti.
- Il completo appartiene allo stato runtime. Nessun file creato o trasferimento garantito ad altro profilo/runtime. Persistenza generale del client separata.
- [UO.SetDress](API-UO-SetDress-it) · [UO.Dress](API-UO-Dress-it) · [UO.DressSavedSet](API-UO-DressSavedSet-it) · [UO.SetArm](API-UO-SetArm-it) · [UO.Arm](API-UO-Arm-it) · [UO.DressSpeed](API-UO-DressSpeed-it)
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

SetEquip legge GetEquips e salva un’istantanea. Equip confronta slot, usa EquipSavedItem o UnequipItem esatto e combina i rifiuti. Invio non equivale a conferma server.

#### 1. SetEquip

Memorizza abiti e armatura indossati.

C# void

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetEquip`.




## Esempi

### Uso diretto

```vb
# Uso diretto
#
# Memorizza abiti e armatura indossati.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # Gli oggetti devono essere già indossati; non equipaggia dallo zaino.

    UO.SetDress("travel")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Gli oggetti devono essere già indossati; non equipaggia dallo zaino.

### Nomi e modalità

```vb
# Nomi e modalità
#
# Memorizza abiti e armatura indossati.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # Stesso nome in archivi diversi. SetDress() salva a parte il predefinito, non sceglie un nome.

    UO.SetArm("battle")
    UO.SetDress("battle")
    UO.SetDress()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stesso nome in archivi diversi. SetDress() salva a parte il predefinito, non sceglie un nome.

### Funzione completa

```vb
# Funzione completa
#
# Memorizza abiti e armatura indossati.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # SaveIfReady controlla slot 3 (scarpe) o 1 (mano destra); se vuoto non sovrascrive. 1/0 è del
    # helper.

    RETURN SaveIfReady("travel")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(3, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetDress(name)
    RETURN 1
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- SaveIfReady controlla slot 3 (scarpe) o 1 (mano destra); se vuoto non sovrascrive. 1/0 è del helper.

---

[ru](API-UO-SetDress) · [en](API-UO-SetDress-en) · [uk](API-UO-SetDress-uk) · [de](API-UO-SetDress-de) · [fr](API-UO-SetDress-fr) · [it](API-UO-SetDress-it) · [es](API-UO-SetDress-es) · [zh-tw](API-UO-SetDress-zh-tw) · [ja](API-UO-SetDress-ja) · [ko](API-UO-SetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
