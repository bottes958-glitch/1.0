# Spinova — package prototype v1.0

Application web progressive (PWA) de suivi d'une roulette européenne (0–36).

## Inclus dans cette version
- Saisie des numéros 0 à 36 ; couleur calculée automatiquement.
- Historique local, annulation du dernier tirage, suppression d'un tirage, export CSV.
- Probabilités théoriques de la roulette européenne : rouge 18/37, noir 18/37, zéro 1/37.
- Fréquences observées sur les 50 derniers tirages, comparaison des fenêtres 10/50/50 précédents.
- Classement des numéros fréquents et moins fréquents.
- Analyse des transitions après des séries de 1 à 5 couleurs identiques, calculée sur l'historique saisi. Les séries sont comptées par longueur exacte.
- Solde de départ personnalisable en jetons virtuels.
- Suivi de mises : rouge/noir (paiement net 1:1), zéro ou numéro exact (35:1), solde, total misé et bilan net.
- Interface traduite en français, anglais, espagnol, allemand, italien, portugais, néerlandais, polonais, russe et turc.
- Mise en page responsive et service worker pour fonctionnement PWA/hors ligne après première visite.

## Installation / publication web
Déployer le contenu de ce dossier à la racine d'un hébergement HTTPS (par exemple GitHub Pages). Ne pas envoyer le ZIP tel quel sur GitHub : extraire son contenu et téléverser `index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`, `README.md` et le dossier `icons`.

## Limites importantes
Cette version reste un prototype autonome côté navigateur. Les données sont enregistrées localement dans le navigateur et ne se synchronisent pas entre appareils. Les comptes e-mail/Google/Apple, backend cloud, publicités, achat intégré et application native iOS/App Store ne sont pas implémentés. Ils demandent des services externes, des identifiants et une configuration spécifique ; ne pas les présenter comme actifs.

Le suivi de mises utilise des jetons virtuels sans valeur monétaire réelle. Les mises ne sont pas liées automatiquement aux résultats saisis dans l'historique : le résultat gagnant est renseigné dans le formulaire de session.

Les statistiques historiques sont descriptives. Sur une roulette équilibrée, les tirages sont indépendants : la probabilité théorique reste 18/37 pour rouge, 18/37 pour noir et 1/37 pour zéro, quel que soit l'historique. Les fréquences observées ne prédisent pas le prochain résultat.
