# Chapitre 02 — Anatomie d'un mod

[⬅️ Précédent](./01-environnement.md) | [Sommaire](./README.md) | [Suivant ➡️](./03-premier-mod.md)

---

## 🎯 Objectifs

- Comprendre le **`fabric.mod.json`** (le manifeste).
- Comprendre les **entrypoints**.
- Comprendre le rôle du fichier de **Mixins**.
- Organiser son projet.

---

## 1. Le `fabric.mod.json` : la carte d'identité du mod

Ce fichier (dans `src/main/resources/`) décrit ton mod au Loader. C'est l'équivalent du
`plugin.yml` de Spigot ou du `fabric.mod.json` est **obligatoire**.

```json
{
  "schemaVersion": 1,
  "id": "monmod",
  "version": "${version}",
  "name": "Mon Mod",
  "description": "Mon premier mod Fabric pour 1.21.1",
  "authors": ["TonPseudo"],
  "contact": {
    "homepage": "https://exemple.com",
    "sources": "https://github.com/toi/monmod"
  },
  "license": "MIT",
  "icon": "assets/monmod/icon.png",
  "environment": "*",
  "entrypoints": {
    "main": ["com.exemple.monmod.MonMod"],
    "client": ["com.exemple.monmod.MonModClient"]
  },
  "mixins": ["monmod.mixins.json"],
  "depends": {
    "fabricloader": ">=0.18.2",
    "minecraft": "~1.21.1",
    "java": ">=21",
    "fabric-api": "*"
  }
}
```

| Clé | Rôle |
|-----|------|
| `id` | identifiant **unique** du mod (minuscules, le « modid ») |
| `version` | rempli depuis `gradle.properties` |
| `environment` | `*` (les deux), `client` ou `server` |
| `entrypoints` | les **points d'entrée** (voir ci-dessous) |
| `mixins` | le(s) fichier(s) de config Mixins |
| `depends` | les dépendances **requises** |

> ⚠️ Le **`id`** (« modid ») est crucial : il préfixe **tous** tes identifiants
> (`monmod:epee_magique`) et tes dossiers d'assets (`assets/monmod/`). Choisis-le bien, il
> ne devrait jamais changer.

---

## 2. Les entrypoints

Un **entrypoint** est une classe que le Loader **instancie et appelle** au bon moment. Les
deux principaux :

```json
"entrypoints": {
  "main": ["com.exemple.monmod.MonMod"],
  "client": ["com.exemple.monmod.MonModClient"]
}
```

| Entrypoint | Classe à implémenter | Quand / où |
|------------|----------------------|------------|
| `main` | `ModInitializer` | au démarrage, **client ET serveur** (logique commune) |
| `client` | `ClientModInitializer` | au démarrage, **client uniquement** (rendu, écrans) |
| `server` | `DedicatedServerModInitializer` | **serveur dédié** uniquement |

> 🧠 **Règle :** le contenu « gameplay » (items, blocs, commandes) va dans **`main`**.
> Le contenu « visuel » (rendu, couleurs, écrans, touches) va dans **`client`**. Mélanger
> les deux = crash sur serveur.

---

## 3. Le fichier de Mixins

Référencé par `"mixins": ["monmod.mixins.json"]`, il liste tes classes Mixin :

```json
{
  "required": true,
  "package": "com.exemple.monmod.mixin",
  "compatibilityLevel": "JAVA_21",
  "mixins": [],
  "client": [
    "ExampleClientMixin"
  ],
  "injectors": {
    "defaultRequire": 1
  }
}
```

- `package` : où se trouvent tes classes Mixin.
- `mixins` : Mixins communs (serveur/client).
- `client` : Mixins **uniquement** côté client.
- `compatibilityLevel` : **`JAVA_21`** pour 1.21.1.

> 💡 On approfondira au chapitre 13. Pour l'instant, sache simplement que ce fichier
> **déclare** tes Mixins au Loader.

---

## 4. Les Identifiers (`modid:chemin`)

En Fabric, **tout** est identifié par un **`Identifier`** au format `namespace:chemin` :

```
monmod:epee_magique        ← un item de ton mod
minecraft:diamond          ← un item vanilla
monmod:textures/...        ← une ressource
```

⚠️ **Changement 1.21 important :** on **ne** crée **plus** un Identifier avec
`new Identifier(...)` (devenu inaccessible). On utilise désormais la **fabrique** :

```java
import net.minecraft.util.Identifier;

Identifier id = Identifier.of("monmod", "epee_magique");
// Identifier.of(modid, chemin)
```

> 🧠 Le **namespace** (`monmod`) = ton modid. C'est ce qui évite les collisions entre mods
> (deux mods peuvent avoir un item « ruby » sans conflit : `modA:ruby` ≠ `modB:ruby`).

---

## 5. Organisation recommandée du projet

```
com.exemple.monmod
├── MonMod.java                 (entrypoint main : enregistrements)
├── MonModClient.java           (entrypoint client : rendu)
├── item/
│   └── ModItems.java           (déclaration des items)
├── block/
│   └── ModBlocks.java          (déclaration des blocs)
├── command/
│   └── ModCommands.java        (commandes)
├── networking/
│   └── ModPackets.java         (réseau)
└── mixin/
    └── ExampleMixin.java       (mixins)
```

> 🧠 Pattern courant : une classe **`ModXxx`** par catégorie (`ModItems`, `ModBlocks`…),
> avec une méthode `register()` appelée depuis `MonMod.onInitialize()`. Ça garde
> l'entrypoint principal propre.

---

## 6. Les dépendances (`depends`)

```json
"depends": {
  "fabricloader": ">=0.18.2",
  "minecraft": "~1.21.1",
  "java": ">=21",
  "fabric-api": "*"
}
```

- `~1.21.1` = compatible 1.21.x.
- `*` = n'importe quelle version.
- Si une dépendance `depends` manque, le mod **refuse de se charger** (message clair au
  démarrage). Utilise `recommends` ou `suggests` pour des dépendances facultatives.

---

## 🧠 Ce qu'il faut retenir

- **`fabric.mod.json`** = manifeste obligatoire : `id`, `entrypoints`, `depends`, `mixins`.
- Le **`id`** (modid) préfixe tous tes identifiants et dossiers d'assets.
- **Entrypoints :** `main` (`ModInitializer`, commun), `client` (`ClientModInitializer`, rendu).
- En 1.21, crée les identifiants avec **`Identifier.of(modid, chemin)`**.
- Organise en classes `ModItems`, `ModBlocks`… appelées depuis l'entrypoint.

---

[⬅️ Précédent](./01-environnement.md) | [Sommaire](./README.md) | [Suivant : Ton premier mod ➡️](./03-premier-mod.md)
