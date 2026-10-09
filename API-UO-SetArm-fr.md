# UO.SetArm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Mémorise arme et bouclier sous un nom.

## Syntaxe exacte

```text
UO.SetArm(name:String) -> Unit
```

## Paramètres

- `name` — Nom String, par exemple "travel" ou "battle", insensible à la casse. Stockages vêtements/armes séparés. Ni ID ni fichier. Seul SetDress accepte l’absence de nom pour l’ensemble distinct de DressSavedSet/EquipDressSet.

## Retour

Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE. Enregistrer/supprimer modifie la fiche, pas l’équipement.

## Comportement

- Vêtements : 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24 ; armes : 1 et 2. Cheveux, barbe, sac, monture et banque exclus.
- Enregistre les serials chargés actuellement portés par self. Même nom : remplacement. Une couche enregistrée vide sera vidée dans le vrai sac lors de la restauration ; un ensemble entièrement vide retire donc les objets de ses couches.
- L’ensemble appartient à l’état runtime. Aucun fichier créé ni transfert garanti vers un autre profil/runtime. La persistance de tout l’état client est distincte.
- [UO.SetDress](API-UO-SetDress-fr) · [UO.Dress](API-UO-Dress-fr) · [UO.DressSavedSet](API-UO-DressSavedSet-fr) · [UO.SetArm](API-UO-SetArm-fr) · [UO.Arm](API-UO-Arm-fr) · [UO.DressSpeed](API-UO-DressSpeed-fr)
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l’appel au résultat

SetEquip lit GetEquips et mémorise un instantané. Equip compare les couches, appelle EquipSavedItem ou UnequipItem exact et cumule les refus. Envoyer ne confirme pas le serveur.

#### 1. SetEquip

Mémorise arme et bouclier sous un nom.

C# void

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetEquip`.




## Exemples

### Appel direct

```vb
# Appel direct
#
# Mémorise arme et bouclier sous un nom.
#
# Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE.
# Enregistrer/supprimer modifie la fiche, pas l’équipement.

SUB Main()
    # Les objets souhaités doivent déjà être portés ; aucun équipement depuis le sac.

    UO.SetArm("battle")
END SUB
```

**Explication des paramètres et du déroulement:**

- Les objets souhaités doivent déjà être portés ; aucun équipement depuis le sac.

### Noms et mode de demande

```vb
# Noms et mode de demande
#
# Mémorise arme et bouclier sous un nom.
#
# Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE.
# Enregistrer/supprimer modifie la fiche, pas l’équipement.

SUB Main()
    # Même nom dans deux stockages. SetDress() enregistre séparément le défaut, sans sélectionner
    # une fiche nommée.

    UO.SetArm("battle")
    UO.SetDress("battle")
END SUB
```

**Explication des paramètres et du déroulement:**

- Même nom dans deux stockages. SetDress() enregistre séparément le défaut, sans sélectionner une fiche nommée.

### Fonction complète

```vb
# Fonction complète
#
# Mémorise arme et bouclier sous un nom.
#
# Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE.
# Enregistrer/supprimer modifie la fiche, pas l’équipement.

SUB Main()
    # SaveIfReady vérifie la couche 3 (chaussures) ou 1 (main droite) ; si vide, pas de
    # remplacement. Le helper renvoie 1/0.

    RETURN SaveIfReady("battle")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(1, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetArm(name)
    RETURN 1
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- SaveIfReady vérifie la couche 3 (chaussures) ou 1 (main droite) ; si vide, pas de remplacement. Le helper renvoie 1/0.

---

[ru](API-UO-SetArm) · [en](API-UO-SetArm-en) · [uk](API-UO-SetArm-uk) · [de](API-UO-SetArm-de) · [fr](API-UO-SetArm-fr) · [it](API-UO-SetArm-it) · [es](API-UO-SetArm-es) · [zh-tw](API-UO-SetArm-zh-tw) · [ja](API-UO-SetArm-ja) · [ko](API-UO-SetArm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
