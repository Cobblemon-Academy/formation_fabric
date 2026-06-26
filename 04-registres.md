# Chapitre 04 — Le système de registres

[⬅️ Précédent](./03-premier-mod.md) | [Sommaire](./README.md) | [Suivant ➡️](./05-items.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est un **registre** (registry) dans Minecraft.
- Utiliser `Registry.register(...)` et `Registries`.
- Créer des `Identifier` (1.21).
- Comprendre le moment et l'ordre d'enregistrement.

---

## 1. C'est quoi un registre ?

Minecraft tient des **catalogues** de tout ce qui existe : items, blocs, entités, effets,
sons… Ce sont les **registres** (*registries*). Pour ajouter du contenu, tu dois
**enregistrer** ton objet dans le bon registre, sous un **identifiant unique**.

```
Registries.ITEM   →  catalogue de tous les items   (minecraft:diamond, monmod:ruby…)
Registries.BLOCK  →  catalogue de tous les blocs
Registries.ENTITY_TYPE, SOUND_EVENT, ITEM_GROUP, ...
```

> 🧠 Tant qu'un objet n'est **pas enregistré**, il **n'existe pas** pour le jeu. C'est la
> grande différence avec un plugin Spigot où l'on manipule des objets déjà existants.

---

## 2. La méthode `Registry.register`

La fonction centrale :

```java
import net.minecraft.registry.Registry;
import net.minecraft.registry.Registries;
import net.minecraft.util.Identifier;

Registry.register(
    Registries.ITEM,                          // dans QUEL registre
    Identifier.of("monmod", "ruby"),          // sous QUEL identifiant
    monObjetItem                              // QUOI enregistrer
);
```

Les trois ingrédients **toujours** présents :
1. le **registre** cible (`Registries.ITEM`, `Registries.BLOCK`…),
2. l'**identifiant** (`Identifier.of(modid, nom)`),
3. l'**objet** à enregistrer.

`register(...)` **renvoie** l'objet enregistré, ce qui permet de l'affecter à une
constante :

```java
public static final Item RUBY = Registry.register(
        Registries.ITEM, Identifier.of("monmod", "ruby"),
        new Item(new Item.Settings()));
```

---

## 3. Les Identifiers en 1.21

⚠️ Rappel du chapitre 02 : en 1.21, on crée un identifiant avec **`Identifier.of(...)`** :

```java
Identifier.of("monmod", "ruby");      // monmod:ruby
Identifier.of("minecraft", "stone");  // minecraft:stone
```

Astuce : crée une méthode utilitaire dans ta classe principale pour éviter de répéter le
modid :

```java
public class MonMod implements ModInitializer {
    public static final String MOD_ID = "monmod";

    public static Identifier id(String chemin) {
        return Identifier.of(MOD_ID, chemin);
    }
}
```

Usage : `MonMod.id("ruby")` → `monmod:ruby`. Plus court et sans risque de faute.

---

## 4. Le bon moment pour enregistrer

Les enregistrements se font **pendant `onInitialize()`**, c'est-à-dire **tôt** au
démarrage. Plus précisément, ils doivent être faits **avant** que le jeu ne « gèle » les
registres (juste avant l'arrivée en jeu).

```java
@Override
public void onInitialize() {
    ModItems.register();    // enregistre tous les items
    ModBlocks.register();   // enregistre tous les blocs
}
```

> ⚠️ **N'enregistre jamais** d'item/bloc « à chaud » pendant une partie : les registres
> sont **figés** une fois le jeu lancé. Tout doit être déclaré à l'initialisation.

---

## 5. Le piège du chargement de classe

Un piège subtil en Java : les `static final` d'une classe ne sont initialisés que lorsque
la classe est **chargée**. Si personne ne « touche » `ModItems`, ses items ne s'enregistrent
pas !

```java
public class ModItems {
    public static final Item RUBY = Registry.register(/* ... */);

    // Cette méthode force le chargement de la classe (et donc des static)
    public static void register() {
        MonMod.LOGGER.info("Items enregistrés.");
    }
}
```

En appelant `ModItems.register()` depuis `onInitialize()`, la classe `ModItems` est
**chargée**, ce qui déclenche l'initialisation de **tous** ses champs `static` (les
enregistrements). La méthode peut être quasi vide : son simple appel suffit.

> 🧠 C'est un idiome **très courant** en Fabric. Retiens-le : une classe `ModXxx` avec des
> `static final` enregistrés + une méthode `register()` appelée à l'init pour forcer le
> chargement.

---

## 6. Explorer les registres

Tu peux parcourir un registre, par exemple pour lister tous les items :

```java
for (Item item : Registries.ITEM) {
    Identifier id = Registries.ITEM.getId(item);
    MonMod.LOGGER.info("Item connu : {}", id);
}

// Récupérer un objet par son identifiant
Item diamant = Registries.ITEM.get(Identifier.of("minecraft", "diamond"));
```

---

## 📝 Exercices

1. Ajoute la méthode utilitaire `MonMod.id(String)` et utilise-la.
2. Crée une classe `ModItems` avec un item `RUBY` enregistré et une méthode `register()`
   appelée depuis `onInitialize`. Vérifie le log « Items enregistrés. ».
3. Dans `onInitialize`, après les enregistrements, affiche le nombre total d'items connus
   (`Registries.ITEM`).

---

## 🧠 Ce qu'il faut retenir

- Un **registre** est un catalogue (`Registries.ITEM`, `BLOCK`…) ; rien n'existe sans y être **enregistré**.
- `Registry.register(registre, identifiant, objet)` est la méthode centrale (elle renvoie l'objet).
- En 1.21 : **`Identifier.of(modid, chemin)`**.
- Enregistre **pendant `onInitialize`** ; les registres se figent ensuite.
- Idiome clé : classe `ModXxx` avec `static final` + méthode **`register()`** pour forcer le chargement.

---

[⬅️ Précédent](./03-premier-mod.md) | [Sommaire](./README.md) | [Suivant : Créer des items ➡️](./05-items.md)
