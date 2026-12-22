# Guide Complet : Mon Projet GitHub Actions

## C'est quoi ce projet ?

Imagine que tu construis un robot qui fait des choses automatiquement a ta place.
C'est exactement ce que fait **GitHub Actions** ! C'est un robot qui execute des commandes sur un ordinateur distant (dans le cloud) chaque fois que tu envoies du code sur GitHub.

Dans ce projet, on a cree **deux robots** (on les appelle des **workflows**) qui font des choses differentes.

---

## Les fichiers du projet

Voici tous les fichiers du projet, comme un arbre :

```
github_actions/            <-- Le dossier principal (la maison du projet)
|
|-- README.md              <-- Une petite description du projet
|-- DOCUMENTATION.md       <-- Ce fichier que tu lis maintenant !
|-- .gitignore             <-- La liste des fichiers a ignorer
|
|-- .github/
    |-- workflows/         <-- Le dossier ou vivent nos robots
        |-- my_first_workflow.yml      <-- Robot numero 1
        |-- multiple_shells.yml        <-- Robot numero 2
```

---

## Explication de chaque fichier

---

### 1. README.md

C'est comme la **couverture d'un livre**. Quand quelqu'un arrive sur le projet, c'est la premiere chose qu'il voit. On y explique en quelques mots ce que fait le projet.

---

### 2. .gitignore

C'est comme une **liste de choses a ne pas mettre dans la valise**.

Quand on envoie notre code sur GitHub, il y a des fichiers qu'on ne veut PAS envoyer :
- Les fichiers secrets (comme les mots de passe dans `.env`)
- Les fichiers temporaires que l'ordinateur cree tout seul (`__pycache__`)
- Les fichiers de notre editeur de code (`.vscode`, `.idea`)

Le `.gitignore` dit a Git : "Ignore ces fichiers, ne les envoie pas !"

---

### 3. Robot numero 1 : `my_first_workflow.yml`

**Nom du robot :** "Shell commands"

#### Quand est-ce qu'il se reveille ?

Chaque fois que quelqu'un fait un **push** (envoie du code sur GitHub).
C'est comme une sonnette : des qu'on appuie dessus (push), le robot se met en marche.

#### Qu'est-ce qu'il fait ?

Il fait son travail sur **2 ordinateurs differents** en meme temps :
- Un ordinateur avec **Ubuntu latest** (la derniere version)
- Un ordinateur avec **Ubuntu 22.04** (une version plus ancienne)

C'est ce qu'on appelle une **matrix** (matrice). C'est comme faire un test dans 2 salles de classe differentes pour verifier que ca marche partout.

#### Les etapes du robot (steps) :

| Etape | Ce qu'il fait | C'est comme si... |
|-------|--------------|-------------------|
| 1 | Affiche "Hello world" a l'ecran | Le robot dit bonjour pour montrer qu'il est bien reveille |
| 2 | Verifie la version de Python, cree un fichier, et liste les fichiers | Le robot range sa chambre et verifie ses outils |

**Le code de l'etape 2 en detail :**
```
python3 -V          --> Demande "Quelle version de Python j'ai ?"
touch mon_fichier   --> Cree un fichier vide (comme poser une feuille blanche sur le bureau)
ls -l               --> Liste tous les fichiers (comme regarder tout ce qu'il y a sur le bureau)
```

---

### 4. Robot numero 2 : `multiple_shells.yml`

**Nom du robot :** "Multiple shells commands"

#### Quand est-ce qu'il se reveille ?

Il se reveille dans **2 situations** :
1. Quand quelqu'un fait un **push** sur la branche **main** (la branche principale)
2. Quand quelqu'un fait une **pull request** (une demande pour ajouter du code) avec ces actions :
   - `closed` : la demande est fermee
   - `assigned` : quelqu'un est assigne a la demande
   - `opened` : la demande vient d'etre ouverte
   - `reopened` : la demande est rouverte

#### Ce robot a 2 missions (jobs) :

---

##### Mission 1 : "run-shell-command" (sur Ubuntu/Linux)

Ce job tourne sur un ordinateur **Ubuntu** (Linux).

Il execute du **code Python** pour demander a l'ordinateur : "C'est quoi ton processeur ?"

```python
import platform
print(platform.processor())
```

C'est comme demander a quelqu'un : "C'est quoi ta marque de cerveau ?"

---

##### Mission 2 : "run-windows-command" (sur Windows)

**ATTENTION** : Ce job attend que la Mission 1 soit terminee avant de commencer !
C'est grace a `needs: ["run-shell-command"]`. C'est comme dire : "Attends que ton grand frere ait fini avant de commencer."

Ce job tourne sur un ordinateur **Windows**.

| Etape | Ce qu'il fait | Le shell utilise | C'est comme si... |
|-------|--------------|-----------------|-------------------|
| 1 | Affiche le dossier actuel | PowerShell (le langage de Windows) | "Dans quel dossier je suis ?" |
| 2 | Affiche le dossier actuel | Bash (le langage de Linux) | Meme question, mais dans une autre langue |
| 3 | Affiche les variables d'environnement | Bash | Le robot lit sa carte d'identite |

**Les variables d'environnement de l'etape 3, c'est quoi ?**

Les variables d'environnement, c'est comme la **carte d'identite** du robot. Elles contiennent des informations sur lui :

| Variable | Ca veut dire quoi | Exemple |
|----------|------------------|---------|
| `HOME` | Ou est la maison du robot | `/home/runner` |
| `GITHUB_WORKFLOW` | Le nom du robot | "Multiple shells commands" |
| `GITHUB_ACTION` | Le nom de l'etape en cours | "run2" |
| `GITHUB_ACTIONS` | Est-ce qu'on est dans GitHub Actions ? | "true" (oui !) |
| `GITHUB_ACTOR` | Qui a declenche le robot ? | "Hiro-Mati" (toi !) |
| `GITHUB_REPOSITORY` | Quel est le projet ? | "Solace-moon/Projet-Git-GitHub-by-Hiro" |
| `GITHUB_EVENT_NAME` | Qu'est-ce qui a reveille le robot ? | "push" |
| `GITHUB_WORKSPACE` | Ou est-ce que le robot travaille ? | "/home/runner/work/..." |

---

## Les mots compliques expliques simplement

| Mot | Explication simple |
|-----|-------------------|
| **Git** | Un outil qui garde l'historique de ton code, comme un album photo de toutes les versions |
| **GitHub** | Un site web ou tu mets ton code pour le partager avec les autres |
| **Repository (repo)** | Un dossier de projet sur GitHub |
| **Push** | Envoyer ton code de ton ordinateur vers GitHub |
| **Pull Request** | Demander poliment d'ajouter ton code dans le projet de quelqu'un |
| **Branche (branch)** | Une copie du projet ou tu peux faire des changements sans casser l'original |
| **Main** | La branche principale, la version "officielle" du projet |
| **Workflow** | Un robot automatique qui execute des taches |
| **Job** | Une mission donnee au robot |
| **Step** | Une etape dans la mission |
| **Shell** | Le langage que le robot utilise pour parler a l'ordinateur (Bash, PowerShell, Python...) |
| **Matrix** | Faire la meme chose sur plusieurs ordinateurs differents en meme temps |
| **YAML (.yml)** | Le langage utilise pour ecrire les instructions du robot |
| **CI/CD** | Integration Continue / Deploiement Continu : faire tourner des tests et deployer automatiquement |
| **Trigger** | L'evenement qui reveille le robot (comme une sonnette) |
| **Commit** | Sauvegarder une version de ton code avec un petit message |
| **Remote** | Le lien vers le projet sur GitHub (l'adresse du projet en ligne) |
| **Secret** | Une information cachee stockee dans GitHub (comme un mot de passe) |

---

## Comment ca marche en vrai ?

Voici ce qui se passe quand tu fais un `git push` :

```
Toi (sur ton PC)                     GitHub (sur internet)
      |                                      |
      |  -- git push ----------------------> |
      |                                      |
      |                              Le robot se reveille !
      |                              Il lit le fichier .yml
      |                              Il execute les etapes
      |                                      |
      |                              Etape 1 : "Hello world" --> OK
      |                              Etape 2 : python, fichier, ls --> OK
      |                                      |
      |  <-- Resultat : Tout est vert ! ---- |
      |                                      |
```

- **Vert** = Tout s'est bien passe
- **Rouge** = Il y a eu une erreur quelque part

---

## Comment voir les resultats ?

1. Va sur le repo GitHub : https://github.com/Solace-moon/Projet-Git-GitHub-by-Hiro
2. Clique sur l'onglet **"Actions"** (en haut)
3. Tu verras la liste des executions avec des ronds verts ou rouges
4. Clique sur une execution pour voir les details de chaque etape

---

## Le mode debug (pour les curieux)

Si tu veux voir ENCORE PLUS de details sur ce que fait le robot, tu peux activer le mode debug :

1. Va dans **Settings** (Parametres) du repo
2. Clique sur **Secrets and variables** > **Actions**
3. Ajoute ces 2 secrets :

| Nom | Valeur | Ca fait quoi |
|-----|--------|-------------|
| `ACTIONS_RUNNER_DEBUG` | `true` | Montre les details de l'ordinateur du robot |
| `ACTIONS_STEP_DEBUG` | `true` | Montre les details de chaque etape |

C'est comme mettre des lunettes de detective pour voir tous les petits details !

---

## Resume en une image mentale

```
TON CODE --> tu fais PUSH --> GITHUB recoit le code
                                    |
                                    v
                          Le ROBOT (workflow) se reveille
                                    |
                          Il lit ses INSTRUCTIONS (.yml)
                                    |
                     Il execute les MISSIONS (jobs)
                     sur des ORDINATEURS dans le cloud
                                    |
                          Chaque mission a des ETAPES (steps)
                                    |
                              RESULTAT :
                          Vert = tout va bien !
                          Rouge = il y a un probleme
```

---

**Bravo ! Tu sais maintenant comment fonctionne GitHub Actions !**
Tu as appris a creer des robots qui travaillent automatiquement pour toi dans le cloud.
