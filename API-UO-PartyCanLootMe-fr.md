# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.

## Syntaxe exacte

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Paramètres

- `Value` — 0 s'éteint ; tout entier non nul inclut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState(enabled). Le Value non nul s'allume, le 0 s'éteint. Le serveur vérifie toujours les règles.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.

PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState(enabled). Le Value non nul s'allume, le 0 s'éteint. Le serveur vérifie toujours les règles.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState(enabled). Le Value non nul s'allume, le 0 s'éteint. Le serveur vérifie toujours les règles.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyCanLoot`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.

    # Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.
    UO.PartyCanLootMe(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.

### Option explicite

```vb
# Option explicite
#
# Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState(enabled).
    # Le Value non nul s'allume, le 0 s'éteint. Le serveur vérifie toujours les règles.

    # PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState(enabled). Le Value non nul s'allume, le 0 s'éteint. Le serveur vérifie toujours les règles.
    UO.PartyCanLootMe(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState(enabled). Le Value non nul s'allume, le 0 s'éteint. Le serveur vérifie toujours les règles.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode est passé comme argument distinct
    UO.PartyCanLootMe(mode)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
