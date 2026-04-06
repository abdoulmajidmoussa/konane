# 🏝️ KONANE — Hawaiian Checkers en C

> Implémentation du jeu de plateau hawaïen KONANE avec IA simple et IA avancée (Minimax + Alpha-Beta Pruning)

**Réalisé par :** Nikiema Nomwende Bienvenu Lionel · Mouhriz Yehya · Moussa Boubacar Abdoul Majid  
**Encadrante :** Mme. Cherrabi  
**École :** École Hassania des Travaux Publics — Département MIG, Computer Science  
**Année universitaire :** 2025–2026

---

## 🎯 Objectifs du projet

- Implémenter un jeu de stratégie complet en langage C avec interface console
- Maîtriser la programmation modulaire (découpage en fichiers `.h` / `.c`)
- Concevoir une IA simple basée sur un choix aléatoire parmi les coups légaux
- Implémenter une IA avancée via l'algorithme **Minimax avec élagage Alpha-Beta**
- Concevoir des fonctions heuristiques pour évaluer les positions de jeu

---

## 🎮 Présentation du jeu

**KONANE** est un jeu de stratégie hawaïen traditionnel, souvent surnommé *Hawaiian Checkers*. Il se joue sur un plateau 7×7 rempli de pierres noires (`B`) et blanches (`W`) disposées en damier.

### Règles en bref

1. Le joueur **Noir** retire une pierre du centre ou d'un coin. Le joueur **Blanc** retire ensuite une pierre adjacente.
2. À chaque tour, un joueur déplace une de ses pierres en **sautant orthogonalement** (haut, bas, gauche, droite) par-dessus une pièce adverse vers une case vide — la pièce sautée est capturée.
3. Les **sauts multiples** sont obligatoires si une autre capture est possible dans la même direction.
4. Le joueur qui **ne peut plus jouer perd** la partie.

---

## 📁 Structure du projet

```
Konane/
├── main.c          # Point d'entrée — navigation via switch/case
├── menu.c          # Affichage du menu, règles, gestion de saisie, pause
├── menu.h          # Déclarations des variables globales et fonctions menu
├── jeu.c           # Logique du jeu : plateau, coups, captures, IA
├── jeu.h           # Déclarations des fonctions de jeu
└── Rapport.pdf     # Rapport complet du projet
```

---

## 🕹️ Modes de jeu

| Mode | Description |
|---|---|
| **Joueur vs Joueur** | Deux joueurs humains s'affrontent en local |
| **Joueur vs Machine (simple)** | L'IA choisit aléatoirement parmi les coups légaux |
| **Joueur vs Machine (avancée)** | L'IA utilise Minimax + Alpha-Beta Pruning avec évaluation heuristique |

---

## 🤖 Intelligence Artificielle

### IA Simple
Génère tous les coups légaux disponibles et en choisit un **aléatoirement**. Rapide, mais non stratégique.

### IA Avancée — Minimax avec Alpha-Beta Pruning
L'IA avancée repose sur les fonctions suivantes :

| Fonction | Rôle |
|---|---|
| `copier_plateau()` | Isole les états de jeu pour simuler sans modifier le plateau réel |
| `generer_et_compter()` | Énumère et compte tous les mouvements possibles |
| `evaluer_position()` | Évalue heuristiquement une position selon la **mobilité** |
| `appliquer_coup()` | Simule un coup avec gestion des chaînes de captures |
| `minimax_ab()` | Recherche Minimax avec élagage Alpha-Beta |
| `jouer_coup_ia()` | Orchestre la décision finale de l'IA |

---

## ⚙️ Compilation et exécution

### Prérequis

- Compilateur C : `gcc`
- Terminal supportant les **codes ANSI** (couleurs) — Linux/macOS natif, Windows : activer via Windows Terminal ou WSL

### Compiler

```bash
gcc main.c menu.c jeu.c -o konane
./konane
```

> ⚠️ Le projet utilise `system("cls")` (Windows). Sur Linux/macOS, remplacer par `system("clear")` dans `menu.c` et `jeu.c`.

---

## 🖥️ Exemple d'affichage

```
    __ __      ____       _   __     ___         _   __     ______
   / //_/     / __ \     / | / /    /   |       / | / /    / ____/
  / ,<       / / / /    /  |/ /    / /| |      /  |/ /    / __/
 / /| |     / /_/ /    / /|  /    / ___ |     / /|  /    / /___
/_/ |_|     \____/    /_/ |_/    /_/  |_|    /_/ |_/    /_____/

            >>> 1- Jouez au jeu
            >>> 2- Les regles du jeu
            >>> 3- Sortir du jeu
```

```
         1    2    3    4    5    6    7

   1   [ B ][ W ][ B ][ W ][ B ][ W ][ B ]
   2   [ W ][ B ][ W ][ B ][ W ][ B ][ W ]
   3   [ B ][ W ][ B ][ W ][ B ][ W ][ B ]
   4   [ W ][   ][ W ][ B ][ W ][ B ][ W ]
   ...
```

---

## 🛠️ Technologies

- **Langage :** C (C99/C11)
- **Paradigme :** Programmation modulaire, récursivité, IA adversariale
- **Algorithme IA :** Minimax avec Alpha-Beta Pruning + heuristique de mobilité
- **Interface :** Console avec codes ANSI (couleurs, effacement de lignes)
- **IDE :** Code::Blocks (fichier `.cbp` inclus)

---

## 📖 Rapport

Le fichier `Rapport.pdf` contient :

- Présentation historique et culturelle du jeu KONANE
- Modélisation du plateau et analyse des structures de données
- Architecture modulaire du code (tableau des fonctions par catégorie)
- Détail de l'implémentation de l'IA simple et avancée
- Scénarios de tests et validation du comportement

---

## 📄 Licence

Projet académique — École Hassania des Travaux Publics, 2025–2026. Toute réutilisation doit mentionner les auteurs.
