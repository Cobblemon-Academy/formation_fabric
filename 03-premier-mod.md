# Chapitre 03 — Ton premier mod

[⬅️ Précédent](./02-anatomie-mod.md) | [Sommaire](./README.md) | [Suivant ➡️](./04-registres.md)

---

## 🎯 Objectifs

- Écrire l'entrypoint principal (`ModInitializer`).
- Utiliser un **logger** correctement.
- Comprendre `onInitialize` et `onInitializeClient`.
- Lancer et vérifier le mod.

---

## 1. L'entrypoint principal

La classe déclarée dans `"main"` doit implémenter **`ModInitializer`** et sa méthode
`onInitialize()`. C'est ton point de départ, appelé **au démarrage du jeu**.

```java
package com.exemple.monmod;

import net.fabricmc.api.ModInitializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MonMod implements ModInitializer {

    // L'identifiant du mod, réutilisé partout
    public static final String MOD_ID = "monmod";

    // Le logger (SLF4J, fourni par le loader)
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);

    @Override
    public void onInitialize() {
        // Appelé au démarrage, côté client ET serveur
        LOGGER.info("MonMod s'initialise !");
    }
}
```

Points clés :
- `MOD_ID` en constante : on le réutilisera **partout** (registres, identifiants).
- Le **logger** vient de **SLF4J** (`org.slf4j.Logger`), pas de `System.out`.
- `onInitialize()` s'exécute **tôt**, avant que le monde existe : on y fait surtout des
  **enregistrements** (items, blocs, events…), pas d'actions sur le monde.

> 🧠 Contrairement à Spigot où `onEnable` peut déjà toucher au serveur, ici
> `onInitialize` sert à **déclarer** ton contenu au jeu. Le monde n'est pas encore chargé.

---

## 2. L'entrypoint client

La classe déclarée dans `"client"` implémente **`ClientModInitializer`** :

```java
package com.exemple.monmod;

import net.fabricmc.api.ClientModInitializer;

public class MonModClient implements ClientModInitializer {

    @Override
    public void onInitializeClient() {
        // Appelé au démarrage, côté CLIENT uniquement
        MonMod.LOGGER.info("MonMod (client) s'initialise !");
        // Ici : rendu des blocs, couleurs, écrans, raccourcis clavier...
    }
}
```

> ⚠️ Tout ce qui touche au **rendu** ou à `MinecraftClient` doit aller **ici**, jamais dans
> `onInitialize()`. Sinon, un serveur dédié (sans rendu) **crasherait**.

---

## 3. Le logger SLF4J

```java
MonMod.LOGGER.info("Information");
MonMod.LOGGER.warn("Avertissement");
MonMod.LOGGER.error("Erreur");
MonMod.LOGGER.debug("Détail de débogage");

// Avec des paramètres ({} est remplacé)
LOGGER.info("Item {} enregistré avec succès", "epee_magique");
```

> 💡 La syntaxe `{}` de SLF4J évite la concaténation et n'évalue les arguments que si
> nécessaire. Préfère `LOGGER.info("x = {}", x)` à `LOGGER.info("x = " + x)`.

---

## 4. Lancer et vérifier

```bash
./gradlew runClient
```

Dans la console de lancement, cherche tes messages :
```
[main/INFO] (monmod) MonMod s'initialise !
[Render thread/INFO] (monmod) MonMod (client) s'initialise !
```

✅ Si tu vois les deux lignes, ton mod est chargé côté serveur **et** client.

Vérifie aussi dans le menu **Mods** du jeu (si Fabric API + Mod Menu installés) que
« Mon Mod » apparaît.

---

## 5. Un `onInitialize` bien organisé (aperçu)

Au fil de la formation, ton entrypoint ressemblera à ça — un **chef d'orchestre** qui
délègue :

```java
@Override
public void onInitialize() {
    LOGGER.info("Initialisation de MonMod...");

    ModItems.register();        // chapitre 05
    ModBlocks.register();       // chapitre 06
    ModItemGroups.register();   // chapitre 07
    ModCommands.register();     // chapitre 10
    ModNetworking.register();   // chapitre 12

    LOGGER.info("MonMod prêt !");
}
```

Chaque `register()` est une méthode statique dans sa classe dédiée. Tout sera détaillé.

---

## 6. Différence avec Spigot (si tu viens de là)

| | Spigot | Fabric |
|---|--------|--------|
| Point d'entrée | `onEnable()` | `onInitialize()` |
| Quand | serveur démarré | jeu en cours de chargement |
| On y fait | enregistrer commandes/listeners | **déclarer** items/blocs/events |
| Le monde existe ? | oui | **non** (pas encore) |
| Côtés | serveur seul | client **et** serveur séparés |

> 🧠 Le gros changement mental : en Fabric, `onInitialize` **déclare** ton contenu au jeu.
> Les actions sur le monde se feront plus tard, via des **événements** (chapitre 09).

---

## 📝 Exercices

1. Affiche dans `onInitialize` un message contenant le `MOD_ID` via SLF4J avec `{}`.
2. Ajoute un message différent dans `onInitializeClient` et vérifie l'ordre des logs.
3. Crée une méthode statique `register()` vide dans une classe `ModItems` et appelle-la
   depuis `onInitialize` (prépare le chapitre 05).

---

## 🧠 Ce qu'il faut retenir

- L'entrypoint `main` implémente **`ModInitializer`** → `onInitialize()`.
- L'entrypoint `client` implémente **`ClientModInitializer`** → `onInitializeClient()`.
- Utilise le **logger SLF4J** (`LOGGER.info("...", arg)`), jamais `System.out`.
- `onInitialize` sert à **déclarer** du contenu (le monde n'existe pas encore).
- Garde une constante **`MOD_ID`** et délègue à des méthodes `register()`.

---

[⬅️ Précédent](./02-anatomie-mod.md) | [Sommaire](./README.md) | [Suivant : Le système de registres ➡️](./04-registres.md)
