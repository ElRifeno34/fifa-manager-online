# Maquettes — MVP action mobile (proposition conditionnelle)

> Ces écrans illustrent uniquement l’hypothèse **jeu d’action top-down 3v3, un joueur contre IA**. Le jeu actuel est un manager, sans contrôle direct. Les maquettes ne sont pas une approbation de pivot ni des écrans destinés au prototype manager.

Cible principale : téléphone paysage 844×390; adaptation 780×360 et 932×430. Le contenu respecte les zones sûres. Toutes les cibles tactiles font au moins 44×44 px. Les espaces de terrain ne sont pas des boutons.

## 1. Menu principal

```text
┌──────────────────────────── safe area ────────────────────────────┐
│  CLUBS FICTIFS                                        ⚙ Réglages   │
│                                                                    │
│  ┌───────────────────────────────────┐  ┌───────────────────────┐ │
│  │  MATCH EXPRESS                    │  │                       │ │
│  │  3 contre 3 · terrain urbain      │  │    Illustration      │ │
│  │                                   │  │    originale,         │ │
│  │  [ JOUER ] 48× min                │  │    équipe fictive    │ │
│  │  Continuer (si partie locale)     │  │                       │ │
│  └───────────────────────────────────┘  └───────────────────────┘ │
│  [ Sélection d’équipe ]            [ En ligne — bientôt ] grisé    │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** « Je peux lancer un match rapide contre l’IA. » JOUER est la cible principale, bas/gauche; le futur online reste clairement désactivé. Navigation à un pouce. Ne pas présenter « Continuer » si aucune sauvegarde n’existe.

## 2. Sélection d’équipe

```text
┌──────────────────────────── safe area ────────────────────────────┐
│  ← RETOUR                CHOISIR MON ÉQUIPE                       │
│                                                                    │
│  [Union Boréale]   [Atlas Port]     [Rivage 07]                    │
│  ┌─────────────┐   ┌─────────────┐  ┌─────────────┐              │
│  │ crest fictif│   │ crest fictif│  │ crest fictif│              │
│  │ Vitesse  ●●●│   │ Tir     ●●● │  │ Défense ●●●│              │
│  │ Équilibre   │   │ Attaque      │  │ Contrôle    │              │
│  └─────────────┘   └─────────────┘  └─────────────┘              │
│  Adversaire:  [Aléatoire ▾]   Difficulté: [Standard ▾]             │
│                                             [ CONTINUER → ]        │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** choisir une équipe fictive et voir qui l’adversaire sera. Cartes larges; sélectionner puis action primaire en bas à droite, accessible au pouce droit. La sélection doit être indiquée par contour/état, pas par couleur seule.

## 3. Interface en match

```text
┌────────────────────────────── terrain ─────────────────────────────┐
│ [UB 1]  01 — 00  [AP]      01:24 / 03:00       [ II PAUSE ]       │
│                                                                    │
│      ○                          ⚽                         ○       │
│          ○              joueur actif ▣                    ○       │
│                                                                    │
│ (zone joystick gauche)                                  (PASSER)   │
│     ┌──────────┐                                     (TIRER)      │
│     │    •     │                                     (TACLER)     │
│     └──────────┘                                     (CHANGER)    │
│  indicateur de possession / aide contextuelle              [44+]  │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** score, temps, joueur contrôlé et action disponible. Stick fixe ou flottant à gauche, actions à droite; pas de geste swipe qui cache la balle. Deux pouces recommandés; option « une main » empile les actions près du stick et simplifie la défense. Pause en haut droite est ≥44 px; zones sûres exclues.

## 4. Menu pause

```text
┌──────────────────────────── match gelé ───────────────────────────┐
│                         MATCH EN PAUSE                             │
│                                                                    │
│                        [ REPRENDRE ]                               │
│                        [ Réglages ]                                │
│                        [ Recommencer ]                             │
│                        [ Quitter le match ]                        │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** le match est gelé; reprendre est l’action dominante. Toutes les options ≥44 px. Quitter ouvre une confirmation distincte avec « Rester » en premier ordre visuel; aucun résultat n’est attribué automatiquement.

## 5. Écran de but

```text
┌──────────────────────────── match gelé ───────────────────────────┐
│                           BUT !                                    │
│                UNION BORÉALE  02 — 00  ATLAS PORT                  │
│                 01:42 · Tir de l’attaquant n° 9                    │
│                                                                    │
│                       [ REPRENDRE ]                                │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** quelle équipe a marqué et le nouveau score. Message bref, pas d’animation obligatoire; durée courte et bouton reprendre accessible. L’état de but mène à une remise en jeu explicite.

## 6. Mi-temps

```text
┌────────────────────────── fin de période ─────────────────────────┐
│                         MI-TEMPS                                   │
│                  UNION BORÉALE  02 — 00  ATLAS PORT                │
│                                                                    │
│          Tirs  5 — 2      Possession  54 % — 46 %                  │
│          Aucun réglage tactique requis pour finir la démo.          │
│                                                                    │
│                    [ JOUER LA 2e PÉRIODE ]                          │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** première période terminée, score et action pour reprendre. Une statistique au plus si elle explique le match. Bouton principal en bas, assez large pour un pouce.

## 7. Fin du match

```text
┌────────────────────────── match terminé ──────────────────────────┐
│                       COUP DE SIFFLET FINAL                        │
│                  UNION BORÉALE  02 — 01  ATLAS PORT                │
│                                                                    │
│          Buts  12’, 1:42 — 2:11      Tirs  7 — 5                  │
│          Résumé des actions: [ ouvrir ▾ ]                         │
│                                                                    │
│         [ MENU PRINCIPAL ]                  [ REJOUER ]            │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** résultat final; choisir menu ou rejouer. Pas de matchmaking ou progression fictive; si une sauvegarde n’existe pas, ne pas afficher de promesse de progression persistante.

## 8. Réglages

```text
┌────────────────────────────── réglages ───────────────────────────┐
│ ← RETOUR                 CONTRÔLES ET AFFICHAGE                    │
│                                                                    │
│ Commandes      [ Deux pouces ▾ ]   [ Droitier ▾ ]                  │
│ Sensibilité       ─────●─────                                        │
│ Vibration        [ oui / non ]                                      │
│ Son              [ oui / non ]                                      │
│ Réduire animations [ oui / non ]                                    │
│                    [ RÉINITIALISER ]                                │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** régler contrôles/sensibilité ou revenir. Labels près du contrôle, valeurs annoncées, cibles ≥44 px, aucune couleur qui porte seule le sens. Pas de compte ni de réglage réseau.

## 9. Lobby online — bientôt disponible

```text
┌────────────────────────────── gris désactivé ──────────────────────┐
│ ← RETOUR                     ONLINE                                │
│                                                                    │
│                    BIENTÔT DISPONIBLE                              │
│      Ligues privées entre amis · comptes et serveur non créés      │
│                                                                    │
│                         [ indisponible ]                           │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

**En 3 secondes :** cette fonction n’existe pas encore. Désactivée sémantiquement, pas seulement gris pâle; aucune demande de connexion, collecte d’email ou fausse recherche d’adversaire.

## Portrait et accessibilité

En portrait, montrer une invitation « Tournez votre téléphone » et une icône de rotation; ne pas faire croire que le match fonctionne mal. Toute action essentielle reste joignable via une cible tactile, focus-visible au clavier en web, libellés VoiceOver/TalkBack, et préférence système de réduction de mouvement.