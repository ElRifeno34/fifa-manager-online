# Règles d’architecture du projet

## Produit et périmètre

- La vision actuellement validée dans `docs/GAME_DESIGN.md` est un jeu de gestion de football : le joueur prépare son équipe, puis suit une simulation de match. Ce n’est pas un jeu où il dirige directement un footballeur avec un joystick.
- Le moteur de simulation de match existant (`packages/engine`) et les données existantes de carrière (`packages/data`, `packages/career`) sont conservés comme base officielle du produit. Ne pas les remplacer, réécrire ni migrer pour une hypothétique boucle d’action. Toute expérimentation de gameplay direct doit vivre dans un module distinct et réutiliser les données carrière via des adaptateurs explicites, sans changer le comportement de la carrière.
- Toute proposition de pivot vers un jeu d’action mobile doit être documentée et approuvée avant de modifier le moteur, les commandes ou les écrans.
- Ne pas ajouter de serveur, réseau, compte, matchmaking ou synchronisation en ligne sans demande explicite. Les interfaces futures restent des contrats, sans implémentation réseau.
- Les livrables de conception ne sont pas une autorisation d’implémenter le jeu. Attendre l’approbation écrite des décisions ouvertes dans `docs/architecture-review/08-open-decisions.md` avant d’écrire du code de jeu.

## Frontières des packages

- `packages/engine` contient les règles et simulations pures. Il ne dépend pas de React, du DOM, de Capacitor, de l’horloge système, du stockage ou du réseau.
- `packages/career` contient les transitions d’état de carrière et dépend du moteur et des données par contrats TypeScript. Il ne réalise pas directement d’entrées-sorties.
- `packages/data` définit, valide et prépare les packs. Il ne contient pas de règles de match ni de composants d’interface.
- `apps/web` présente l’état et transmet les choix de l’utilisateur. Il ne duplique pas les règles métier.
- Les composants de présentation ne doivent pas devenir une seconde source de vérité pour la carrière ou les résultats.

## Reproductibilité et données

- Le hasard du moteur passe par un générateur déterministe explicitement seedé ; ne pas utiliser `Math.random()` dans les règles.
- Toute nouvelle règle doit avoir des tests de cas limites et de reproductibilité avant d’être reliée à l’interface.
- Les dates de carrière utilisent des chaînes de date explicites et des calculs UTC ; une simulation ne dépend pas de l’horloge locale.
- Les nouvelles équipes, joueurs, maillots, logos et médias de gameplay doivent être fictifs tant que les licences des données réelles ne sont pas établies. Les packs réels existants restent des données locales de développement, non une autorisation de publication.

## Persistance et plateforme

- Le noyau de jeu produit/consomme des états sérialisables ; les adaptateurs de stockage sont à l’extérieur du noyau.
- Ne pas confondre les fonctions JSON `saveCareer` / `loadCareer` avec une sauvegarde persistante : aucun adaptateur mobile ou navigateur n’est actuellement branché à ces fonctions.
- Garder l’interface mobile paysage accessible, avec zones tactiles d’au moins 44 px, zones sûres et respect de `prefers-reduced-motion`.
- N’ajouter ni framework de dependency injection, ni ECS complet, ni bus global sans besoin mesuré et décision documentée.

## Méthode

- Lire `docs/GAME_DESIGN.md`, `docs/ARCHITECTURE.md` et les documents de `docs/architecture-review/` avant une modification structurante.
- Préserver le comportement existant lors d’une transition ; un jalon doit laisser l’application compilable et testable.
- Documenter toute décision qui change le genre, les données, la persistance, la simulation ou le périmètre mobile.