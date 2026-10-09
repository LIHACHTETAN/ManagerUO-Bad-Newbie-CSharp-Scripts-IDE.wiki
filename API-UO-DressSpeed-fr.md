# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou règle le délai entre opérations d’équipement de ce runtime, pour espacer les demandes selon les règles du serveur.

## Syntaxe exacte

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## Paramètres

- `value` — Millisecondes facultatives. Sans argument : lecture. Avec : limitation à 10..10000. Un runtime neuf peut lire 0 avant configuration ; la commande ne peut pas écrire 0.

## Retour

Sans argument : Integer, millisecondes actuelles. Avec : Unit, aucune valeur ; relire UO.DressSpeed() séparément. Pas un Boolean.

## Comportement

- EquipItems/UnequipItems appliquent DressSpeed après une demande acceptée avant l’élément suivant ; Disarm/Undress après chaque couche occupée. Un retrait accepté respecte aussi DropDelay. Les autres runtimes restent inchangés ; accélérer ne contourne pas le serveur.
- [UO.EquipItems](API-UO-EquipItems-fr) · [UO.UnequipItems](API-UO-UnequipItems-fr) · [UO.DressSpeed](API-UO-DressSpeed-fr) · [UO.DropDelay](API-UO-DropDelay-fr) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-fr)

### Fonctions internes : de l’appel au résultat

EquipItems/UnequipItems appliquent DressSpeed après une demande acceptée avant l’élément suivant ; Disarm/Undress après chaque couche occupée. Un retrait accepté respecte aussi DropDelay. Les autres runtimes restent inchangés ; accélérer ne contourne pas le serveur.

#### 1. SetDressSpeed

Millisecondes facultatives. Sans argument : lecture. Avec : limitation à 10..10000. Un runtime neuf peut lire 0 avant configuration ; la commande ne peut pas écrire 0.

C# void : aucune valeur renvoyée.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetDressSpeed`.




## Exemples

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# Lit ou règle le délai entre opérations d’équipement de ce runtime, pour espacer les demandes
# selon les règles du serveur.
#
# Sans argument : Integer, millisecondes actuelles. Avec : Unit, aucune valeur ; relire
# UO.DressSpeed() séparément. Pas un Boolean.

SUB Main()
    # Lire le délai et choisir un minimum pour le prochain ensemble ; 0 indique un délai non
    # configuré.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**Explication des paramètres et du déroulement:**

- Lire le délai et choisir un minimum pour le prochain ensemble ; 0 indique un délai non configuré.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# Lit ou règle le délai entre opérations d’équipement de ce runtime, pour espacer les demandes
# selon les règles du serveur.
#
# Sans argument : Integer, millisecondes actuelles. Avec : Unit, aucune valeur ; relire
# UO.DressSpeed() séparément. Pas un Boolean.

SUB Main()
    # Régler 350 ms puis relire. Ne pas affecter le résultat du setter, qui renvoie Unit.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**Explication des paramètres et du déroulement:**

- Régler 350 ms puis relire. Ne pas affecter le résultat du setter, qui renvoie Unit.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# Lit ou règle le délai entre opérations d’équipement de ce runtime, pour espacer les demandes
# selon les règles du serveur.
#
# Sans argument : Integer, millisecondes actuelles. Avec : Unit, aucune valeur ; relire
# UO.DressSpeed() séparément. Pas un Boolean.

SUB Main()
    # ConfigureDressDelay reçoit un réglage du script. 15000 est limité à 10000 ms ; le helper
    # renvoie la valeur enregistrée.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ConfigureDressDelay reçoit un réglage du script. 15000 est limité à 10000 ms ; le helper renvoie la valeur enregistrée.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
