# Luna – état du projet (à reprendre)

Dépôt : Lune626/luna, branche `main`. Application web installable (PWA), un seul fichier `index.html`, hors ligne, données dans le navigateur (localStorage clé `luna-v1`).

## Fichiers
- `index.html` : toute l'application (HTML, CSS, JS)
- `quiz.json` : 12 questions du quiz (format : id, c, q, r, w[2], e). Chargé au démarrage et mis en cache (`luna-quiz`)
- `actualites.json` : brèves d'actualité, vide pour l'instant (format : d, t, x, s, u). Cache `luna-news`
- `sw.js` : service worker (réseau d'abord, cache hors ligne), `manifest.webmanifest`, icônes
- Copie locale pour Capacitor : /home/user/luna-mobile/www (peut disparaître avec la session)

## Fonctions faites
- Suivi : règles, flux, symptômes, humeur, notes ; sélection multiple de jours (plage, marquer, retirer, noter)
- Prévisions : cycle moyen, ovulation, fenêtre fertile, retard (calcul exact), phases folliculaire / lutéale
- Calendrier : légende, stats du mois, balayage, mascotte, lune optionnelle (bouton 🌙)
- Mascottes (Réglages) : Lulu, goutte, lune, tampon, serviette, lotus, cœur, panda roux, loutre ; nom au choix ; actions animées selon la phase (règles, folliculaire, ovulation, lutéale, retard) ; bouillotte tricotée, tisane
- Retard : contexte facultatif (active / grossesse / non concernée), test affiché seulement si activé et retard ≥ 5 jours, message masquable
- Sauvegarde / import JSON (Réglages > Mes données) : partage natif sur mobile, sinon téléchargement ; import validé + confirmation, remplace les données
- Chat avec Lulu (réponses par mots-clés, pas d'IA)
- Barre du bas flottante, mascotte au centre
- Découvrir : Conseils, Remèdes de grand-mère (10), Culture (quiz hebdo, lune du jour, règles et lune, 53 anecdotes, fait de la semaine, actualités)

## À savoir
- Anecdotes (53) et quiz écrits de mémoire, non vérifiés avec des sources : le quiz a été réduit aux 12 plus sûres ; anecdotes vérifiées par recherche web (déc. 2026) : brevet Haas, Kotex, Kenya, Écosse, Nepal, Baret, TVA 5,5 %, 28 mai, loi Neuwirth, Maternité heureuse, ménarche corrigés/confirmés ; non vérifiés en ligne : Lune (3,8 cm/an, lune bleue), ménopause 51 ans, dates de droit de vote, Nobel, Apaches
- Pas de contenu médical : messages prudents, pas de contraception, pas de diagnostic
- GitHub Pages doit être activé à la main (Settings > Pages > main / root) : lien attendu https://lune626.github.io/luna/
- Les mises à jour arrivent au téléphone quand l'appli est rouverte avec du réseau

## Prochaines idées
- Ajouter ~4 questions par mois dans quiz.json, brèves dans actualites.json (à écrire ensemble, relues avant publication)
- Rappels (notifications) : nécessite Capacitor
- Code de verrouillage, autres animaux, accessoires pour les mascottes
