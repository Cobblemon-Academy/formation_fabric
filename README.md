# 🧵 Formation Fabric 1.21.1 — Créer des mods Minecraft

Bienvenue dans cette formation complète pour développer des **mods Minecraft** avec
**Fabric**, en **Minecraft 1.21.1** / **Java 21**, avec **Fabric Loom**, la **Fabric API**
et la **Fabric Permissions API** pour la gestion des permissions.

---

## 🎯 Prérequis

- **Connaître les bases de Java** (POO, génériques, lambdas). Sinon, fais d'abord la
  [formation Java](../formation-java/README.md).
- Avoir déjà touché à Minecraft (et idéalement à un peu de Gradle).
- Avoir fait la [formation Spigot](../formation-spigot/README.md) aide, mais n'est **pas**
  obligatoire. ⚠️ Fabric est **très différent** de Spigot (voir chapitre 00).

---

## ⚙️ Versions ciblées

| Outil | Version |
|-------|---------|
| Minecraft | **1.21.1** |
| Java | **21** |
| Fabric Loom (plugin Gradle) | **0.13.6** |
| Fabric Loader | **0.18.2** |
| Fabric API | dernière pour 1.21.1 |
| Fabric Permissions API (lucko) | 0.3.1 |
| Mappings | Yarn 1.21.1 |

> ⚠️ **Note de compatibilité importante** (détaillée au [chapitre 01](./01-environnement.md)) :
> les versions **Loom 0.13.6** et **Loader 0.18.2** sont inhabituelles pour 1.21.1. Si le
> projet refuse de se construire, le chapitre 01 indique exactement quelles versions
> ajuster (généralement Loom **1.7+** et Loader **0.16.x**). Le **code** des mods, lui,
> reste identique.

---

## 📚 Sommaire

### 🟢 Partie 1 — Démarrer

| #  | Chapitre | Contenu |
|----|----------|---------|
| 00 | [Introduction au modding Fabric](./00-introduction.md) | Fabric vs Forge, mod vs plugin, Mixins |
| 01 | [Environnement & projet](./01-environnement.md) | JDK 21, Loom, `gradle.properties`, versions |
| 02 | [Anatomie d'un mod](./02-anatomie-mod.md) | `fabric.mod.json`, entrypoints, structure |
| 03 | [Ton premier mod](./03-premier-mod.md) | `ModInitializer`, logger, `runClient` |

### 🟡 Partie 2 — Contenu du jeu

| #  | Chapitre | Contenu |
|----|----------|---------|
| 04 | [Le système de registres](./04-registres.md) | `Registry`, `Identifier`, `Registries` |
| 05 | [Créer des items](./05-items.md) | Enregistrer un item, settings |
| 06 | [Créer des blocs](./06-blocs.md) | Bloc + `BlockItem`, propriétés |
| 07 | [Groupes créatifs](./07-groupes-creatifs.md) | Onglets, ajout d'items |
| 08 | [Les ressources (assets)](./08-ressources.md) | Textures, modèles, langues, blockstates |

### 🔴 Partie 3 — Logique & interactions

| #  | Chapitre | Contenu |
|----|----------|---------|
| 09 | [Les événements Fabric API](./09-evenements.md) | Callbacks, tick, interactions |
| 10 | [Les commandes (Brigadier)](./10-commandes.md) | `CommandRegistrationCallback`, arguments |
| 11 | [Les permissions](./11-permissions.md) | **Fabric Permissions API** (lucko) |
| 12 | [Le réseau (networking)](./12-networking.md) | Payloads C2S / S2C |
| 13 | [Les Mixins](./13-mixins.md) | Modifier le code du jeu |
| 14 | [La génération de données](./14-datagen.md) | Datagen : modèles, recettes, tags |

### 🏁 Partie 4 — Finaliser

| #  | Chapitre | Contenu |
|----|----------|---------|
| 15 | [Projet final](./15-projet-final.md) | Un mod complet de A à Z |
| 16 | [Distribution & aller plus loin](./16-distribution.md) | Publier, Mixins avancés, suite |

### 🟣 Partie 5 — Sujets avancés

| #  | Chapitre | Contenu |
|----|----------|---------|
| 17 | [Les entités custom](./17-entites-custom.md) | Projectile complet + mob (attributs, IA, rendu) |
| 18 | [Écrans & interfaces (GUI)](./18-ecrans-gui.md) | `ScreenHandler` + `Screen` avec slots |
| 19 | [BlockEntity, génération & keybindings](./19-blockentity-worldgen-keybindings.md) | Bloc persistant, minerais, touches custom |

---

## 🧭 Conseils

1. **Lis le chapitre 00** : la philosophie de Fabric est différente de Spigot, c'est important.
2. Lance `runClient` régulièrement pour tester ton mod **en jeu**.
3. Garde la **Yarn (mappings)** à l'esprit : les noms de classes/méthodes du jeu viennent de là.
4. La **console** et les **logs** sont tes meilleurs alliés pour déboguer.

Prêt ? Direction le **[Chapitre 00 — Introduction](./00-introduction.md)**.

Bon modding ! 🚀
