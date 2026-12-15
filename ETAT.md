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
- Découvrir : Conseils (dont soulager les douleurs, bien utiliser sa protection), Remèdes de grand-mère (10), Budget, Aide (voir plus bas). Choix de l'utilisatrice (déc. 2026) : l'appli ne garde que ce qui aide pour les règles ; l'onglet Culture (lune, anecdotes, fait de la semaine, actualités) et le quiz ne sont plus affichés (code `cultureV`, `FACTS`, `quizCard`, `quiz.json`, `actualites.json` conservés mais inutilisés)
- Accueil : carte « Pour toi aujourd'hui » = un conseil selon la phase du cycle (remplace « Le saviez-vous ? »). Le bouton 🌙 du calendrier (lune optionnelle) reste
- Budget (déc. 2026) : dépenses par catégorie (serviettes, tampons, cup/culotte, antidouleurs, autre), navigation par mois, total, moyenne mensuelle et estimation annuelle. Données dans `S.bud` (liste de {id,d,c,a,n}), incluses dans la sauvegarde JSON
- Aide (déc. 2026, complétée : urgences et signes d'alerte, choc toxique, endométriose/EndoFrance, faire baisser le coût) : où trouver des protections gratuites (appli Reglà / Règles Élémentaires, universités et CROUS, associations d'aide, mairie/CCAS, hébergements) et prises en charge (culottes/coupes : 60 % moins de 26 ans, 100 % C2S, vérifié en ligne déc. 2026 mais susceptible d'évoluer). Contenu statique dans `aideV()`, à garder à jour
- Le quiz n'est plus affiché dans Culture à la demande de l'utilisatrice (code `quizCard` et `quiz.json` conservés mais inutilisés)

- Interface refondue (déc. 2026) : bloc CSS « refonte douce (v2) » en fin de <style> (police arrondie, cartes douces, boutons pastel, humeurs en grille, animation d'entrée)

- Lulu (boule) : petite boule rose avec croissant de lune doré sur une antenne (variable `crown` dans `mascot()`), pour qu'on comprenne tout de suite l'idée
- Mascottes (déc. 2026) : visage partagé `face()` refait en style kawaii (grands yeux brillants, joues rondes, bouche en ω) ; corps des mascottes « objets » (Lulu, goutte, lune, tampon, serviette, cœur) complétés par de petits bras qui bougent et des pieds sauf tampon et serviette (tableau `LM` dans `mascot()`) ; panda roux, loutre et lotus inchangés

- Première fois (déc. 2026) : objectif = qu'une jeune fille puisse se débrouiller seule avec l'appli si elle ne peut pas en parler à ses parents. Onglet « 1ères règles » (Découvrir, `debutV()` : 4 étapes « Ça vient d'arriver », questions pliables « Je veux savoir… », « Besoin d'en parler ? », « Va voir un médecin si… »), carte d'accueil « C'est ta toute première fois ? » tant qu'aucune règle n'est saisie, réponses du chat (`FIRST_T`, `HOWTO_T`, `NOPROT_T`, `STAIN_T`, `PARENTS_T`, `FEAR_T`, `SCHOOL_T`, `NORMAL_T`) et boutons rapides `QR1`. Numéros : Fil Santé Jeunes 0 800 235 236 (12-25 ans, 9 h-23 h, vérifié en ligne), 119 si danger
- Bug corrigé : la question « comment veux-tu que je t'appelle ? » du chat prenait la première phrase écrite pour un prénom. Un prénom n'est accepté que s'il ressemble à un prénom
- Écriture : plus d'écriture inclusive (« un·e médecin ») dans les textes, pour rester simple à lire

## À savoir
- Anecdotes : 14 faits sur les règles dans les cultures et le monde (catégories Célébrations / Mots / Aujourd’hui), tous vérifiés par recherche web (déc. 2026). Ancien contenu histoire/corps/lune supprimé à la demande de l'utilisatrice
- Quiz : 12 questions écrites de mémoire, réduites aux plus sûres, sources non vérifiées en ligne
- Pas de contenu médical : messages prudents, pas de contraception, pas de diagnostic
- GitHub Pages doit être activé à la main (Settings > Pages > main / root) : lien attendu https://lune626.github.io/luna/
- Les mises à jour arrivent au téléphone quand l'appli est rouverte avec du réseau

## Décisions de l'utilisatrice
- Les taches sur les mascottes (tampon, serviette) sont voulues : ne pas les retirer. Les messages écrits « je me suis tachée » / « je perds des pétales » ont été retirés (trop)
- Anecdotes : seulement des faits sur les règles dans les cultures du monde, pas d'histoire/lune/corps
- Interface : douce, propre, mignonne

## Prochaines idées
- Activer GitHub Pages à la main (voir plus haut) : pas confirmé fait
- Aide : ajouter des adresses/liens locaux selon la ville de l'utilisatrice ; re-vérifier les règles de remboursement de temps en temps
- Budget : idée : budget mensuel cible, lien avec les jours de règles
- Rappels (notifications) : nécessite Capacitor
- Code de verrouillage, autres animaux, accessoires pour les mascottes
