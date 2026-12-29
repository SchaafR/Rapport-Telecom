
## Organisation des fichiers

```text
main.tex                       Point d'entrée : métadonnées et assemblage
rapportECL.cls                 Mise en page et commandes du modèle
sections/
  introduction.tex            Introduction
  chaine_tx_rx.tex             Chaîne TX/RX : BPSK, QPSK et 16-QAM
  perturbateurs.tex            Effets des perturbations
  amplificateur.tex            Modélisation et linéarisation (à rédiger)
Captures/                     Figures de simulation utilisées dans le rapport
BPSK/                         Figures complémentaires BPSK
QPSK/                         Figures complémentaires QPSK
logos/                        Logos et illustrations du modèle
.gitignore                    Exclusions des fichiers générés et locaux
```

Rédiger dans le fichier de la section concernée. `main.tex` charge les sections avec `\input{sections/nom}` et reste le document à compiler. Les chemins des figures sont relatifs à la racine du projet, par exemple `Captures/bpsk.png`, même depuis un fichier de `sections/`.

Pour ajouter une conclusion, créer `sections/conclusion.tex` avec `\section{Conclusion}`, puis ajouter `\input{sections/conclusion}` avant `\end{document}` dans `main.tex`.

## Compiler le rapport

### Prérequis

- Une distribution LaTeX avec pdfLaTeX, par exemple TeX Live, MacTeX ou MiKTeX.
- Les packages chargés dans `rapportECL.cls` et `main.tex`, dont le support du français pour `babel`, `placeins`, `mathtools`, `siunitx`, `caption`, `subcaption`, `wallpaper`, `nomencl` et `lipsum`. Une installation minimale peut nécessiter l'ajout de packages.
- Git pour partager les modifications.

Depuis la racine du projet, lancer deux compilations pour mettre à jour la table des matières et les références :

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Le résultat est `main.pdf`. Si LaTeX demande une nouvelle compilation, relancer la commande.

Si `latexmk` est installé, il peut gérer les passages nécessaires :

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Dans un éditeur LaTeX, sélectionner `main.tex` comme document principal et pdfLaTeX comme moteur. Les fichiers de `sections/` ne se compilent pas seuls.

Les sources `.tex`, la classe `.cls`, les images et les figures PDF doivent être versionnées. Le `.gitignore` exclut le PDF compilé `main.pdf` et les fichiers temporaires ; il conserve les PDF des dossiers de figures.

## Mettre le projet sur GitHub pour la première fois

Cette étape est réalisée une seule fois par la personne qui crée le dépôt.


Inviter les autres membres comme collaborateurs dans les paramètres du dépôt GitHub.

Les autres membres acceptent l'invitation, puis récupèrent le projet avec l'URL réelle :

```bash
git clone https://github.com/TON-COMPTE/rapport-telecom.git
cd rapport-telecom
```

## Travailler à plusieurs

`main` contient la version relue du rapport. Chaque modification se prépare sur une branche dédiée, par exemple `redaction/introduction`, `redaction/amplificateur` ou `correction/legendes`.

### 1. Commencer une modification

Terminer et enregistrer le travail en cours avant de changer de branche. Depuis un répertoire de travail sans modifications en attente :

```bash
git switch main
git pull --ff-only
git switch -c redaction/introduction
```

Choisir un nom de branche adapté à la tâche et encore disponible.

### 2. Rédiger, compiler et enregistrer

Modifier sa section, puis compiler `main.tex`. Examiner les différences et sélectionner les fichiers concernés :

```bash
git diff
git add sections/introduction.tex
git commit -m "Rédige l'introduction"
git push -u origin redaction/introduction
```

Adapter le chemin au travail effectué et ajouter explicitement les nouvelles figures si nécessaire. Pour les commits suivants sur cette branche, un simple `git push` suffit après le commit.

### 3. Faire relire et intégrer

Sur GitHub, ouvrir une **pull request** de la branche de travail vers `main`. Décrire les changements, demander la relecture d'un autre membre et vérifier la compilation avant la fusion. Après fusion, chacun met à jour sa copie de `main` avant de créer sa prochaine branche.

### Si deux modifications entrent en conflit

Après avoir enregistré le travail local sur sa branche :

```bash
git fetch origin
git merge origin/main
```

Si Git signale des conflits, ouvrir les fichiers indiqués par `git status`, combiner les passages avec l'autre auteur et retirer les marqueurs `<<<<<<<`, `=======` et `>>>>>>>`. Compiler, puis enregistrer les fichiers résolus avec `git add chemin/du/fichier.tex`, terminer la fusion avec `git commit` et envoyer avec `git push`.
