# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou enregistre le masque de paramètres local LOS runtime.

## Syntaxe exacte

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## Paramètres

- `value` — Integer en option ; aucun argument en lecture seule. Dans ce fil, la plage et les bits individuels ne sont pas vérifiés. L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.

## Retour

Integer - state.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, et non de Boolean et non du résultat d'un contrôle de visibilité.

## Comportement

- ExecuteClientApiCompatibility attribue state.LosOptions si un argument lui est donné et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.
- Le paramètre appartient à runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.
- L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.
- Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.
- CheckLosCell parcourt Land/Static/Multi/Item chargés dans une cellule. Impassable Land bloque si abs(rayZ-land.Z)<=20. Les drapeaux Static/Multi/Item s’appliquent dans tile.Z-2 .. tile.Z+max(1,Height)+2 ; un Window autorisé en custom est ignoré avant Wall/Impassable/NoShoot. Le rayon X/Y utilise Bresenham, au plus 4096 pas ; Z suit les surfaces de CheckWorldStep, pas une interpolation vers Zto, avec tolérance finale 20.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit ou enregistre le masque de paramètres local LOS runtime.

Integer - state.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, et non de Boolean et non du résultat d'un contrôle de visibilité.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.

Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.

CheckLosCell parcourt Land/Static/Multi/Item chargés dans une cellule. Impassable Land bloque si abs(rayZ-land.Z)<=20. Les drapeaux Static/Multi/Item s’appliquent dans tile.Z-2 .. tile.Z+max(1,Height)+2 ; un Window autorisé en custom est ignoré avant Wall/Impassable/NoShoot. Le rayon X/Y utilise Bresenham, au plus 4096 pas ; Z suit les surfaces de CheckWorldStep, pas une interpolation vers Zto, avec tolérance finale 20.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CheckWorldStep`.

#### 4. CheckLosCell

L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.

CheckLosCell parcourt Land/Static/Multi/Item chargés dans une cellule. Impassable Land bloque si abs(rayZ-land.Z)<=20. Les drapeaux Static/Multi/Item s’appliquent dans tile.Z-2 .. tile.Z+max(1,Height)+2 ; un Window autorisé en custom est ignoré avant Wall/Impassable/NoShoot. Le rayon X/Y utilise Bresenham, au plus 4096 pas ; Z suit les surfaces de CheckWorldStep, pas une interpolation vers Zto, avec tolérance finale 20.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CheckLosCell`.

Le paramètre appartient à runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit ou enregistre le masque de paramètres local LOS runtime.
#
# Integer - state.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, pas de Boolean et non
# résultat du contrôle de visibilité.

Sub Main()
    # Lit ou enregistre le masque de paramètres local LOS runtime.

    # Lit ou enregistre le masque de paramètres local LOS runtime.
    UO.Print(UO.LOSOptions())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit ou enregistre le masque de paramètres local LOS runtime.

### Option explicite

```vb
# Option explicite
#
# Lit ou enregistre le masque de paramètres local LOS runtime.
#
# Integer - state.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, pas de Boolean et non
# résultat du contrôle de visibilité.

Sub Main()
    # ExecuteClientApiCompatibility attribue state.LosOptions à partir d'un argument et renvoie
    # c'est le même domaine. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.

    # ExecuteClientApiCompatibility attribue state.LosOptions si un argument lui est donné et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility attribue state.LosOptions si un argument lui est donné et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit ou enregistre le masque de paramètres local LOS runtime.
#
# Integer - state.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, pas de Boolean et non
# résultat du contrôle de visibilité.

Sub Main()
    # Le paramètre appartient à runtime. Il ne garantit pas la visibilité du serveur et n'est pas une méthode
    # franchir les obstacles.

    # Le paramètre appartient à runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**Explication des paramètres et du déroulement:**

- Le paramètre appartient à runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
