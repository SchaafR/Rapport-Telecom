# Rapport du projet de télécommunications

Rapport LaTeX de Léo Dupuy, Benoit Lavieville et Rémy Schaaf, sous la direction de Siqi Wang, à Polytech Sorbonne.

Le rapport présente une chaîne de transmission TX/RX, l'effet des perturbations et la modélisation et la linéarisation d'un amplificateur.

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

1. Créer un dépôt GitHub privé et vide, sans README, `.gitignore` ni licence générés sur GitHub.
2. Configurer son identité Git si nécessaire et s'authentifier auprès de GitHub pour les opérations en ligne de commande. Pour HTTPS, utiliser un gestionnaire d'identifiants ou un jeton d'accès, pas le mot de passe du compte.
3. Depuis la racine du projet, exécuter les commandes suivantes en remplaçant `TON-COMPTE` et `rapport-telecom` par les valeurs du dépôt créé :

```bash
git init -b main
git add .
git status
git commit -m "Initialise le rapport LaTeX"
git remote add origin https://github.com/TON-COMPTE/rapport-telecom.git
git push -u origin main
```

Vérifier la liste affichée par `git status` avant le commit. Si Git demande une identité, la configurer pour ce dépôt, puis relancer le commit :

```bash
git config user.name "Prénom Nom"
git config user.email "adresse-associee-a-github@example.com"
```

4. Inviter les autres membres comme collaborateurs dans les paramètres du dépôt GitHub.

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

### Conventions d'équipe

- Se répartir les sections avant de commencer ; annoncer les changements dans `main.tex` ou `rapportECL.cls`.
- Faire des commits courts, avec un message décrivant le changement.
- Éviter les reformattages globaux pendant que d'autres membres rédigent.
- Utiliser des noms simples pour les nouveaux fichiers et des labels LaTeX uniques.
- Conserver la casse exacte des noms de fichiers dans les chemins des figures.
- Compiler avant de demander une relecture et après avoir résolu un conflit.
- Partager les sources et les figures via Git ; générer `main.pdf` localement.

## Documentation

- [Importer un projet local sur GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
- [Travailler avec les branches et les pull requests](https://docs.github.com/en/get-started/using-github/github-flow)
