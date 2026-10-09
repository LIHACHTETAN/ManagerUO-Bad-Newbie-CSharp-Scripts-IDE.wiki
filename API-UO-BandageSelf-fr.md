# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Place le personnage comme wait-target et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le serveur.

## Syntaxe exacte

```text
UO.BandageSelf() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

`Unit`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.

## Comportement

- Runtime définit la cible sur `Self`, puis recherche dans le sac à dos l'élément de type `0x0E21` correspondant le plus proche à n'importe quel hue et l'utilise. Si le pansement n'est pas trouvé, la recherche le signale dans le journal système ; le résultat de la recherche n'est pas renvoyé au script appelant. La possibilité et le résultat du traitement dépendent de l'état du serveur sur le personnage.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BandageSelf

Place le personnage comme wait-target et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le serveur. Runtime définit la cible sur `Self`, puis recherche dans le sac à dos l'élément de type `0x0E21` correspondant le plus proche à n'importe quel hue et l'utilise. Si le pansement n'est pas trouvé, la recherche le signale dans le journal système ; le résultat de la recherche n'est pas renvoyé au script appelant. La possibilité et le résultat du traitement dépendent de l'état du serveur sur le personnage.

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BandageSelf`.

Résultat de la commande externe : `Unit`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.


## Exemples

### Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.

```vb
# Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.
#
# Place le personnage comme wait-target et utilise un bandage de type `0x0E21` sélectionné dans
# le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le
# serveur.
#
# `Unit`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.

SUB Main()
    # Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.

    # Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.
    UO.BandageSelf()
END SUB
```

**Explication des paramètres et du déroulement:**

- Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.

### Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement.

```vb
# Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du
# traitement.
#
# Place le personnage comme wait-target et utilise un bandage de type `0x0E21` sélectionné dans
# le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le
# serveur.
#
# `Unit`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.

SUB Main()
    # Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du
    # traitement.

    # Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement.
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement.

### La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement.

```vb
# La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du
# traitement.
#
# Place le personnage comme wait-target et utilise un bandage de type `0x0E21` sélectionné dans
# le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le
# serveur.
#
# `Unit`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.

SUB ApplyBandage()
    # La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement.
    UO.BandageSelf()
END SUB

SUB Main()
    # La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du
    # traitement.

    ApplyBandage()
END SUB
```

**Explication des paramètres et du déroulement:**

- La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement.

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
