# Nuretscash — version 2 (prototype PWA)

## Contenu livré
- Application responsive (mobile + ordinateur)
- Installation PWA et cache hors ligne
- Recherche, catégories, favoris
- Suggestions locales
- Espace d'administration de démonstration : ajout/suppression d'offres
- Suivi local des clics sur liens personnalisés
- Saisie manuelle des commissions confirmées
- Export CSV
- Liste des informations légales à compléter

## Déploiement gratuit sur GitHub Pages
1. Crée un compte sur GitHub et un dépôt public `nuretscash`.
2. Téléverse tous les fichiers de ce dossier à la racine.
3. Va dans Settings > Pages.
4. Dans Build and deployment, choisis Deploy from a branch, branche `main`, dossier `/ (root)`, puis Save.
5. Attends la publication et ouvre l'URL affichée dans GitHub Pages.
6. Teste sur ton téléphone : Android/Chrome > menu > Installer l'application ; iPhone/Safari > Partager > Sur l'écran d'accueil.

Le dépôt public signifie que les fichiers du site sont publics. Ne place aucun secret, mot de passe, clé API ou donnée personnelle dans ce dépôt.

## Ce qui n'est PAS encore opérationnel
- Pas de comptes utilisateurs ni de base de données distante.
- L'administration et les données sont locales au navigateur. Elle n'est pas sécurisée. Ne publie pas cette interface admin telle quelle pour gérer une vraie activité.
- Les clics locaux ne sont pas un système de tracking d'affiliation reconnu par un partenaire.
- Les commissions sont saisies manuellement après confirmation dans le tableau de bord du réseau partenaire.
- Cinq liens Amazon fournis par le propriétaire sont intégrés aux cartes de bons plans. Les titres sont provisoires et doivent être remplacés par les vrais noms des produits avant une promotion publique.
- Les clics affichés sont comptés localement dans le navigateur ; ce n'est pas un relevé officiel Amazon.
- L'app ne génère pas automatiquement de revenus et ne garantit aucune commission.

## Pour passer en production
Il faudra choisir un backend (ex. Supabase avec offre gratuite selon limites), mettre en place authentification et rôles côté serveur, base de données, journalisation conforme, protection anti-abus, sauvegardes, gestion des consentements et politique de confidentialité. Il faudra aussi créer tes comptes partenaires, obtenir leur approbation et utiliser uniquement leurs liens et règles officielles.

## Partenaires : démarche à effectuer
1. Choisir les secteurs réellement utiles aux utilisateurs (comparateurs, seconde main, services du quotidien).
2. Candidater aux programmes d'affiliation adaptés à la France.
3. Lire les règles de promotion, de cookies, de trafic autorisé et de paiement.
4. Ajouter chaque offre seulement après acceptation, avec le lien de tracking officiel et une mention visible de l'affiliation.
5. Contrôler les conversions et commissions dans le tableau de bord du partenaire.

## Légal — France
Avant d'ouvrir au public, faire compléter/vérifier les mentions légales (éditeur, forme juridique le cas échéant, adresse, contact, hébergeur), les conditions d'utilisation, la politique de confidentialité et la gestion des cookies/traceurs. Les obligations exactes dépendent du fonctionnement et des données collectées. Faire valider les textes par un professionnel si nécessaire. Ne pas publier les champs entre crochets.

## Liens Amazon intégrés
Les cinq liens affiliés fournis sont présents dans `index.html`. Les cartes utilisent provisoirement les intitulés Produit Amazon recommandé 1 à 5 car les noms exacts n'ont pas été confirmés. Remplace ces titres et descriptions par des informations exactes correspondant aux fiches produits. La mention Partenaire Amazon est affichée dans la page. Vérifie que le compte et les liens sont autorisés pour la boutique Amazon.fr et respecte les règles de présentation et de divulgation d'Amazon avant diffusion.
