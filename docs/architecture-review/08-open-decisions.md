# 8 — Décisions ouvertes avant tout code de jeu

Cette phase de conception s’arrête ici. Le code de jeu ne commence pas avant approbation écrite des décisions marquées **bloquantes**.

| ID | Décision | Recommandation | Statut |
|---|---|---|---|
| Q1 | **Le produit est-il un manager de football ou un jeu d’action directement contrôlé ?** | Le manager et sa carrière sont confirmés. Garder le moteur de simulation et les données existantes; toute boucle d’action future serait un module distinct, sans remplacement du manager. | **Décidée : manager** |
| Q2 | Si action, quelle forme ? top-down 3v3, 5v5, 11v11 simplifié ou tirs au but? | 3v3 top-down pour un petit MVP portfolio; réduire à tirs au but si le temps disponible est très faible. | Bloquante si Q1=action |
| Q3 | Un joueur contrôle-t-il un seul acteur ou toute l’équipe? | Un acteur; IA pour les autres, plus compréhensible au toucher. | Bloquante si Q1=action |
| Q4 | Joueurs locaux sur le même appareil? | Non pour MVP; cela complique les zones tactiles et l’écran partagé. | Bloquante pour scope MVP |
| Q5 | Plateformes de première verticale? | Android milieu de gamme d’abord, puis iOS; garder le web pour debug. Si portfolio iOS prioritaire, inverser après confirmation du matériel. | À confirmer |
| Q6 | Touches? | Stick gauche + actions à droite, layout droitier/gaucher; prototype une main en option après le contrôle de base. | Bloquante si action |
| Q7 | Langage/runtime? | TypeScript existant pour manager; action: prototyper 2D web/mobile en TS avant toute migration, puis basculer seulement si profilage montre un vrai plafond. | Recommandation |
| Q8 | Données et identité? | Équipes/joueurs/logos/maillots fictifs; choisir un nom de produit distinct avant portfolio public. | **Bloquante pour assets** |
| Q9 | Online? | Aucun service dans MVP. Quand online sera approuvé, serveur autoritaire et règles/protocole conçus à nouveau. | Hors MVP |
| Q10 | Sauvegarde? | Paramètres d’abord; progression locale seulement si le MVP inclut plusieurs sessions. | À confirmer après Q1 |
| Q11 | Style visuel? | 2D top-down minimal, silhouettes/numéros colorés, lisibilité avant détails. | À confirmer si action |
| Q12 | Heures disponibles? | Le plan compte 127–209 h pour une verticale 3v3. Confirmer le budget hebdomadaire et une échéance réaliste. | À confirmer |

## Question de validation

Q1 est décidée : le produit reste un manager de football. La suite peut donc porter sur l’intégration `CareerState` → UI, en gardant le moteur et les données actuelles. Q2, Q3 et Q6 ne s’appliquent que si un module d’action séparé est proposé plus tard; ils ne bloquent pas la carrière.

**Aucune implémentation de jeu n’est autorisée par cette phase.**