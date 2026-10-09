# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime un serial de la liste des ignorés normaux.

## Syntaxe exacte

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.
- Changement local du filtre de recherche ; les paquets ne sont pas envoyés.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Supprime un serial de la liste des ignorés normaux.

Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Unignore`.

Changement local du filtre de recherche ; les paquets ne sont pas envoyés.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Supprime un serial de la liste des ignorés normaux.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Supprime un serial de la liste des ignorés normaux.

    # Supprime un serial de la liste des ignorés normaux.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Supprime un serial de la liste des ignorés normaux.

### Option explicite

```vb
# Option explicite
#
# Supprime un serial de la liste des ignorés normaux.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.Unignore supprime ID de State.IgnoredSerials. Autres serial et filtres nommés
    # Les AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.

    # Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Supprime un serial de la liste des ignorés normaux.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Changement local du filtre de recherche ; les paquets ne sont pas envoyés.

    # Changement local du filtre de recherche ; les paquets ne sont pas envoyés.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists vérifie uniquement le chargement des objets locaux
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Changement local du filtre de recherche ; les paquets ne sont pas envoyés.

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
