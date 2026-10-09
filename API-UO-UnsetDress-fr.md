# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime un enregistrement vestimentaire sans retirer les objets.

## Syntaxe exacte

```text
UO.UnsetDress(name:String) -> Unit
```

## Paramètres

- `name` — Nom String, par exemple "travel" ou "battle", insensible à la casse. Stockages vêtements/armes séparés. Ni ID ni fichier. Seul SetDress accepte l’absence de nom pour l’ensemble distinct de DressSavedSet/EquipDressSet.

## Retour

Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE. Enregistrer/supprimer modifie la fiche, pas l’équipement.

## Comportement

- Vêtements : 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24 ; armes : 1 et 2. Cheveux, barbe, sac, monture et banque exclus.
- Enregistre les serials chargés actuellement portés par self. Même nom : remplacement. Une couche enregistrée vide sera vidée dans le vrai sac lors de la restauration ; un ensemble entièrement vide retire donc les objets de ses couches.
- L’ensemble appartient à l’état runtime. Aucun fichier créé ni transfert garanti vers un autre profil/runtime. La persistance de tout l’état client est distincte.
- Supprime uniquement la fiche nommée. Objets, autres noms et autre type d’ensemble restent. Répéter la suppression est permis ; nom obligatoire pour les deux Unset.
- [UO.SetDress](API-UO-SetDress-fr) · [UO.Dress](API-UO-Dress-fr) · [UO.DressSavedSet](API-UO-DressSavedSet-fr) · [UO.SetArm](API-UO-SetArm-fr) · [UO.Arm](API-UO-Arm-fr) · [UO.DressSpeed](API-UO-DressSpeed-fr)
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l’appel au résultat

SetEquip lit GetEquips et mémorise un instantané. Equip compare les couches, appelle EquipSavedItem ou UnequipItem exact et cumule les refus. Envoyer ne confirme pas le serveur.

#### 1. UnsetDress

Supprime un enregistrement vestimentaire sans retirer les objets.

C# void

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UnsetDress`.




## Exemples

### Appel direct

```vb
# Appel direct
#
# Supprime un enregistrement vestimentaire sans retirer les objets.
#
# Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE.
# Enregistrer/supprimer modifie la fiche, pas l’équipement.

SUB Main()
    # Supprime la fiche, les objets restent portés.

    UO.UnsetDress("travel")
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprime la fiche, les objets restent portés.

### Noms et mode de demande

```vb
# Noms et mode de demande
#
# Supprime un enregistrement vestimentaire sans retirer les objets.
#
# Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE.
# Enregistrer/supprimer modifie la fiche, pas l’équipement.

SUB Main()
    # travel et battle sont supprimés séparément ; autre type d’ensemble intact.

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**Explication des paramètres et du déroulement:**

- travel et battle sont supprimés séparément ; autre type d’ensemble intact.

### Fonction complète

```vb
# Fonction complète
#
# Supprime un enregistrement vestimentaire sans retirer les objets.
#
# Unit : aucune valeur. Appel séparé, sans affectation ni comparaison à TRUE.
# Enregistrer/supprimer modifie la fiche, pas l’équipement.

SUB Main()
    # CleanupSets supprime deux noms personnels ; prefix construit des noms, pas des chemins de
    # fichier.

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**Explication des paramètres et du déroulement:**

- CleanupSets supprime deux noms personnels ; prefix construit des noms, pas des chemins de fichier.

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
