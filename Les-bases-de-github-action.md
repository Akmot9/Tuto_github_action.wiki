
# GitHub Actions Syntaxe

Les GitHub Actions sont un moyen d'automatiser les workflows de développement de logiciels directement depuis votre référentiel GitHub. Ces workflows sont définis à l'aide de fichiers YAML dans un répertoire `.github/workflows` de votre dépôt.

## Structure de base

```yaml
name: Nom du workflow # Nom optionnel du workflow
on: [push] # Événement qui déclenche le workflow

jobs: # Liste des travaux à effectuer
  build: # Identifiant unique pour ce travail
    runs-on: ubuntu-latest # Environnement d'exécution

    steps: # Étapes pour exécuter ce travail
    - name: Vérifier le code source
      uses: actions/checkout@v2 # Utilisation d'une action préexistante

    - name: Exécuter des commandes
      run: echo "Hello, world!" # Commande à exécuter
```
## Principaux éléments

- **name**: Donne un nom au workflow. Utile pour l'identifier dans l'interface GitHub.
  
- **on**: Définit l'événement qui déclenchera le workflow. Peut être `push`, `pull_request`, etc. Vous pouvez également définir des règles plus complexes.

- **jobs**: Contient une ou plusieurs tâches (appelées "jobs") qui sont exécutées pendant le workflow.

- **runs-on**: Spécifie le type de runner sur lequel le job s'exécute. Par exemple, `ubuntu-latest` pour la dernière version d'Ubuntu.

- **steps**: Une liste d'étapes à exécuter dans le job. Chaque étape peut exécuter une commande shell, utiliser une action préexistante, etc.

## Utilisation d'actions existantes

Vous pouvez utiliser des actions pré-existantes grâce à la syntaxe `uses`. Par exemple :

```yaml
uses: actions/checkout@v2
```
Cela utilise l'action checkout à partir du dépôt GitHub actions/checkout et utilise la version v2. Les actions existantes peuvent accomplir une grande variété de tâches, allant du contrôle du code source à l'exécution de tests, et peuvent être trouvées dans le marketplace de GitHub Actions ou dans des dépôts GitHub publics.

## Variables et Matrices

GitHub Actions permet également l'utilisation de variables et de matrices pour effectuer des tâches plus complexes. Les variables peuvent être définies au niveau du workflow, du job ou de l'étape, et peuvent être utilisées pour personnaliser l'exécution du workflow.

### Matrices

Avec les matrices, vous pouvez exécuter des jobs sur plusieurs versions d'un langage de programmation, différents systèmes d'exploitation, ou toute autre combinaison de paramètres. Voici comment définir une matrice :

```yaml
jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
```
Dans cet exemple, le job build sera exécuté sur trois différents systèmes d'exploitation : Ubuntu, macOS, et Windows.

## Variables d'environnement

Les variables d'environnement sont des variables qui sont définies au niveau du workflow, du job, ou de l'étape et qui peuvent être utilisées dans les différentes étapes du workflow. Elles sont utiles pour stocker des valeurs qui seront réutilisées à plusieurs endroits ou pour stocker des informations sensibles comme des mots de passe (bien que pour des informations sensibles, il soit recommandé d'utiliser des `secrets`).

### Définition des variables d'environnement

Vous pouvez définir des variables d'environnement au niveau du workflow en utilisant le mot-clé `env` :

```yaml
env:
  MY_VARIABLE: "Hello, world"
```

### Utilisation des variables d'environnement

Les variables d'environnement définies au niveau du workflow, du job, ou de l'étape peuvent être utilisées dans les commandes et les scripts de votre workflow. Vous pouvez y accéder en utilisant la syntaxe `${{ env.NOM_DE_LA_VARIABLE }}`.

#### Exemple d'utilisation basique :

Supposons que vous ayez défini une variable d'environnement appelée `MY_VARIABLE` au niveau du workflow :

```yaml
env:
  MY_VARIABLE: "Hello, world"
```
Vous pouvez utiliser cette variable dans une étape comme suit :
```ỳaml
- name: Afficher la variable d'environnement
  run: echo ${{ env.MY_VARIABLE }}
```
Dans cet exemple, la commande echo affichera "Hello, world", qui est la valeur de MY_VARIABLE.
Variables d'environnement dans des scripts :

Si vous utilisez un script shell dans une étape, vous pouvez également accéder aux variables d'environnement directement :

```yaml
- name: Utiliser la variable d'environnement dans un script
  run: |
    echo "La valeur de MY_VARIABLE est : $MY_VARIABLE"
```

Dans ce cas, le $MY_VARIABLE dans le script est automatiquement remplacé par sa valeur, qui est "Hello, world" dans cet exemple.