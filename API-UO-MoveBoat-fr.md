# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la direction et la vitesse du bateau.

## Syntaxe exacte

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## Paramètres

- `Direction` — Integer, les bits 3 de poids faible définissent la direction 0..7 : N, NE, E, SE, S, SW, W, NW.
- `Speed` — Integer, limité à 0..255 et réduit à byte ; 0 - demande d'arrêt. Code de protocole, pas vitesse en cellules/seconde.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.
- Ne déplace pas le personnage le long de Pathfinder, n'attend pas de pas et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande la direction et la vitesse du bateau.

Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MoveBoat`.

Ne déplace pas le personnage le long de Pathfinder, n'attend pas de pas et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande la direction et la vitesse du bateau.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande la direction et la vitesse du bateau.

    # Demande la direction et la vitesse du bateau.
    UO.MoveBoat(0, 1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande la direction et la vitesse du bateau.

### Option explicite

```vb
# Option explicite
#
# Demande la direction et la vitesse du bateau.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7),
    # clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

    # Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande la direction et la vitesse du bateau.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ne déplace pas le personnage le long de Pathfinder, n'attend pas de pas et ne renvoie pas les coordonnées du bateau. Serveur
    # peut rejeter la demande.

    # Ne déplace pas le personnage le long de Pathfinder, n'attend pas de pas et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.
    UO.MoveBoat(0, 0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Ne déplace pas le personnage le long de Pathfinder, n'attend pas de pas et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
