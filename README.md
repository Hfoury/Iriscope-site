# Site IriScope

Site vitrine publié sur https://iriscope-app.fr/

## Pièces communes (revue du 26 décembre 2026)

- `commun.css` est chargé par toutes les pages, après leur propre style : bas de page, bouton de retour, hauteur des zones de toucher (44 au moins), grilles de pilules (`.grille`, `.grille.trois`, `.plein` pour une dernière ligne pleine). Une retouche s'y fait une fois pour tout le site.
- Le bas de page est le même partout : les huit rubriques dans l'ordre alphabétique, puis Accueil, Professionnels, Journal, Mentions légales, Contact, puis les logos Facebook et Instagram (dessinés dans la page, sans fichier à part). Seul l'accueil porte en plus la ligne « Version en cours ». Si un lien change, le changer sur toutes les pages.
- Heures comme dans l'appli : « 20h30 », « 18h ». Les durées gardent leurs espaces (« 2 h 30 de marche »).
- Guillemets et signes doubles : toujours soudés au mot par une espace insécable (`«&nbsp;mot&nbsp;»`, `mot&nbsp;:`).
- Journal : les trois dernières versions restent ouvertes, les précédentes vont dans le bloc replié de leur mois (`<details class="mois">`).
- `/maj/` : page de mise à jour de l'APK (l'appli peut y renvoyer avec `?v=1.05.75`).

## Écrans de l'appli sur l'accueil

Les images de `img/ecrans/` sont de vraies captures de l'appli (version web locale, profil d'exemple « Camille » à Vannes, sorties d'exemple). Elles se refont d'une commande avec le robot de la revue : outils `seed-vitrine.js` et `vitrine.js`, notice dans le dossier de dépôt du projet (`site/accueil-court-26-dec/LISEZ-MOI.md`). À refaire quand l'appli change d'aspect ou quand la saison des captures ne colle plus.
