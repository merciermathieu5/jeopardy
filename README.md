# Jéopardie d'histoire — 1re secondaire (HEC)

Jeu-questionnaire façon *Jeopardy* construit à partir de la banque HEC (Histoire et éducation à la citoyenneté, premier cycle). Le plateau présente les **5 premières réalités sociales** de 1re secondaire ; plus l'opération intellectuelle est complexe, plus le montant est élevé.

Application **100 % statique** (HTML/CSS/JS, aucun serveur), prête pour **GitHub Pages**.

## Fonctionnement

- **Plateau 5 × 5** : colonnes = réalités sociales (ordre PFEQ, couleur propre à chacune), lignes = montants 100 à 500 $. Le plateau **pige une de tes vraies questions par case**. « Nouvelle partie » rebrasse la sélection (utile pour rejouer d'une classe à l'autre).
- **Équipes (1 à 5)** : chaque équipe a une cagnotte. Quand c'est le tour d'une équipe, la validation d'une réponse correcte ajoute le montant à **sa** cagnotte, puis le tour passe automatiquement à l'équipe suivante. L'équipe active est mise en évidence dans l'en-tête (anneau de couleur + « à son tour ») ; tu peux aussi cliquer une équipe pour lui donner le tour. Dans ⚙ Réglages : ajouter, renommer ou retirer des équipes (maximum 5). « Réinitialiser le pointage » remet toutes les cagnottes à zéro.
- **Une case ouvre la question** : chrono de **80 s** (pause / recommencer, ajustable dans ⚙ Réglages), bouton « Consulter les documents » (textes et images du dossier documentaire), et la zone de réponse adaptée au type de question (lignes, liste étiquetée, tableau à cocher, axe avant/après, mise en ordre).
- **Aucun verdict automatique** après la réponse de l'élève. Toi seul valides : *Réponse correcte* (+ montant à l'équipe active) ou *Réponse incorrecte*. Le bouton *Afficher le corrigé* reste masqué tant que tu ne l'actives pas.

## Barème complexité → montant

| Montant | Opérations intellectuelles |
|--------:|----------------------------|
| 100 $ | Situer dans l'espace · Situer dans le temps |
| 200 $ | Établir des faits · Mettre en relation des faits |
| 300 $ | Dégager des différences et des similitudes |
| 400 $ | Déterminer des changements et des continuités · Déterminer des causes et des conséquences |
| 500 $ | Établir des liens de causalité |

Le barème se modifie dans la constante `COMPLEXITE`, en haut du `<script>` de `index.html`.

## Structure

```
.
├── index.html                  Interface du jeu (source de toute la logique)
├── assets/
│   ├── data/questions.json     180 questions de 1re sec. (5 réalités) — même format que HEC
│   └── img/…                   148 images des dossiers documentaires (uniquement celles utilisées)
├── .nojekyll
└── README.md
```

`questions.json` est la **source unique**. Pour ajouter ou retirer des questions, modifie ce fichier (et ajoute les images correspondantes dans `assets/img/`).

## Mise en ligne (GitHub Pages)

1. Crée un dépôt public (ex. `jeopardie-hec`).
2. Téléverse tout le contenu de ce dossier à la racine.
3. **Settings → Pages → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`, **Save**.
4. Après 1-2 minutes : `https://<utilisateur>.github.io/jeopardie-hec/`.

Le fichier `.nojekyll` est essentiel (sinon GitHub Pages peut masquer certains fichiers).

## Notes

- Poids des images : ~89 Mo (les fichiers originaux sont conservés tels quels). Tu peux les compresser si tu veux alléger le dépôt.
- Les réalités sociales et leurs identifiants suivent ceux de `data.js` du projet HEC (`sedentarisation`, `emergence-civilisation`, `premiere-experience-democratie`, `romanisation`, `christianisation-occident`).
