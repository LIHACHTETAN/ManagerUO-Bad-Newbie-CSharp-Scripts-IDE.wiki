# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie localement la saison affichée.

## Syntaxe exacte

```text
UO.SetSeason(season:Any) -> Unit
```

## Paramètres

- `season` — Integer : 0..4 ; les valeurs inférieures à 0/au-dessus de 4 sont limitées à la limite la plus proche. Le numéro correspond au enum Season du client.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.
- Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Modifie localement la saison affichée.

Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetSeason`.

Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie localement la saison affichée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie localement la saison affichée.

    # Modifie localement la saison affichée.
    UO.SetSeason(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie localement la saison affichée.

### Option explicite

```vb
# Option explicite
#
# Modifie localement la saison affichée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Ceci est un affichage
    # le monde du client, et non une demande de changement de saison du serveur.

    # Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.
    UO.SetSeason(4)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie localement la saison affichée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la météo de la carte ou du serveur
    # ou date du calendrier.

    # Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**Explication des paramètres et du déroulement:**

- Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
