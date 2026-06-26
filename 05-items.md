# Chapitre 05 — Créer des items

[⬅️ Précédent](./04-registres.md) | [Sommaire](./README.md) | [Suivant ➡️](./06-blocs.md)

---

## 🎯 Objectifs

- Enregistrer un item custom.
- Configurer ses **`Item.Settings`** (pile max, durabilité…).
- Créer un item de **nourriture**.
- Créer une classe d'item au comportement personnalisé.

---

## 1. Enregistrer un item simple

On regroupe les items dans une classe `ModItems` (idiome du chapitre 04) :

```java
package com.exemple.monmod.item;

import com.exemple.monmod.MonMod;
import net.minecraft.item.Item;
import net.minecraft.registry.Registry;
import net.minecraft.registry.Registries;

public class ModItems {

    // Un item tout simple
    public static final Item RUBY = registrer("ruby",
            new Item(new Item.Settings()));

    // Méthode utilitaire d'enregistrement
    private static Item registrer(String nom, Item item) {
        return Registry.register(Registries.ITEM, MonMod.id(nom), item);
    }

    // Appelée depuis onInitialize() pour forcer le chargement
    public static void register() {
        MonMod.LOGGER.info("Enregistrement des items de MonMod");
    }
}
```

Et dans l'entrypoint :

```java
@Override
public void onInitialize() {
    ModItems.register();
}
```

> 🟣 **Note 1.21.1 → 1.21.2+ :** depuis 1.21.2, `Item.Settings` exige une
> **`registryKey(...)`**. En **1.21.1**, `new Item(new Item.Settings())` suffit. Si tu
> montes de version plus tard, tu devras ajouter la clé de registre — le compilateur te
> le signalera.

À ce stade, lance `runClient` : l'item `monmod:ruby` **existe** (donne-le avec
`/give @s monmod:ruby`), mais il apparaît en **rose/noir** (texture manquante) et sans nom
correct. On règle ça au chapitre 08 (ressources).

---

## 2. Configurer l'item avec `Item.Settings`

Les **`Item.Settings`** définissent les propriétés de l'item :

```java
new Item.Settings()
    .maxCount(16)            // taille de pile max (défaut 64)
    .maxDamage(250)          // durabilité (en fait un outil) — incompatible avec maxCount
    .fireproof()             // résiste au feu/lave (comme le netherite)
    .rarity(Rarity.EPIC)     // couleur du nom (COMMON, UNCOMMON, RARE, EPIC)
```

Exemples :

```java
// Item non empilable, rare
public static final Item AMULETTE = registrer("amulette",
        new Item(new Item.Settings().maxCount(1).rarity(Rarity.RARE)));

// Item qui résiste à la lave
public static final Item LINGOT_IGNIFUGE = registrer("lingot_ignifuge",
        new Item(new Item.Settings().fireproof()));
```

> ⚠️ `maxCount` et `maxDamage` sont **incompatibles** : un item avec durabilité ne
> s'empile pas (max 1). Le jeu lèvera une erreur si tu mets les deux.

---

## 3. Un item de nourriture

On attache un `FoodComponent` via les settings :

```java
import net.minecraft.component.type.FoodComponent;
import net.minecraft.component.type.FoodComponents;

// Avec un composant personnalisé
public static final Item FRUIT_MAGIQUE = registrer("fruit_magique",
        new Item(new Item.Settings().food(
            new FoodComponent.Builder()
                .nutrition(4)              // points de faim restaurés
                .saturationModifier(0.3f)  // saturation
                .alwaysEdible()            // mangeable même rassasié
                .build())));
```

> 🟣 En 1.21, les **effets** appliqués en mangeant (ex. Régénération) ne se mettent plus
> directement dans le `FoodComponent` mais via le composant **`CONSUMABLE`**
> (`ConsumableComponent`). Pour rester simple, ce chapitre se limite à la nutrition ;
> l'ajout d'effets de consommation est un sujet avancé propre à 1.21.

---

## 4. Un item au comportement personnalisé

Pour un item qui **fait quelque chose** (clic droit), crée une sous-classe d'`Item` et
redéfinis `use` :

```java
package com.exemple.monmod.item;

import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.item.Item;
import net.minecraft.item.ItemStack;
import net.minecraft.sound.SoundEvents;
import net.minecraft.util.Hand;
import net.minecraft.util.TypedActionResult;
import net.minecraft.world.World;

public class BatonFoudreItem extends Item {

    public BatonFoudreItem(Settings settings) {
        super(settings);
    }

    @Override
    public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
        if (!world.isClient()) {   // exécuter la logique côté SERVEUR seulement
            // jouer un son
            world.playSound(null, user.getBlockPos(),
                    SoundEvents.ENTITY_LIGHTNING_BOLT_THUNDER,
                    user.getSoundCategory(), 1f, 1f);
            // (frapper la foudre serait fait ici, cf. chapitre 09/12)
        }
        return TypedActionResult.success(user.getStackInHand(hand));
    }
}
```

Enregistrement :

```java
public static final Item BATON_FOUDRE = registrer("baton_foudre",
        new BatonFoudreItem(new Item.Settings().maxCount(1)));
```

> 🧠 **`world.isClient()`** est fondamental. `use` est appelé **des deux côtés** (client
> ET serveur). On encadre la **logique** (modifier le monde) par `if (!world.isClient())`
> pour ne l'exécuter qu'**une fois**, côté serveur. C'est l'équivalent Fabric du
> « côté serveur » des plugins.

---

## 5. `TypedActionResult` : le retour de `use`

| Valeur | Sens |
|--------|------|
| `success(stack)` | l'action a réussi (anime la main) |
| `consume(stack)` | réussi, sans animation de balancement |
| `fail(stack)` | échec (rien ne se passe) |
| `pass(stack)` | « je ne gère pas », laisse le jeu continuer |

---

## 6. Outils et armes (aperçu)

Les outils utilisent des classes dédiées (`SwordItem`, `PickaxeItem`…) avec un
**`ToolMaterial`**. C'est plus avancé (matériau custom, niveaux de minage), mais le
principe d'enregistrement reste **identique** :

```java
// Conceptuel — un ToolMaterial custom est requis
public static final Item EPEE_RUBIS = registrer("epee_rubis",
        new SwordItem(MonMaterial.RUBIS, new Item.Settings()));
```

---

## 📝 Exercices

1. Enregistre trois items : `ruby`, `lingot_acier`, `poussiere_magique`.
2. Crée un item `coeur_concentre` non empilable (`maxCount(1)`) et de rareté `EPIC`.
3. Crée un item de nourriture `baie_dorée` qui restaure 6 points de faim et est toujours
   mangeable.
4. Crée un item `baton_son` qui, au clic droit, joue un son côté serveur.

---

## 🧠 Ce qu'il faut retenir

- Un item s'enregistre via `Registry.register(Registries.ITEM, id, new Item(settings))`.
- Les **`Item.Settings`** configurent pile max, durabilité, rareté, ignifuge, nourriture…
- `maxCount` et `maxDamage` sont **incompatibles**.
- Pour un comportement, sous-classe `Item` et redéfinis **`use`**, en encadrant la logique par **`!world.isClient()`**.
- En **1.21.1** : `new Item(new Item.Settings())` ; en 1.21.2+, une `registryKey` devient requise.

---

[⬅️ Précédent](./04-registres.md) | [Sommaire](./README.md) | [Suivant : Créer des blocs ➡️](./06-blocs.md)
