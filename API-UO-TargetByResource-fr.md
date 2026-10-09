# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.

## Syntaxe exacte

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## Paramètres

- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `Resource` — Élément Graphic/type à rechercher, ResolveType autorisé ; il ne s'agit pas du numéro de champ resource de Pascal API.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si found != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).
- Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.

Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si found != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. FindType

Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si found != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).

Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `FindType`.

#### 3. WaitTargetObject

Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.

Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

#### 4. UseObject

Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.

    # Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**Explication des paramètres et du déroulement:**

- Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.

### Option explicite

```vb
# Option explicite
#
# Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si found !=
    # 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).

    # Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si found != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans cette implémentation, FindType(ResolveType(Resource), -1, 0, -1, true) recherche un élément. Si found != 0, d'abord bridge.WaitTargetObject(ObjID), puis bridge.UseObject(found).

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Recherche un élément dans graphic, prépare une cible donnée et utilise l'élément trouvé.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de message séparé
    # Package resource-target ; scope=0 sélectionne les éléments avec RootContainer=Player.Serial, y compris
    # contenu/équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche est scope0 elle-même
    # utilise RootContainer.

    # Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explication des paramètres et du déroulement:**

- Rien n'a été trouvé - rien n'est installé ou utilisé. La commande n'envoie pas de paquet resource-target distinct ; scope=0 sélectionne les articles avec RootContainer=Player.Serial, y compris le contenu/l'équipement de l'inventaire ; recursive=true est transmis par bridge, mais cette branche scope0 elle-même utilise RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
