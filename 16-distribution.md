# Chapitre 16 — Distribution & aller plus loin

[⬅️ Précédent](./15-projet-final.md) | [🏠 Sommaire](./README.md)

---

## 🎯 Objectifs

- Construire le `.jar` final de son mod.
- Comprendre le remapping et le Jar-in-Jar.
- Publier son mod.
- Connaître la suite du parcours.

---

## 1. Construire le mod

```bash
./gradlew build
```

Le `.jar` final apparaît dans **`build/libs/`** :

```
build/libs/
├── monmod-1.0.0.jar          ← LE mod à distribuer (remappé)
└── monmod-1.0.0-sources.jar  ← les sources (optionnel)
```

> ⚠️ Distribue le `.jar` **principal** (`monmod-1.0.0.jar`), pas un `-dev` ou `-sources`.
> Loom a déjà **remappé** ce jar des noms Yarn (dev) vers les noms officiels
> (intermediary/runtime), pour qu'il fonctionne dans un vrai jeu.

---

## 2. Le remapping et le Jar-in-Jar

Deux mécanismes importants gérés par Loom :

- **Remapping** : tu codes avec les noms **Yarn** (lisibles). Le jeu en production utilise
  d'autres noms. Loom **traduit** ton bytecode au build → ton mod marche partout.
- **Jar-in-Jar** : les dépendances en **`include(...)`** (comme la Fabric Permissions API)
  sont **embarquées** dans ton `.jar`. Les utilisateurs n'ont rien à installer en plus.

```groovy
// Rappel : embarqué dans le jar final
modImplementation include("me.lucko:fabric-permissions-api:0.3.1")
```

---

## 3. Tester son `.jar` dans un vrai jeu

1. Installe **Fabric Loader** via l'[installeur officiel](https://fabricmc.net/use/) pour
   1.21.1.
2. Mets dans le dossier `mods/` :
   - ton `monmod-1.0.0.jar`,
   - la **Fabric API** (`fabric-api-x.x.x.jar`),
   - (optionnel) **LuckPerms** Fabric pour tester les permissions.
3. Lance le profil **Fabric 1.21.1**.

> 🧠 Distinction clé : `runClient` (dev) utilise ton environnement Loom. Tester dans un
> **vrai** launcher avec le `.jar` buildé valide que le **remapping** et les dépendances
> embarquées fonctionnent réellement.

---

## 4. Bonnes pratiques

✅ **À faire :**
- Une constante **`MOD_ID`** unique et stable.
- Séparer strictement **client** (`onInitializeClient`) et **serveur**.
- Toujours encadrer la logique par **`!world.isClient()`**.
- **Valider côté serveur** toute donnée venant du client.
- Préférer **API → events → Mixins** (dans cet ordre).
- Utiliser le **datagen** dès que tu as beaucoup d'assets.

❌ **À éviter :**
- Du code de rendu dans l'entrypoint `main` (crash serveur).
- Des Mixins quand un event suffit.
- Oublier la **loot table** d'un bloc (il ne dropera rien).
- Coder avec des textes en dur au lieu de `Text.translatable` (intraduisible).

---

## 5. Publier son mod

Plateformes principales :
- **[Modrinth](https://modrinth.com)** — moderne, open-source, recommandé.
- **[CurseForge](https://www.curseforge.com)** — historique, large audience.
- **[GitHub Releases](https://github.com)** — pour l'open-source et le suivi de versions.

Avant de publier :
- Choisis une **licence** (MIT, ARR…) et renseigne-la dans `fabric.mod.json`.
- Rédige une **description** : fonctionnalités, dépendances (Fabric API !), versions
  supportées, commandes/permissions.
- Indique clairement que **Fabric API est requise**.
- Pense à une **icône** (`assets/monmod/icon.png`).

> 🟣 Tu peux automatiser la publication avec des plugins Gradle comme
> **Minotaur** (Modrinth) ou via des **GitHub Actions**.

---

## 6. 🗺️ Pour aller plus loin

Sujets à explorer ensuite :

| Thème | Description |
|-------|-------------|
| **Entités custom** | mobs, projectiles, avec rendu et IA |
| **BlockEntities** | blocs avec inventaire/logique (machines, coffres custom) |
| **Écrans & GUI** | `ScreenHandler` + `Screen` (interfaces avec slots) |
| **Keybindings** | touches custom (`KeyBindingHelper`) + paquet C2S |
| **Rendu avancé** | `BlockEntityRenderer`, particules, shaders |
| **World gen** | minerais, structures, biomes |
| **Enchantements & effets** | composants de données 1.21 |
| **Compatibilité inter-mods** | API publique, entrypoints custom |
| **Mixins avancés** | `@Redirect`, `@ModifyVariable`, accessors |

---

## 7. Ressources

- **Fabric Wiki / Docs** : [docs.fabricmc.net](https://docs.fabricmc.net) — la référence.
- **Fabric API (GitHub)** : exemples d'usage de chaque module.
- **Yarn mappings** : pour retrouver les noms des classes du jeu.
- **Linkie / mappings viewer** : convertir entre noms obfusqués et Yarn.
- La **communauté Fabric** (Discord) : très active pour l'entraide.

> 🧠 **Le réflexe du moddeur :** `genSources`, puis **lis le code de Minecraft**. Comprendre
> comment le jeu fonctionne en interne est la compétence n°1 du modding.

---

## 8. ✅ Récapitulatif de la formation

Tu sais maintenant :
- ✅ Mettre en place un projet Fabric 1.21.1 (Loom, Loader, Fabric API).
- ✅ Ajouter **items**, **blocs**, **onglets créatifs** avec leurs **ressources**.
- ✅ Réagir aux **événements** et créer des **commandes** (Brigadier).
- ✅ Gérer des **permissions fines** avec la **Fabric Permissions API**.
- ✅ Faire communiquer **client et serveur** (networking).
- ✅ Modifier le jeu avec des **Mixins**.
- ✅ **Générer** ressources et recettes (datagen).
- ✅ Construire, tester et **distribuer** un mod complet.

---

## 🧠 Ce qu'il faut retenir

- `gradle build` → le `.jar` **remappé** dans `build/libs/` (c'est celui à distribuer).
- **Remapping** (Yarn → runtime) et **Jar-in-Jar** (`include`) sont gérés par Loom.
- Teste le `.jar` dans un **vrai** launcher Fabric (avec Fabric API).
- Publie sur **Modrinth/CurseForge** avec licence, description et dépendances claires.
- La suite : entités, BlockEntities, écrans, world gen, Mixins avancés — et **lire le code du jeu**.

---

[⬅️ Précédent](./15-projet-final.md) | [🏠 Retour au sommaire](./README.md)

🎉 **Bravo, tu as terminé la formation Fabric 1.21.1 !** Lance-toi sur tes propres mods —
le modding s'apprend en explorant le code du jeu et en expérimentant. Bon modding ! 🚀
