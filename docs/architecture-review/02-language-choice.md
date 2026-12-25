# 1 — Choix du langage

## Décision recommandée

**Ne migre pas le projet vers Java ou C maintenant. Garde TypeScript pour le manager actuel.** Le dépôt est déjà organisé autour d’un moteur TypeScript pur consommé par la carrière, l’outil web et potentiellement un futur serveur Node. Changer de langage avant d’avoir validé une verticale de gameplay coûterait plusieurs semaines sans résoudre le risque principal : le genre et le périmètre sont ambigus.

Le texte collé se coupe au début de sa liste (« A) Rester en »). Les options ci-dessous complètent cette liste de façon explicite.

| Option | Atouts pour ce dépôt | Coûts et risques | Verdict |
|---|---|---|---|
| **TypeScript** | Code déjà présent; partage `packages/engine` entre web/mobile et futur Node; typage; outillage/tests; faible friction avec React/Capacitor. | JIT/GC; pas de déterminisme bit à bit garanti entre runtimes; une simulation d’action très dense devra être profilée; sécurité de types à l’exécution nulle sans validation. | **Choix actuel recommandé.** Pour un manager, perf suffisante. Pour action 2D, essayer d’abord un noyau petit, fixe et profilé. |
| **C# (Godot ou Unity)** | Outils mobiles et éditeurs; bon support 2D/3D, physique, contrôles, profils; serveur headless possible en .NET/Unity selon le choix. | Migration UI/engine/data; nouveau pipeline de build; divergence éventuelle entre serveur et client; usage de deux moteurs ou runtime web abandonné; plus lourd pour projet solo. | À retenir si tu confirmes un jeu d’action avec vrai rendu temps réel ou 3D. Choisir l’engine avant de choisir le langage. |
| **Java** | Mature et performant sur Android; outillage éprouvé. | iOS demande une autre implémentation ou une couche multiplateforme; le TypeScript web reste alors séparé; ne règle pas le déterminisme ni le gameplay. | **Non recommandé** pour iOS + Android + web avec petite équipe. |
| **C** | Contrôle mémoire/perf; peut compiler en WebAssembly. | Pas d’abstractions sûres pour le domaine; ownership manuel; interop et tooling plus coûteux; UI mobile toujours à écrire ailleurs. | **Non recommandé**; aucun goulot de perf ne justifie ce coût. |
| **C++** | Écosystème Unreal/Godot natif; perf et outillage d’action/physique; ciblage multi-plateforme. | Courbe d’apprentissage et builds; bugs mémoire/UB; Unity non concerné; architecture native et web distinctes; pas de déterminisme automatique. | À envisager seulement si un moteur choisi l’impose ou si profilage prouve un besoin. |
| **GDScript** | Itération rapide si Godot choisi; facile à prototyper. | Le noyau ne se partage pas naturellement avec Node/web; si le serveur réutilise le gameplay il faut portage ou runtime distinct. | Bon pour un prototype Godot, mais moins cohérent avec la réutilisation du noyau. |

## Pourquoi C n’est pas une migration de netcode

Le déterminisme vient d’abord d’un modèle d’état contrôlé, d’une seed, de l’ordre stable des commandes, d’une arithmétique définie et de tests de replay. Un moteur C/C++ avec flottants et trigonométrie non contrôlés peut diverger aussi. La prévisibilité, pas la puissance brute, est la décision d’architecture immédiate.

## Expérience proposée avant un choix définitif

Aucun code de jeu n’est écrit dans cette phase. Après arbitrage du genre, un spike limité pourra comparer les candidats sur le même scénario: quelques agents, une balle, déplacements, collisions simples, 60 secondes simulées, seed fixe, capture d’état final et mesure sur un Android milieu de gamme. Mesures: temps p95/p99 par tick, allocations, chauffe/batterie après 10 minutes, reproductibilité client/serveur, temps d’itération. Seuils proposés: tick ≤ 3 ms au p99 sur appareil cible, zéro divergence sur 10 000 seeds dans le même runtime, aucun GC visible en match. Les seuils cross-runtime restent à fixer.

Ce spike requerrait une approbation explicite avant implémentation. Pour le manager actuel, il n’est pas nécessaire: l’engine est un simulateur de match en lot, et son profil d’exécution doit être mesuré séparément si un vrai problème apparaît.

## Conclusion

- **Manager conservé : TypeScript, pas de migration.**
- **Pivot action confirmé :** choisir d’abord Godot ou Unity, puis conserver TypeScript si le prototype prouve qu’un noyau 2D web/mobile tient les cibles; sinon comparer C# de l’engine choisi. Ne pas mélanger Java/C/C# dans le même petit MVP.