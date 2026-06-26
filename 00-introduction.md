# Chapitre 00 — Introduction au modding Fabric

[🏠 Sommaire](./README.md) | [Chapitre suivant ➡️](./01-environnement.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est **Fabric** et comment il fonctionne.
- Distinguer **mod** et **plugin** (Fabric vs Spigot).
- Comprendre les notions clés : **Loader**, **Loom**, **Mappings**, **Mixins**.
- Savoir ce qu'on va construire.

---

## 1. Mod vs Plugin : la différence fondamentale

Tu connais peut-être les **plugins** (Spigot/Paper). Les **mods** Fabric sont **très
différents** :

| | **Plugin** (Spigot/Paper) | **Mod** (Fabric/Forge) |
|---|---------------------------|------------------------|
| S'exécute | côté **serveur** uniquement | côté **client** et/ou **serveur** |
| Le joueur installe | rien (client vanilla) | **le mod** (et Fabric) côté client |
| Accès au jeu | une **API** limitée et stable | **tout** le code de Minecraft |
| Peut ajouter | comportements, commandes… | **blocs, items, entités, dimensions, rendu**… |
| Modifie le code du jeu | non | **oui** (via Mixins) |

> 🧠 **L'idée clé :** un plugin utilise une API qui « cache » le jeu. Un mod Fabric, lui,
> manipule **directement** les classes de Minecraft et peut même **réécrire** son
> comportement. C'est beaucoup plus puissant, mais aussi plus technique.

Conséquence : pour jouer avec ton mod, **toi et les autres joueurs** devez installer
Fabric + le mod côté client (pour les mods de contenu/rendu).

---

## 2. Fabric vs Forge / NeoForge

Les deux grands écosystèmes de mods :

- **Fabric** : léger, rapide à mettre à jour à chaque version de Minecraft, modulaire.
  Très populaire pour les mods techniques et d'optimisation.
- **Forge / NeoForge** : plus ancien, API plus « tout-en-un », historiquement utilisé pour
  les gros modpacks.

On apprend **Fabric** : moderne, rapide, et idéal pour comprendre les fondations du modding.

---

## 3. L'écosystème Fabric : les pièces du puzzle

```
┌──────────────────────────────────────────────┐
│  TON MOD                                       │
│   utilise ↓                                    │
│  Fabric API   (events, registres pratiques…)   │
│   tourne sur ↓                                 │
│  Fabric Loader  (charge les mods, gère Mixins) │
│   modifie ↓                                    │
│  Minecraft (le jeu, "remappé" par Yarn)        │
└──────────────────────────────────────────────┘
```

- **Fabric Loader** : le moteur qui **charge** les mods au lancement et applique les
  Mixins. C'est le minimum vital.
- **Fabric API** : une bibliothèque de mods officielle qui ajoute plein de **points
  d'extension** pratiques (événements, hooks de registres, networking…). La quasi-totalité
  des mods en dépendent.
- **Fabric Loom** : le **plugin Gradle** qui prépare ton environnement de développement
  (télécharge Minecraft, applique les mappings, lance le jeu de test).
- **Mappings (Yarn)** : Minecraft est distribué **obfusqué** (noms illisibles `a`, `b`,
  `c`…). Les **mappings** Yarn donnent des **noms lisibles** (`PlayerEntity`, `World`…)
  pour que tu puisses coder.

---

## 4. Les Mixins : la « magie noire » de Fabric

Comment un mod modifie-t-il le code du jeu sans réécrire Minecraft ? Avec les **Mixins**.

Un **Mixin** injecte ton code **à l'intérieur** d'une classe existante de Minecraft, à un
endroit précis (début d'une méthode, fin, à la place d'un appel…).

```
Méthode du jeu :   onPlayerJoin() { ...code vanilla... }
                                      ▲
Ton Mixin injecte ici : @Inject(at = @At("HEAD"))
```

> 🧠 Pour l'instant, retiens juste que les **Mixins** permettent de « se greffer » sur le
> jeu. On y consacrera un chapitre entier (13). Beaucoup de mods de **contenu** (items,
> blocs) n'en ont même pas besoin grâce à la Fabric API.

---

## 5. Côté client vs côté serveur

Minecraft a deux « côtés » :

- **Client** : le rendu, les écrans, les sons, les touches… (ce que voit le joueur).
- **Serveur (logique)** : la simulation du monde, les entités, l'inventaire « réel ».

Ton mod déclare des **entrypoints** séparés :
- `main` : code commun / serveur (logique).
- `client` : code purement client (rendu, écrans).

> ⚠️ **Erreur classique :** appeler du code **client** (rendu, `MinecraftClient`) depuis le
> côté serveur → crash. On apprendra à bien séparer les deux.

---

## 6. Ce que tu sauras faire à la fin

- Mettre en place un projet Fabric 1.21.1 avec Loom.
- Ajouter des **items** et des **blocs** custom (avec textures et modèles).
- Réagir aux **événements** du jeu (Fabric API).
- Créer des **commandes** (Brigadier) protégées par **permissions**.
- Échanger des données client/serveur (**networking**).
- Modifier le comportement du jeu avec des **Mixins**.
- Générer ressources et recettes (**datagen**).
- Construire et **distribuer** un mod complet.

---

## 7. Vocabulaire à connaître

| Terme | Signification |
|-------|---------------|
| **Loader** | charge les mods au démarrage |
| **Loom** | plugin Gradle de développement |
| **Mappings (Yarn)** | noms lisibles du code de Minecraft |
| **Mixin** | injection de code dans une classe du jeu |
| **Entrypoint** | point d'entrée de ton mod (`main`, `client`) |
| **Registry** | catalogue où l'on enregistre items, blocs… |
| **Identifier** | identifiant unique `modid:nom` |
| **Datagen** | génération automatique de ressources JSON |

---

## 🧠 Ce qu'il faut retenir

- Un **mod** Fabric s'installe **côté client** et peut modifier **tout** le jeu (≠ plugin).
- L'écosystème : **Loader** (charge) + **Fabric API** (outils) + **Loom** (dev) + **Yarn** (noms lisibles).
- Les **Mixins** injectent du code dans Minecraft ; les registres ajoutent du contenu.
- Bien séparer le code **client** (rendu) du code **serveur** (logique).
- Fabric 1.21.1 = **Java 21**.

---

[🏠 Sommaire](./README.md) | [Chapitre suivant : Environnement & projet ➡️](./01-environnement.md)
