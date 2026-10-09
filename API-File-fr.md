# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée un objet pour la lecture ligne par ligne d'entiers et l'écriture dans un fichier local. L'appel File lui-même n'ouvre pas le fichier.

## Syntaxe exacte

```text
File(fileName:Any) -> Any
```

## Paramètres

- `fileName` — Chemin d'accès au fichier sous forme de chaîne. Un chemin absolu sélectionne un emplacement exact ; relatif est résolu à partir du répertoire de travail du processus client. Le dossier parent doit exister.

## Retour

Object avec les méthodes Open(), Create(), Close(), WriteLn(value), ReadNumber(). Il s'agit d'un objet de script, pas d'un serial, ni d'un texte de contenu, ni d'un handle Integer. Des erreurs de chemin/accès se produisent lors de l’ouverture ou de l’écriture.

## Comportement

- Open() ouvre un fichier existant en lecture depuis le début. Create() crée un fichier pour l'écriture ou réinitialise complètement le contenu précédent ; ce n'est pas append. La répétition Open/Create ferme d'abord le mode précédent.
- WriteLn(value) écrit la représentation sous forme de chaîne de la valeur et une nouvelle ligne, puis vide le tampon. La méthode renvoie Unit. Sans ce mode, Create provoque une erreur plutôt que de perdre silencieusement l'enregistrement.
- ReadNumber() lit la ligne suivante et renvoie Integer. Une chaîne non numérique, une chaîne vide, un débordement ou une fin de fichier donne 0. Cette méthode n'a pas de fonctionnalité distincte EOF ; utiliser un nombre connu d’enregistrements.
- Open/Create/Close renvoient Unit. Close libère le fichier ; Le Close répété est sûr. Fermez explicitement le fichier une fois terminé. L'ouverture du script dans l'éditeur IDE s'effectue par des boutons distincts File/Open, et non par cet objet.

### Fonctions internes : paramètres, état et implémentation réelle

La création de File et les opérations ultérieures des exemples sont analysées. File(path) crée un handle privé. Open, Create et Close sont des appels distincts aux méthodes sur cet objet.

#### 1. File

Crée un objet pour la lecture ligne par ligne d'entiers et l'écriture dans un fichier local. L'appel File lui-même n'ouvre pas le fichier. Open() ouvre un fichier existant en lecture depuis le début. Create() crée un fichier pour l'écriture ou réinitialise complètement le contenu précédent ; ce n'est pas append. La répétition Open/Create ferme d'abord le mode précédent. WriteLn(value) écrit la représentation sous forme de chaîne de la valeur et une nouvelle ligne, puis vide le tampon. La méthode renvoie Unit. Sans mode, Create provoque une erreur plutôt que de perdre silencieusement l'enregistrement. ReadNumber() lit la ligne suivante et renvoie Integer. Une chaîne non numérique, une chaîne vide, un débordement ou une fin de fichier donne 0. Cette méthode n'a pas de signe distinct EOF ; utiliser un nombre connu d’enregistrements. Open/Create/Close renvoient Unit. Close libère le fichier ; répéter Close est sûr. Fermez explicitement le fichier une fois terminé. L'ouverture du script dans l'éditeur IDE s'effectue par des boutons distincts File/Open, et non par cet objet.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `File`.

#### 2. Create

La méthode `Create` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; fonction `Create`.

#### 3. Create

La méthode `Create` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; fonction `Create`.

#### 4. Open

La méthode `Open` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; fonction `Open`.

#### 5. Close

La méthode `Close` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; fonction `Close`.

Résultat de la commande externe : Object avec les méthodes Open(), Create(), Close(), WriteLn(value), ReadNumber(). Il s'agit d'un objet de script, pas d'un serial, ni d'un texte de contenu, ni d'un handle Integer. Des erreurs de chemin/accès se produisent lors de l’ouverture ou de l’écriture.


## Exemples

### Créer un fichier avec deux chaînes numériques

```vb
# Créer un fichier avec deux chaînes numériques
#
# Crée un objet pour la lecture ligne par ligne d'entiers et l'écriture dans un fichier local.
# L'appel File lui-même n'ouvre pas le fichier.
#
# Object avec les méthodes Open(), Create(), Close(), WriteLn(value), ReadNumber(). Il s'agit
# d'un objet de script, pas d'un serial, ni d'un texte de contenu, ni d'un handle Integer. Des
# erreurs de chemin/accès se produisent lors de l’ouverture ou de l’écriture.

SUB Main()
    # fileName est un chemin relatif approximatif. Create écrase complètement ce fichier ;
    # sélectionnez un nom qui ne contient pas les données requises.
    # Deux WriteLn créent les chaînes 50 et 350. Ces méthodes ne renvoient pas le nombre de lignes
    # écrites. Close sort.

    # fileName est un chemin relatif approximatif. Create écrase complètement ce fichier ; sélectionnez un nom qui ne contient pas les données requises.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**Explication des paramètres et du déroulement:**

- fileName est un chemin relatif approximatif. Create écrase complètement ce fichier ; sélectionnez un nom qui ne contient pas les données requises.
- Deux WriteLn créent les chaînes 50 et 350. Ces méthodes ne renvoient pas le nombre de lignes écrites. Close sort.

### Lisez les deux fameuses lignes

```vb
# Lisez les deux fameuses lignes
#
# Crée un objet pour la lecture ligne par ligne d'entiers et l'écriture dans un fichier local.
# L'appel File lui-même n'ouvre pas le fichier.
#
# Object avec les méthodes Open(), Create(), Close(), WriteLn(value), ReadNumber(). Il s'agit
# d'un objet de script, pas d'un serial, ni d'un texte de contenu, ni d'un handle Integer. Des
# erreurs de chemin/accès se produisent lors de l’ouverture ou de l’écriture.

SUB Main()
    # Avant de s'exécuter, le fichier doit contenir deux chaînes numériques, comme dans l'exemple
    # précédent.
    # ReadNumber renvoie tour à tour le numéro de chaque ligne. 0 ne prouve pas le succès : cela
    # signifie également EOF ou une chaîne invalide.

    # Avant de s'exécuter, le fichier doit contenir deux chaînes numériques, comme dans l'exemple précédent.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**Explication des paramètres et du déroulement:**

- Avant de s'exécuter, le fichier doit contenir deux chaînes numériques, comme dans l'exemple précédent.
- ReadNumber renvoie tour à tour le numéro de chaque ligne. 0 ne prouve pas le succès : cela signifie également EOF ou une chaîne invalide.

### Passer de l'écriture à la lecture par le même objet

```vb
# Passer de l'écriture à la lecture par le même objet
#
# Crée un objet pour la lecture ligne par ligne d'entiers et l'écriture dans un fichier local.
# L'appel File lui-même n'ouvre pas le fichier.
#
# Object avec les méthodes Open(), Create(), Close(), WriteLn(value), ReadNumber(). Il s'agit
# d'un objet de script, pas d'un serial, ni d'un texte de contenu, ni d'un handle Integer. Des
# erreurs de chemin/accès se produisent lors de l’ouverture ou de l’écriture.

SUB Main()
    # Create écrase un fichier d'exemple distinct, WriteLn écrase 7.
    # Open ferme le mode écriture et ouvre le mode lecture depuis le début. value reçoit 7. Il n'est
    # pas nécessaire de créer un deuxième objet File pour le même chemin.

    # Create écrase un fichier d'exemple distinct, WriteLn écrase 7.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- Create écrase un fichier d'exemple distinct, WriteLn écrase 7.
- Open ferme le mode écriture et ouvre le mode lecture depuis le début. value reçoit 7. Il n'est pas nécessaire de créer un deuxième objet File pour le même chemin.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
