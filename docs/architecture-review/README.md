# Revue technique et conception du jeu mobile

Cette revue part du code réellement présent dans le dépôt et distingue les faits de l’architecture proposée. Elle ne modifie pas le moteur ni l’application.

## Livrables

1. [Audit de l’architecture actuelle](01-audit.md) — flux, modules, faits et risques.
2. [Choix du langage](02-language-choice.md) — TypeScript, C#, Java, C et C++.
3. [Architecture cible conditionnelle](03-target-architecture.md) — diagrammes système, boucle, états, séquences et données.
4. [Transition et MVP](04-transition-and-mvp.md) — comparaison, étapes, périmètre et effort.
5. [Patterns](05-patterns.md) — justification et zones de sur-ingénierie.
6. [Sections critiques](06-critical-sections.md) — risques, approche et stratégie de test.
7. [Contrats des fonctions](07-api-contracts.md) — signatures, cas limites et tests envisagés, sans implémentation.
8. [Décisions ouvertes](08-open-decisions.md) — questions à approuver avant tout code de jeu.
9. [Maquettes mobiles](../wireframes/football-mobile-mvp.md) — écrans demandés, annotés comme proposition d’un pivot vers l’action.

## Décision produit confirmée

La carrière reste le produit principal. Le moteur de simulation existant (`packages/engine`) et les données de carrière déjà présentes (`packages/data`, `packages/career` : clubs, joueurs, effectifs et état de carrière) sont conservés comme sources de vérité. Ils ne seront ni remplacés ni réécrits. Une éventuelle expérimentation de match contrôlé directement serait un module séparé et optionnel; elle ne modifierait pas les résultats ni les sauvegardes de carrière.

## Découverte centrale

Le dépôt est aujourd’hui un **jeu de gestion de football** avec un moteur de match probabiliste, déterministe par graine et exécuté en une fois. Le brief collé décrit aussi un **jeu d’action mobile** avec contrôles directs, physique et collisions. Ces deux boucles de jeu n’ont pas le même moteur. La conception d’action est donc conditionnelle à une décision de produit ; elle ne remplace pas silencieusement `docs/GAME_DESIGN.md`.

Le texte joint s’interrompt après « A) Rester en » dans sa section d’expérimentation. La comparaison proposée couvre les options cohérentes avec le dépôt et le besoin : TypeScript, C#, Java, C et C++.