# 2 — Architecture cible (conditionnelle au pivot action)

> Cette architecture répond aux demandes de pas fixe, commandes interchangeables, physique et contrôles tactiles. Elle décrit un **module d’action 2D hypothétique**, pas le moteur de carrière. Décision confirmée : le moteur de simulation de match actuel (`packages/engine`) et les données carrière existantes restent les sources de vérité et ne sont pas modifiés par cette architecture. Si un mode d’action est un jour approuvé, il sera isolé dans un autre package et consommera une projection/adaptation des données carrière; la simulation de carrière, ses résultats et ses sauvegardes garderont leur comportement actuel.

## 2.1 Frontières système

```mermaid
flowchart LR
  Human[Entrée tactile / manette / clavier]
  Bot[AIController]
  Remote[Adaptateur distant futur
  hors MVP]
  Mapper[InputMapper]
  Commands[CommandFrame ordonné
  tick + actorId + action]
  Loop[FixedStepRunner
  accumulation du temps]
  Core[Simulation pure
  règles + mouvement + collisions]
  State[MatchState immuable en sortie]
  Events[MatchEvent journalisé]
  View[RenderSnapshot]
  Renderer[PixiJS / renderer choisi]
  UI[HUD et menus React]
  Save[SaveRepository interface]
  Local[Adaptateur local futur]
  Server[Futur serveur autoritaire
  hors MVP]

  Human --> Mapper --> Commands
  Bot --> Commands
  Remote -. après MVP .-> Commands
  Commands --> Loop --> Core
  Core --> State
  Core --> Events
  State --> View --> Renderer
  Events --> UI
  UI --> Human
  State --> Save --> Local
  Remote -. transport futur .-> Server
  Server -. valide/produit les commandes .-> Core
```

Le noyau ne connaît ni écran, ni toucher, ni stockage, ni réseau. Les trois contrôleurs (humain, IA, futur distant) produisent la même forme de commande. Dans l’MVP, seul le contrôleur local et l’IA existent. Le futur serveur réutiliserait les règles pures, pas les composants React.

**Comparaison si le manager reste le produit :** garder la structure actuelle `simulateMatch(seed, teams) -> MatchResult`, faire du match texte la source de vérité, puis animer les événements par leur temps. Une boucle physique fixe n’ajouterait aucune valeur à cette simulation par événements.

## 2.2 Boucle fixe et rendu variable

Proposition initiale pour un prototype 2D : simulation à 30 ticks/s (`SIM_DT = 1/30 s`), rendu cible à 60 Hz avec interpolation. 30 Hz limite les appels du gameplay sur téléphone; le feeling doit être mesuré. Le rendu ne peut jamais faire avancer les règles.

```mermaid
flowchart TD
  Frame[Frame du système: delta réel] --> Clamp[Limiter le delta après pause / reprise]
  Clamp --> Acc[accumulator += delta]
  Acc --> Enough{accumulator >= SIM_DT ?}
  Enough -->|oui| Read[Lire la tranche de commandes pour tick N]
  Read --> Tick[simulationStep(state, commands)
  exactement un SIM_DT]
  Tick --> Store[State N+1 + événements]
  Store --> Sub[accumulator -= SIM_DT]
  Sub --> Enough
  Enough -->|non| Render[Interpoler les snapshots N-1/N]
  Render --> Draw[Rendre à la fréquence écran]
```

- Garder une limite de rattrapage (par exemple 4 ticks par frame) et traiter le retard explicitement : un appareil lent ne doit pas déclencher une boucle infinie de rattrapage.
- L’application en arrière-plan suspend le rendu et la simulation; à la reprise, jeter/clamp le delta ancien. Une partie offline reprend en pause.
- `pause` est un état de session, pas une commande physique. En online, une pause personnelle ne suspend pas le match serveur.
- Pour rollback inter-plateforme, employer des unités entières/fixed-point pour position et vitesse, quantifier les directions, fixer l’ordre de traitement, garder un RNG versionné, éviter les fonctions transcendantes dans les règles. Le `number` JS actuel et une seed ne suffisent pas à promettre une identité bit à bit entre moteurs JS.

## 2.3 Machine à états du match

```mermaid
stateDiagram-v2
  [*] --> Setup
  Setup --> Kickoff: équipes validées
  Kickoff --> InPlay: engagement
  InPlay --> Goal: ballon franchit ligne
  Goal --> Kickoff: célébration / remise en jeu terminée
  InPlay --> BallOut: sortie, faute ou arrêt de jeu
  BallOut --> Kickoff: remise en jeu exécutée
  InPlay --> HalfTime: fin de première période
  HalfTime --> Kickoff: reprise seconde période
  InPlay --> FullTime: temps final écoulé
  Goal --> FullTime: fin après reprise et temps écoulé
  BallOut --> FullTime: fin après arrêt de jeu
  InPlay --> Paused: pause offline
  Paused --> InPlay: reprendre
  Kickoff --> Paused: pause offline
  Paused --> Kickoff: reprendre
  FullTime --> [*]
```

Le match possède aussi `period`, `tick`, score, motif de remise en jeu, joueurs expulsés et temps restant. La phase `Paused` conserve `resumePhase`. Les animations (but/mi-temps) lisent les événements sans muter le résultat.

## 2.4 Carte de modules

```mermaid
flowchart TB
  Web[apps/web — shell, HUD, screens]
  Platform[platform-adapter — safe areas, lifecycle, storage]
  Input[input — touch/keyboard mapping]
  UseCase[game-session — start, pause, resume, finish]
  Command[commands — schema, validation, ordering]
  AI[ai — decisions to commands]
  Sim[simulation — fixed tick orchestration]
  Rules[rules — movement, ball, contacts, goals, fouls]
  Domain[domain — MatchState, Player, Ball, Team, Ruleset]
  Replay[replay — command log / state hashes]
  Save[save — DTO versioned + repository port]
  Render[render — snapshots, interpolation, camera]
  Web --> Input
  Web --> UseCase
  Web --> Render
  Platform --> UseCase
  Input --> Command
  AI --> Command
  UseCase --> Sim
  Command --> Sim
  Sim --> Rules
  Rules --> Domain
  Sim --> Replay
  Sim --> Save
  Sim --> Render
```

Dépendances permises : `domain` n’importe rien; `rules` ne dépend que de domain; `simulation` assemble rules et interfaces; `input`, `ai`, `render`, `save` dépendent des types domaine, jamais l’inverse. La couche platform/web connecte les adaptateurs. Pas de classe de base `GameObject` universelle au MVP.

## 2.5 Séquences critiques

### Action locale et IA dans le même tick

```mermaid
sequenceDiagram
  participant Touch as TouchController
  participant Map as InputMapper
  participant AI as AIController
  participant Runner as FixedStepRunner
  participant Sim as Simulation
  participant Render as Renderer
  Touch->>Map: pointer down/move/up
  Map->>Runner: CommandFrame(tick=N, actor, Move/Shoot)
  AI->>Runner: CommandFrame(tick=N, actor, Move/Press)
  Runner->>Runner: valider tick, trier actorId, éliminer doublons
  Runner->>Sim: step(stateN, commandesN)
  Sim->>Sim: appliquer commandes, mouvement, collisions, règles
  Sim-->>Runner: stateN+1, events
  Runner-->>Render: snapshots N/N+1 + events
  Render->>Render: interpolation sans modifier l’état
```

### Replay déterministe

```mermaid
sequenceDiagram
  participant Session
  participant Log as CommandLog
  participant Sim as Simulation
  participant Test
  Session->>Log: seed + rulesVersion + CommandFrames
  Session->>Sim: simuler chaque tick
  Sim-->>Log: EventJournal + hash périodiques
  Test->>Log: relire le scénario
  Test->>Sim: même seed et frames dans le même ordre
  Sim-->>Test: snapshots / hashes
  Test->>Test: comparer les hashes à chaque checkpoint
```

Pour une première version, stocker un log de commandes compact en test et un résumé de match local. Le replay ne doit pas dépendre d’animations. Online plus tard devra décider entre rollback client et serveur autoritaire; ne pas bâtir les deux maintenant.

### Sauvegarde locale versionnée

```mermaid
sequenceDiagram
  participant UI
  participant UseCase
  participant Save as SaveManager
  participant Port as SaveRepository
  participant Adapter as Adaptateur local futur
  UI->>UseCase: demander sauvegarde du menu
  UseCase->>Save: encoder snapshot + version
  Save->>Save: valider invariants et taille
  Save->>Port: write(slotId, DTO)
  Port->>Adapter: écrire atomiquement
  Adapter-->>UI: succès ou erreur récupérable
```

Le noyau ne choisit pas SQLite/IndexedDB. Sur Capacitor, l’option SQLite est à valider avec le plugin et la maintenance native; l’adaptateur web local est pratique pour dev. Les migrations sont des fonctions explicites `vN -> vN+1` testées.

## 2.6 Modèle de données proposé

| Type logique | Champs essentiels | Règles |
|---|---|---|
| `MatchState` | formatVersion, tick, seed, rulesVersion, phase, half, remainingTicks, score, teams, players, ball, rngState, restart, substitutions, eventSequence | Source de vérité; sérialisable et sans références UI. |
| `TeamState` | id fictif, side, score, activePlayerId, roster ids, formation | ID stable; équipe du MVP définie par data fixture. |
| `PlayerState` | id, teamId, position integer, velocity integer, facing quantized, stamina, role, controlledBy | Un acteur d’abord; limites physiques explicites. |
| `BallState` | position, velocity, ownerId nullable, lastTouchId, mode (free/held/restart) | Une autorité de possession; pas deux owners. |
| `PlayerCommand` | tick, actorId, sequence, kind, quantized direction, strength/buttons | Validée et ordonnée; rejeter le tick trop ancien et l’action impossible. |
| `MatchEvent` | sequence, tick, type, actor ids, position, payload version | Journal descriptif, non autoritaire pour recalculer les règles. |
| `SaveDto` | format, version, profile, settings, progression MVP, match snapshot optionnel | Migrable; jamais d’objet moteur sérialisé tel quel. |
| `Ruleset` | dimensions, vitesses limites, friction, contacts, but, durée, actions, version | Configuration explicite, identique pour match/replay. |

Le schéma doit rester petit pour 3v3. N’ajoute pas encore inventaire, système de ligue ou progression de carrière au jeu d’action.