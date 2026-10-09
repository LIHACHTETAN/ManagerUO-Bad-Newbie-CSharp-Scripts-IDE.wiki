# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.

## Syntaxe exacte

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## Paramètres

- `ProfileName` — Le nom du profil/personnage enregistré résolu par TryResolveProfileCharacter pour le shard sélectionné. Un nom vide/inconnu donne -4.
- `ShardName` — Nom facultatif shard. Une valeur vide utilise CurrentProfile.ServerName, World.ServerName ou LastServerName.
- `CharName` — Nom du personnage facultatif. Une valeur vide utilise le nom du profil enregistré.

## Retour

Integer : 0 - le choix est préparé ; -2 — la session de gestionnaire ou le monde de connexion/de jeu est actif ; -3 - plusieurs scripts sont exécutés ; -4 - le nom de profil/shard n'est pas autorisé.

## Comportement

- ChangeProfile transmet un shard/character vide ; ExtChangeProfile autorise les shard et character explicites. Dans la session du gestionnaire, vous devez sélectionner une autre session dans ClassicUO Manager - la session en cours enregistre son profil.
- En cas de succès, enregistre et décharge le profil actuel, modifie le LastServerName, enregistre les paramètres et attribue le prochain character. La connexion elle-même ne démarre pas ; Connect est appelé séparément.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée. A ce stade, les `ChangeProfileSelection` sont appelés. ChangeProfile transmet un shard/character vide ; ExtChangeProfile autorise les shard et character explicites. Dans la session du gestionnaire, vous devez sélectionner une autre session dans ClassicUO Manager - la session en cours enregistre son profil. En cas de succès, enregistre et décharge le profil actuel, modifie le LastServerName, enregistre les paramètres et attribue le prochain character. La connexion elle-même ne démarre pas ; Connect est appelé séparément.

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

La méthode `ChangeProfileSelection` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ChangeProfileSelection`.

Résultat de la commande externe : Integer : 0 - le choix est préparé ; -2 — la session de gestionnaire ou le monde de connexion/de jeu est actif ; -3 - plusieurs scripts sont exécutés ; -4 - le nom de profil/shard n'est pas autorisé.


## Exemples

### Vérifier le code défaut

```vb
# Vérifier le code défaut
#
# Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est
# déconnectée.
#
# Integer : 0 - le choix est préparé ; -2 — la session de gestionnaire ou le monde de
# connexion/de jeu est actif ; -3 - plusieurs scripts sont exécutés ; -4 - le nom de
# profil/shard n'est pas autorisé.

SUB Main()
    # Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.

    # Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Explication des paramètres et du déroulement:**

- Utilisez le nom du profil réellement enregistré ; un code négatif décrit un échec.

### Nom vide

```vb
# Nom vide
#
# Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est
# déconnectée.
#
# Integer : 0 - le choix est préparé ; -2 — la session de gestionnaire ou le monde de
# connexion/de jeu est actif ; -3 - plusieurs scripts sont exécutés ; -4 - le nom de
# profil/shard n'est pas autorisé.

SUB Main()
    # Un client standalone désactivé sans autre violation renvoie -4 pour un nom vide.

    # Un client standalone désactivé sans autre violation renvoie -4 pour un nom vide.
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Explication des paramètres et du déroulement:**

- Un client standalone désactivé sans autre violation renvoie -4 pour un nom vide.

### Connexion après sélection réussie

```vb
# Connexion après sélection réussie
#
# Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est
# déconnectée.
#
# Integer : 0 - le choix est préparé ; -2 — la session de gestionnaire ou le monde de
# connexion/de jeu est actif ; -3 - plusieurs scripts sont exécutés ; -4 - le nom de
# profil/shard n'est pas autorisé.

SUB Main()
    # Connect est appelé uniquement après le code 0 ; La réponse du serveur n'a pas encore été
    # confirmée.

    # Connect est appelé uniquement après le code 0 ; La réponse du serveur n'a pas encore été confirmée.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Connect est appelé uniquement après le code 0 ; La réponse du serveur n'a pas encore été confirmée.

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
