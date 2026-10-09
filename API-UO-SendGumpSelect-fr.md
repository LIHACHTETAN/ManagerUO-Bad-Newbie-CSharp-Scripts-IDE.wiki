# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie ButtonID pour le serveur Gump sélectionné.

## Syntaxe exacte

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## Paramètres

- `triggerId` — Integer ou chaîne numérique - serveur ButtonID. 0 signifie généralement fermeture/échec, mais l'action exacte est déterminée par le serveur. Un ButtonID visible dans l’arborescence n’est pas requis.
- `gumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer. Utilisé uniquement sous forme à deux arguments (gumpIndex, triggerId).
- `serial` — Dans les formulaires à partir des arguments 3/4 - numérique 32-bit serial. 0 ou -1 désactive le filtre serial ; les nombres restants, y compris les nombres négatifs avec le bit le plus significatif, sont comparés exactement.
- `gumpId` — Dans les formulaires à partir des arguments 3/4 - numérique 32-bit GumpID. 0 ou -1 désactive le filtre GumpID. Les chaînes Hex sont autorisées ; les noms AddObject ne sont pas autorisés ici.
- `timeout` — Quatrième argument facultatif, Integer millisecondes pour attendre une paire ID correspondante. Par défaut, 0 correspond à une tentative immédiate ; Le négatif est limité à 0. Intervalle de nouveau test 20 ms.

## Retour

Integer - 1, si un serveur Gump en direct est trouvé et que la réponse est appelée ; 0 si la fenêtre n'est pas trouvée avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Un argument sélectionne le gump précédemment sélectionné par ce script ; s'il est fermé/non sélectionné - le dernier élément de la liste actuelle. Deux arguments spécifient un index strict. Trois/quatre - une paire de ID avec filtres.
- La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SendGumpSelect

Envoie ButtonID pour le serveur sélectionné.

Formulaires enregistrés :
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SendGumpSelect`.

#### 2. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Un argument sélectionne le gump précédemment sélectionné par ce script ; s'il est fermé/non sélectionné - le dernier élément de la liste actuelle. Deux arguments spécifient un index strict. Trois/quatre - une paire de ID avec filtres.

Fragment testé C# :
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SendGumpSelect`.

#### 3. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SendGumpSelect`.

#### 4. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SendGumpSelect`.

#### 5. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SendGumpSelect`.

#### 6. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SendGumpSelect`.

#### 7. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SendGumpSelect`.

#### 8. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SendGumpSelect`.

#### 9. SendGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La sélection et l'appel d'une réponse se produisent dans une seule demande de fil de jeu. L'attente est annulée par l'arrêt de la procédure. Ne confondez pas une réponse directe du serveur avec un changement de page : le bouton SwitchPage nécessite NumGumpButton.

Fragment testé C# :
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SendGumpSelect`.

Integer - 1, si un serveur Gump en direct est trouvé et que la réponse est appelée ; 0 si la fenêtre n'est pas trouvée avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.


## Exemples

### Répondre à la fenêtre sélectionnée

```vb
# Répondre à la fenêtre sélectionnée
#
# Envoie ButtonID pour le serveur Gump sélectionné.
#
# Integer - 1, si un serveur Gump en direct est trouvé et que la réponse est appelée ; 0 si fenêtre introuvable
# avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

SUB Main()
    # SelectGump sélectionne le type/serial 0x12345678 ou signale l'absence ; 100 - ButtonID.
    # S'il n'y a plus de fenêtre sélectionnée, le formulaire à un argument utilise la dernière fenêtre disponible. Pour
    # Pour une identité stricte, utilisez le formulaire avec deux ID.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**Explication des paramètres et du déroulement:**

- SelectGump sélectionne le type/serial 0x12345678 ou signale l'absence ; 100 - ButtonID.
- S'il n'y a plus de fenêtre sélectionnée, le formulaire à un argument utilise la dernière fenêtre disponible. Pour une identité stricte, utilisez un formulaire avec deux ID.

### Répondre au premier élément de la liste

```vb
# Répondre au premier élément de la liste
#
# Envoie ButtonID pour le serveur Gump sélectionné.
#
# Integer - 1, si un serveur Gump en direct est trouvé et que la réponse est appelée ; 0 si fenêtre introuvable
# avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

SUB Main()
    # 0 - indice, 100 - ButtonID. Ce n'est pas serial=0 ni GumpID=100.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 - indice, 100 - ButtonID. Ce n'est pas serial=0 ni GumpID=100.

### Répondez spécifiquement à la fenêtre de la photo

```vb
# Répondez spécifiquement à la fenêtre de la photo
#
# Envoie ButtonID pour le serveur Gump sélectionné.
#
# Integer - 1, si un serveur Gump en direct est trouvé et que la réponse est appelée ; 0 si fenêtre introuvable
# avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. Changer l'index ne redirigera pas la réponse
    # à un autre type/propriétaire.
    # Serial/GumpID avec les valeurs 0/-1 sont des filtres sans restriction ; les paires identiques ne le sont pas
    # faire la distinction entre les instances rouvertes.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. La modification de l'index ne redirigera pas la réponse vers un autre type/propriétaire.
- Serial/GumpID avec les valeurs 0/-1 sont des filtres sans restriction ; les paires identiques ne distinguent pas les instances rouvertes.

### Attendez-vous à un type spécifique

```vb
# Attendez-vous à un type spécifique
#
# Envoie ButtonID pour le serveur Gump sélectionné.
#
# Integer - 1, si un serveur Gump en direct est trouvé et que la réponse est appelée ; 0 si fenêtre introuvable
# avant l'expiration du délai d'attente. Ne renvoie pas le ID sélectionné et n'attend pas que le serveur confirme le résultat.

SUB Main()
    # 0 désactive le filtre serial ; 0x87654321 — ID exact avec le bit le plus significatif ; 100 - bouton ; 2000 —
    # attente maximale en ms. Non utilisé comme wildcard inconditionnel.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 désactive le filtre serial ; 0x87654321 - ID exact avec le bit le plus significatif ; 100 - bouton ; 2000 — attente maximale en ms. Non utilisé comme wildcard inconditionnel.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
