# Retouch'App

Copie technique du build web public de Retouch'App, préparée pour un hébergement
statique sur Hostinger.

## Déploiement Hostinger

Téléverser **le contenu du dossier `dist/`** dans le dossier public du domaine
(généralement `public_html/`). Le fichier `dist/.htaccess` redirige les routes
de l'application vers `index.html`, ce qui est nécessaire pour les URLs telles
que `/admin/chantiers` ou `/artisan/home`.

## Structure

- `dist/` : build statique prêt à être publié ;
- `dist/assets/` : bundles JavaScript et feuille de styles publics ;
- `extracted/public-build/` : sélection des principaux modules récupérés pour
  l'analyse et la reconstruction.

## Intégration Matériel

Le module « Matériel » s'appuie sur cette feuille Google Sheets :
[Listing matériel Retouch'App](https://docs.google.com/spreadsheets/d/14ox0Rq3hOYWAQq_gsSx9URWtZVH3_4qD1dytgbGv6RQ/edit).

Conserver ce lien lors de la reconstruction. L'accès à la feuille dépend des
autorisations Google du compte connecté ; aucune donnée de la feuille ni aucun
identifiant Google n'est stocké dans ce dépôt.

## Important

Il s'agit du JavaScript compilé/minifié livré publiquement par l'application,
pas du projet source Lovable original. Le build utilise encore le backend
Supabase configuré par l'application d'origine. Une reconstruction maintenable
devra ensuite remplacer progressivement ces bundles par du code source, des
migrations de base de données et des variables d'environnement maîtrisées.

