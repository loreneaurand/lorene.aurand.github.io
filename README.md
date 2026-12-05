# Site de Lorène Aurand – psychologue du travail

Site statique (HTML, CSS, JavaScript léger) : aucun abonnement, aucun cookie, aucun outil de suivi.
Pour le mettre en ligne, suivez le fichier **GUIDE-MISE-EN-LIGNE.html** (fourni à part).

## Ce qu'il y a dans le dossier

- `index.html` : accueil
- `a-propos.html`, `accompagnements.html` (tarifs inclus), `bilan-de-competences.html`, `faq.html`, `contact.html`
- `mentions-legales.html`, `confidentialite.html`
- `js/config.js` : **le seul fichier à compléter** (e-mail, RPPS, SIRET, adresse professionnelle, TVA)
- `css/style.css` : l'apparence (couleurs et polices en haut du fichier)
- `images/` : votre photo et l'icône du site
- `sitemap.xml` et `robots.txt` : pour Google (voir « Adresse du site » ci-dessous)

## À compléter avant la mise en ligne

1. Ouvrez `js/config.js` et remplissez les valeurs entre guillemets. Tant qu'une valeur est vide, le site affiche « [à compléter] ».
2. Une fois que vous connaissez l'adresse du site (`https://VOTRE-IDENTIFIANT.github.io/`), remplacez `VOTRE-IDENTIFIANT` dans `sitemap.xml` et `robots.txt` (8 occurrences dans le premier, 1 dans le second).

## Modifier les textes

- Ouvrez le fichier de la page (par exemple `faq.html`) et modifiez uniquement le texte qui se trouve **entre** les balises (`<p>…</p>`, `<h2>…</h2>`, `<li>…</li>`). Ne touchez pas aux signes `<` `>`.
- **Tarifs** : dans `accompagnements.html`, repérez la section « Tarifs » ; chaque ligne `<tr>` est une prestation, avec la durée puis le tarif.
- **Lien de rendez-vous** : il se trouve dans chaque page. S'il change, utilisez la fonction « rechercher et remplacer » de votre éditeur sur `https://rdv.deiz.fr/lorene-aurand-psychologue-du-travail`.

## Points à vérifier avec soin (je ne les ai pas inventés)

- Mentions légales : statut, SIRET, adresse professionnelle et mention de TVA à confirmer selon votre situation réelle.
- Mention « Université de Lille » dans la page À propos : à confirmer, et à compléter par l'année si vous le souhaitez.
- Politique de confidentialité : texte de base cohérent avec un site sans formulaire ni cookies ; à relire.
- Bilan de compétences : aucun contenu détaillé n'est publié ; à compléter avec Studio Recrutement.
- Mineurs : les modalités (accord des parents) ne sont pas indiquées ; à définir.
- Annulation et paiement : aucune règle n'est publiée ; à définir si vous en avez.
