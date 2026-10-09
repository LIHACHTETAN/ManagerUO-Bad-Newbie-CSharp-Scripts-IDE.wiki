# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

## Syntaxe exacte

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `type` — Graphic/type du deuxième article, Integer/hex/nommé type.
- `color` — Deuxième sujet hue en option ; -1 est any par défaut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Autorise le premier serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(first,second). L'ordre des cibles est maintenu.
- Si au moins un objectif est manquant/non positif – message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitTargetObjectType

Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

Autorise le premier serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(first,second). L'ordre des cibles est maintenu.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetObjectType`.

#### 2. FindType

Autorise le premier serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(first,second). L'ordre des cibles est maintenu.

Si au moins un objectif est manquant/non positif – message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `FindType`.

#### 3. WaitTargetObject

Si au moins un objectif est manquant/non positif – message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

Si au moins un objectif est manquant/non positif – message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

    # Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**Explication des paramètres et du déroulement:**

- Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.

### Option explicite

```vb
# Option explicite
#
# Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Autorise le premier serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux
    # positif, provoque bridge.WaitTargetObject(first,second). L'ordre des cibles est maintenu.

    # Autorise le premier serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(first,second). L'ordre des cibles est maintenu.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Autorise le premier serial à GetObject ; le second recherche FindType(type,color,1,-1,false). Si les deux sont positifs, appelle bridge.WaitTargetObject(first,second). L'ordre des cibles est maintenu.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Si au moins une cible est manquante/non positive - message et CancelNextTarget, les deux cibles ne sont pas
    # sont placés. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

    # Si au moins un objectif est manquant/non positif – message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explication des paramètres et du déroulement:**

- Si au moins un objectif est manquant/non positif – message et CancelNextTarget, les deux objectifs ne sont pas définis. La branche ne met pas à jour TicksTarget et n'utilise pas l'élément.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
