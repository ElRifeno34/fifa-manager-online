# 3 et 7 — Modèle, transition et MVP

## Décision non négociable

La carrière et son moteur de simulation existant sont conservés. Les données métier présentes (clubs, joueurs, effectifs, attributs et progression de carrière) restent la source de vérité. Aucune étape de ce plan ne réécrit `packages/engine`, ne remplace `simulateMatch` ou ne migre les données de carrière. Si un prototype de contrôle direct est autorisé plus tard, il est ajouté séparément et ne prend pas la place de la simulation utilisée par la carrière.

## Comparaison du système actuel et de l’action mobile proposée

| Sujet | Aujourd’hui dans le dépôt | Cible si pivot action | Décision de migration |
|---|---|---|---|
| Responsabilités | Packages engine/career/data/web séparés; logique métier headless. UI web encore partiellement statique. | Noyau simulation/commandes indépendant du rendu; contrôleurs humains/IA interchangeables. | Garder les frontières npm; extraire un noyau d’action séparé au lieu de réécrire l’engine de gestion. |
| Simulation | `simulateMatch` calcule tout un match par événements probabilistes; pas fixe tick. | État d’acteurs et de balle mis à jour à tick fixe; rendu interpolé. | Ne pas convertir la chaîne de possessions en physique. Garder l’engine manager si ce produit demeure. |
| Contrôles | Choix de carrière, tactiques et simulation rapide; pas de contrôle direct d’un joueur. | Stick virtuel / actions, commandes normalisées, AI sur même contrat. | Décider genre et contrôleur avant refactor. |
| Préparation online | Seed et règles headless réutilisables; pas de transport, serveur, protocole commandes ou autorité. | Log de commandes et déterminisme mesuré; serveur autoritaire à concevoir plus tard. | « Prêt au online » signifie frontières et testabilité, pas code réseau prématuré. |
| Testabilité | Vitest; tests engine, career et data; helpers synthétiques. | Tests par tick, replays déterministes, tests de propriétés et tests device. | Réutiliser Vitest pour contrats/pure core; compléter par tests mobiles manuels/profiling. |
| Performance | Engine événementiel calibré; web render et roster. | Cible 30 tick/s, rendu 60Hz, budget de frame/batterie. | Mesurer sur appareil; aucune migration native sur intuition. |
| Persistance | État sérialisable et validateur; aucun adaptateur branché. | DTO versionné + repository local, écritures atomiques. | Commencer la sauvegarde après verticale jouable, sans cloud. |
| Données | Packs saison 2026–27 de vraies équipes et joueurs, hors repo généré localement. | Dataset fictif contrôlé par version. | Utiliser un pack fictif indépendant pour le MVP d’action. |

## Ce qu’on garde / refactorise / n’utilise pas pour l’action

- **Garder :** monorepo, TypeScript, CI/outillage, schéma d’identifiants et d’attributs si pertinents, composants de menus, onboarding, styles, connaissances de domaine et tests reproductibles.
- **Réutiliser avec adaptation :** `packages/data` pour un nouveau pack explicitement fictif; quelques propriétés de joueur peuvent informer la vitesse/endurance, après une nouvelle définition de règles.
- **Refactoriser :** entrée d’interface vers contrôleurs/commandes; persistance derrière un port; événements et analytics séparés des règles.
- **Ne pas réutiliser comme moteur d’action :** `packages/engine/src/match.ts` et son modèle possession→milieu→attaque→tir. Il est conçu pour un résultat statistique de manager, pas collisions en temps réel.
- **Ne pas réécrire maintenant :** le moteur de gestion et la carrière. Les conserver pour le produit manager ou les laisser en place si l’action devient un prototype séparé.

## Plan de transition à petits incréments

| Jalon | Livrable | Estimation grossière | Dépendance / sortie |
|---|---|---:|---|
| G0 — décision | Choix manager vs action; cible appareil; mode de contrôle; MVP écrit. | 2–4 h | Aucun code; accord du propriétaire. |
| G1 — vertical core | 3v3 top-down fictif, mouvement, ballon, passe/tir, but, remise en jeu, seed et tests de replay. | 30–50 h | Spike de langage/renderer; état de match visible en debug. |
| G2 — match jouable | IA basique, défense simple, limites terrain, score/chrono, mi-temps/fin, pause. | 35–55 h | G1; match complet contre IA sans softlock. |
| G3 — mobile | Stick + boutons d’action, zones sûres, haptique optionnelle, menu et orientation paysage. | 25–40 h | G2; tests doigt et appareil réel Android+iOS. |
| G4 — sauvegarde/UX MVP | Paramètres, reprise/retour menu, mode rematch, état local minimal, erreurs récupérables. | 15–25 h | G3; restauration testée après arrêt application. |
| G5 — qualité | Équilibrage, accessibilité, perf/batterie, parcours de playtest et build mobile. | 20–35 h | G4; critères de sortie satisfaits. |

Total indicatif **127–209 heures**, hors apprentissage d’un nouveau moteur, assets originaux, publication et online. À 5 heures par semaine, environ 6 à 10 mois. L’intervalle est volontairement large; le rendu de jeu, l’IA et les tests tactiles sont les inconnues. Si ce budget est trop grand, réduire à un duel de tirs au but constitue un MVP plus honnête que d’appeler une démo 11v11 « MVP ».

## MVP proposé, à confirmer

**MVP action candidate :** un match court 3v3 vu du dessus (gardien inclus ou gardien simplifié à décider), un humain qui contrôle un acteur, coéquipiers et adversaires pilotés par IA simple, déplacement/passe/tir/tacle, buts et remises en jeu, score/chrono, pause, fin de match, 2 ou 3 équipes fictives et paramètres audio/contrôles. Une seule arène, pas de ligue, carrière, transferts, vrais joueurs, licences, en ligne, lobby actif ou progression persistante complexe.

Objectif de 3 secondes : comprendre « je contrôle mon joueur; je dois marquer ». Objectif de session : finir un match en moins de 3 minutes. Le MVP doit d’abord prouver que déplacement + ballon + tir sont lisibles et agréables au toucher.

Ce n’est pas l’MVP de `docs/GAME_DESIGN.md`, qui est un manager. Il faut choisir une direction avant G1.

## Stratégie de tests à mettre en place après approbation

1. **Noyau unitaire :** déterminisme, mouvement borné, collisions symétriques, possession unique, but et remise en jeu, états légaux, actions invalides rejetées.
2. **Propriétés :** aucun joueur hors bornes sauf marge définie, score non négatif, un acteur ne reçoit pas deux commandes incompatibles au même tick, aucun tick sauté par le runner.
3. **Replay :** seed + commandes -> hashes identiques aux checkpoints dans le même runtime; ensuite tests explicites cross-runtime si le serveur réutilise le cœur.
4. **Intégration :** commande de tir produit un événement, but met le match en état de reprise, fin arrête les ticks de jeu, pause offline gèle l’état.
5. **UI/input :** pointer down/move/up, doigts retirés, changement d’orientation, interruption d’app, safe areas, une main et deux pouces, gaucher/droitier.
6. **Device/perf :** appareils Android et iPhone représentatifs, 10 minutes, FPS, p95/p99 du tick, chauffe et consommation. Émulateur seul ne valide ni sensation tactile ni batterie.
7. **Release gate :** builds debug/release, test offline complet, aucune dépendance au réseau, settings et sauvegarde locale vérifiées.

Aucun de ces tests n’est prétendu exécuté par cette phase de conception.