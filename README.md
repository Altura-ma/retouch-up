# Retouch'App

Sauvegarde technique et base de reconstruction de l'application Retouch'App.
Le dépôt contient le build web public récupéré, les principaux modules compilés
et les ressources graphiques accessibles. Il est préparé pour un hébergement
statique sur Hostinger.

## État du projet

| Élément | État |
| --- | --- |
| Interface publique | Récupérée |
| Espace administration | Récupéré |
| Espace collaborateur | Récupéré |
| Espace client | Récupéré |
| Routes et formulaires | Récupérés |
| Favicon, icônes et image sociale | Récupérés |
| Backend Supabase original | Accessible uniquement via l'API publique |
| Code source Lovable original | Non disponible |
| Secrets et fonctions privées | À reconstruire |

## Contenu du dépôt

- `dist/` : build statique prêt à publier ;
- `dist/assets/` : JavaScript, CSS et modules chargés par l'application ;
- `dist/favicon.png` : favicon récupéré ;
- `dist/apple-touch-icon.png` : icône Apple ;
- `dist/icon-192.png` et `dist/icon-512.png` : icônes PWA ;
- `dist/og-image.png` : image de partage social ;
- `extracted/public-build/` : sélection des modules principaux utilisée pour
  l'analyse et la reconstruction.

## Fonctionnalités observées

### Administration

- gestion des chantiers et de leur progression ;
- audits, brouillons, validations et rejets ;
- comptes artisans, administrateurs et clients ;
- pointage et suivi des heures ;
- calcul et export du matériel ;
- messagerie et support ;
- création, modification et affectation des audits.

### Collaborateur

- chantiers à venir, en cours et terminés ;
- création et modification d'audits ;
- affectation des interventions ;
- photos avant/après, remarques et validation ;
- pointage du temps et messages de chantier.

### Client

- création d'un brief ;
- zones, supports, catégories et notes ;
- sauvegarde et envoi à Retouch'Up ;
- suivi des demandes.

## Déploiement sur Hostinger

### Méthode simple

1. Télécharger le dépôt ou le dossier `dist/`.
2. Ouvrir le gestionnaire de fichiers Hostinger.
3. Ouvrir `public_html`.
4. Envoyer **le contenu de `dist/`**, et non le dossier lui-même.
5. Vérifier que `.htaccess` est présent dans `public_html`.
6. Ouvrir le domaine et tester les routes `/admin`, `/artisan` et `/client`.

Le fichier `dist/.htaccess` renvoie les routes de l'application vers
`index.html`, ce qui permet le fonctionnement de React Router sur Hostinger.

## Backend à reconstruire

Le build utilise encore le projet Supabase historique. L'analyse du code a
permis d'identifier notamment :

- 15 tables métier ;
- les rôles `admin`, `artisan` et `client` ;
- le stockage `report-photos` ;
- la fonction RPC `list_admin_referents` ;
- 16 fonctions serveur pour les notifications, PDF, photos, rappels,
  inscriptions et Google Sheets.

Pour rendre la copie indépendante, il faudra créer un nouveau projet Supabase,
reconstruire les migrations SQL, les règles RLS, le stockage et les fonctions,
puis remplacer l'URL et la clé publique Supabase dans le frontend.

## Intégration matériel

Le module Matériel s'appuie sur cette feuille :
[Listing matériel Retouch'App](https://docs.google.com/spreadsheets/d/14ox0Rq3hOYWAQq_gsSx9URWtZVH3_4qD1dytgbGv6RQ/edit).

Les droits Google et les identifiants privés ne sont pas stockés dans ce dépôt.

## Limites de la récupération

Ce dépôt contient le JavaScript compilé et minifié envoyé publiquement au
navigateur. Il ne contient pas le projet source Lovable original, les mots de
passe, les secrets Supabase, le code privé des fonctions serveur ou les règles
RLS exactes. Le build permet une remise en ligne rapide, mais une reconstruction
en code source reste recommandée pour la maintenance à long terme.

