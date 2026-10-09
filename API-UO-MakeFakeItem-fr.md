# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée ou modifie uniquement un élément client local.

## Syntaxe exacte

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Paramètres

- `type` — Obligatoire graphic 1..65535 ; type sans nom via ResolveType : cette branche legacy utilise Arg/Integer.
- `serial` — Article en option serial. 0 (par défaut) alloue un ID libre à partir de la plage locale autour de 0x7FFEFFFF ; un item explicite serial peut correspondre à un élément déjà chargé et modifier son modèle local.
- `count` — Quantité facultative, 1 par défaut. Le non positif devient 1 ; maximum 65535.
- `color` — hue en option, 0 par défaut ; limité à 0..65535.
- `x` — Coordonnées mondiales facultatives, self par défaut ; les négatifs utilisent self, puis se limitent à 0..65535. Z est toujours le Player.Z actuel.
- `y` — Coordonnées mondiales facultatives, self par défaut ; les négatifs utilisent self, puis se limitent à 0..65535. Z est toujours le Player.Z actuel.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- CreateFakeItem nécessite Player et graphic/item serial valides. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.
- La commande Legacy supprime le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Crée ou modifie uniquement un élément client local.

CreateFakeItem nécessite Player et graphic/item serial valides. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem nécessite Player et graphic/item serial valides. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CreateFakeItem`.

La commande Legacy supprime le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Crée ou modifie uniquement un élément client local.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Crée ou modifie uniquement un élément client local.

    # Crée ou modifie uniquement un élément client local.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Explication des paramètres et du déroulement:**

- Crée ou modifie uniquement un élément client local.

### Option explicite

```vb
# Option explicite
#
# Crée ou modifie uniquement un élément client local.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # CreateFakeItem nécessite Player et graphic/item serial valides. Le retour du GetOrCreateItem
    # modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground container 0xFFFFFFFF,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et
    # IsMulti=false.

    # CreateFakeItem nécessite Player et graphic/item serial valides. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Explication des paramètres et du déroulement:**

- CreateFakeItem nécessite Player et graphic/item serial valides. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Crée ou modifie uniquement un élément client local.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La commande Legacy supprime le serial renvoyé. Lorsque 0 affiche un message d'erreur. Serveur
    # l'objet ne crée pas : l'action ne fournit pas d'objet, de butin ou de droits de transport réels. Pour
    # Par exemple, laissez serial=0.

    # La commande Legacy supprime le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Explication des paramètres et du déroulement:**

- La commande Legacy supprime le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
