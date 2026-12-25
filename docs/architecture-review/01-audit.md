# 0 — Audit du projet existant

## Périmètre observé

Le dépôt est un monorepo npm workspaces en TypeScript. Les frontières principales sont `apps/web`, `packages/engine`, `packages/career` et `packages/data`. `prototypes/online-manager-da` est un prototype d’interface séparé ; ce n’est pas l’application principale auditée ici.

L’application web utilise Vite, React, React Router, Tailwind et Capacitor. `apps/web/src/main.tsx` monte `App` dans `BrowserRouter`. `App.tsx` expose `/`, `/effectif`, `/banc-de-test`, `/messagerie`, `/medias/fil` et `/maquettes-v1`; le fallback affiche le hub.

## Architecture réelle

```mermaid
flowchart LR
  subgraph Data[Préparation des données]
    Sources[packages/data/sources et collecteurs]
    Schema[Zod packSchema]
    Builder[pack:build]
    Packs[data/packs ignoré par Git]
    Prepare[apps/web/prepare-data.mjs]
    Public[packs servis statiquement]
    Sources --> Schema --> Builder --> Packs --> Prepare --> Public
  end
  subgraph Web[apps/web — présentation]
    Entry[main.tsx + BrowserRouter]
    App[App.tsx routes]
    Theme[ClubThemeProvider
    préférences de présentation]
    Game[GameStateProvider
    vue saison de démonstration]
    Roster[Effectif
    charge pack JSON]
    Lab[MatchLab
    équipes synthétiques + seed]
    Wire[maquettes-v1
    parcours de carrière]
    Entry --> App
    App --> Theme --> Game
    App --> Roster
    App --> Lab
    App --> Wire
  end
  subgraph Core[Packages headless]
    Engine[packages/engine
    RNG + formations + match + saison]
    Career[packages/career
    état carrière + cas d’usage]
    Data[packages/data
    schémas et import]
    Career --> Engine
    Career --> Data
  end
  Lab -->|simulateMatch, résultat complet| Engine
  Roster -->|lecture statique| Public
  Roster -.->|initialMorale seulement| Career
  Game -.->|pas de CareerState| Career
```

### Flux et état

1. `packages/data` valide les packs et fournit les scripts d’import et de construction. Les packs générés sont dans `data/packs`, ignoré par Git. `apps/web/prepare-data.mjs` les copie dans `apps/web/public/packs` avant dev/build.
2. `/effectif` charge catalogue et pack par `fetch`, puis affiche clubs et joueurs. Ce flux consulte les données, mais ne crée pas une carrière.
3. `packages/engine` reçoit une seed et deux `TeamSheet`. `simulateMatch` construit l’état interne, génère les possessions, puis renvoie le score, les événements, les statistiques et les performances. Le match est calculé entièrement dans l’appel.
4. `packages/engine/season.ts` enchaîne les matchs par journée, transporte fatigue et forme et calcule le classement.
5. `packages/career` crée un `CareerState`, fait avancer les jours, appelle `simulateMatch`, puis applique résultats, morale, transferts, entraînement, finance, conversations et fin de saison. `saveCareer`/`loadCareer` sérialisent et valident du JSON; aucune base ou API de fichiers n’est appelée.
6. L’app web utilise réellement l’engine dans `MatchLab` avec équipes synthétiques. `RosterView` utilise les packs et importe un helper carrière. Le `GameStateProvider` calcule une vue de saison de présentation et garde les messages lus en mémoire; il ne pilote pas le `CareerState` du package carrière.

## Solide

- Les responsabilités sont séparées en packages ; le moteur ne dépend pas de React ou du DOM.
- `createRng` et `deriveSeed` rendent les scénarios reproductibles dans le même runtime.
- Le schéma Zod ferme les objets et vérifie les références, identifiants, rencontres aller-retour et doublons par journée.
- Le noyau carrière est sérialisable et versionné, et ses sous-domaines disposent de tests dédiés.
- Le frontend comprend un shell mobile, des thèmes, des états d’erreur, un effectif branché sur des packs et un banc d’essai relié au moteur.

## Fragile et dette technique

- **Le genre n’est pas aligné.** `docs/GAME_DESIGN.md` dit « pas un jeu d’action ». Le texte joint demande joystick, collisions et IA de joueurs en temps réel. Ces boucles ne partagent pas le même moteur.
- **Aucun pas de temps fixe.** L’engine actuel calcule un match complet par fonction; il n’a ni état vivant tick par tick ni accumulateur de temps.
- **Aucune physique continue.** Les événements ont des positions normalisées de balle, mais pas de vitesses, forces, contacts, body simulation ou possession issue de collisions.
- **Déterminisme entre runtimes non démontré.** Une seed ne garantit pas le même chemin de calcul entre JavaScriptCore et V8; `Math.exp` et `Math.tanh` peuvent diverger à la précision du dernier bit près d’un tirage.
- **Persistance non branchée.** Les fonctions save/load produisent et valident une chaîne JSON, mais aucun adaptateur SQLite/IndexedDB/Capacitor n’est relié au jeu.
- **Carrière et interface partiellement séparées.** La maquette carrière, les données `getSeason` et les états du vrai package carrière ne sont pas une seule source de vérité.
- **Données réelles vs brief fictif.** Les packs actuels ciblent de vrais clubs/joueurs 2026–27; le brief collé exige du contenu fictif. Les packs réels ne sont pas une autorisation de publication.
- **Certaines docs décrivent le futur comme s’il était proche.** PixiJS, stockage local durable, relais IA et serveur online sont planifiés, pas tous présents ou branchés.
- **MVP dispersé.** Carrière, 25 compétitions, IA, médias, match 2D et online représentent déjà plusieurs grands chantiers. Ajouter un jeu d’action créerait un deuxième produit.

## Avis franc

La base TypeScript des données, de l’engine headless et de la carrière convient à un jeu de gestion. Le principal risque n’est pas le langage : c’est d’entretenir deux boucles de jeu concurrentes. Une migration Java/C ne brancherait pas la carrière à l’UI, ne créerait pas de persistance et ne donnerait pas de contrôle direct aux joueurs.

Si la vision reste le manager, relier progressivement `CareerState` aux écrans et garder la simulation événementielle. Si la vision devient action mobile, traiter cela comme un pivot: conserver éventuellement les contrats de joueurs et le shell, mais créer un noyau de match distinct. Ne pas transformer `simulateMatch` en moteur physique.

## Limites

Audit statique des fichiers et documents; aucune mesure de FPS sur téléphone ni validation d’un replay inter-runtime. Les chiffres de calibration dans les docs concernent l’engine manager existant, pas un futur gameplay d’action.