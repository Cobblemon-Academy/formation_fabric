# Chapitre 06 — Créer des blocs

[⬅️ Précédent](./05-items.md) | [Sommaire](./README.md) | [Suivant ➡️](./07-groupes-creatifs.md)

---

## 🎯 Objectifs

- Enregistrer un bloc **et** son `BlockItem`.
- Configurer les propriétés du bloc (dureté, son, lumière).
- Comprendre le lien bloc ↔ item.
- Aperçu des blocs avec état et BlockEntity.

---

## 1. Un bloc = deux enregistrements

Un bloc, c'est en réalité **deux** choses à enregistrer :
1. le **`Block`** (l'objet dans le monde), dans `Registries.BLOCK` ;
2. son **`BlockItem`** (l'item qu'on tient et qu'on pose), dans `Registries.ITEM`.

Sans le `BlockItem`, ton bloc existerait dans le monde mais serait **impossible à obtenir**
dans l'inventaire.

---

## 2. Enregistrer un bloc simple

```java
package com.exemple.monmod.block;

import com.exemple.monmod.MonMod;
import net.minecraft.block.AbstractBlock;
import net.minecraft.block.Block;
import net.minecraft.block.Blocks;
import net.minecraft.item.BlockItem;
import net.minecraft.item.Item;
import net.minecraft.registry.Registry;
import net.minecraft.registry.Registries;
import net.minecraft.sound.BlockSoundGroup;

public class ModBlocks {

    public static final Block BLOC_DE_RUBIS = registrer("bloc_de_rubis",
            new Block(AbstractBlock.Settings.create()
                    .strength(5.0f, 6.0f)             // dureté, résistance
                    .sounds(BlockSoundGroup.METAL)
                    .requiresTool()));                // nécessite le bon outil

    // Enregistre le bloc PUIS son BlockItem
    private static Block registrer(String nom, Block bloc) {
        Block enregistre = Registry.register(Registries.BLOCK, MonMod.id(nom), bloc);
        Registry.register(Registries.ITEM, MonMod.id(nom),
                new BlockItem(enregistre, new Item.Settings()));
        return enregistre;
    }

    public static void register() {
        MonMod.LOGGER.info("Enregistrement des blocs de MonMod");
    }
}
```

Et dans `onInitialize` :

```java
ModBlocks.register();
```

> 🧠 La méthode `registrer` fait les **deux** enregistrements d'un coup (bloc + item),
> avec le **même identifiant** `monmod:bloc_de_rubis`. C'est l'idiome standard.

---

## 3. Les `AbstractBlock.Settings`

Elles configurent le comportement physique du bloc :

```java
AbstractBlock.Settings.create()
    .strength(3.0f, 3.0f)              // dureté (temps de minage), résistance (explosions)
    .sounds(BlockSoundGroup.STONE)     // son en marchant/cassant
    .requiresTool()                    // ne lâche rien sans le bon outil
    .luminance(state -> 15)            // émet de la lumière (0 à 15)
    .slipperiness(0.98f)               // glissant (comme la glace)
    .nonOpaque()                       // laisse passer la lumière (verre)
```

Astuce : **copier** les réglages d'un bloc vanilla existant :

```java
new Block(AbstractBlock.Settings.copy(Blocks.IRON_BLOCK))
```

---

## 4. Un bloc lumineux

```java
public static final Block LAMPE_RUBIS = registrer("lampe_rubis",
        new Block(AbstractBlock.Settings.create()
                .strength(0.5f)
                .luminance(state -> 15)            // pleine lumière
                .sounds(BlockSoundGroup.GLASS)));
```

> 💡 `luminance` prend une **fonction** de l'état du bloc : on peut faire varier la lumière
> selon une propriété (ex. allumé/éteint). Ici on renvoie toujours 15.

---

## 5. Le rendu (rappel)

Comme les items, ton bloc apparaîtra **rose/noir** tant que tu n'as pas fourni :
- un **blockstate** (`assets/monmod/blockstates/bloc_de_rubis.json`),
- un **modèle de bloc** (`assets/monmod/models/block/...`),
- un **modèle d'item** (`assets/monmod/models/item/...`),
- une **texture** et la **traduction**.

Tout ça est détaillé au **chapitre 08**.

---

## 6. Blocs transparents : la couche de rendu (client)

Pour un bloc semi-transparent (verre, feuillage), il faut indiquer la **couche de rendu**,
**côté client** :

```java
// Dans MonModClient.onInitializeClient()
BlockRenderLayerMap.INSTANCE.putBlock(ModBlocks.LAMPE_RUBIS, RenderLayer.getCutout());
```

> ⚠️ Ceci est du code **client** (rendu) → dans `onInitializeClient`, jamais dans
> `onInitialize`. C'est un exemple typique de la séparation client/serveur.

---

## 7. Aperçu : blocs avec état et BlockEntity

Pour aller plus loin (hors de ce chapitre) :
- **Blocs avec propriétés** (`BooleanProperty`, orientation `FACING`…) : un bloc qui change
  d'apparence/état (levier, four allumé…).
- **BlockEntity** : un bloc qui **stocke des données** ou a une **logique** (coffre, four,
  machines). Il combine un `Block`, un `BlockEntityType` enregistré, et une classe
  `BlockEntity`.

Ce sont des sujets riches ; le principe d'**enregistrement** reste toujours le même.

---

## 📝 Exercices

1. Crée un `bloc_de_rubis` minable seulement à la pioche (`requiresTool`), son métal.
2. Crée une `lampe_rubis` qui émet de la lumière (luminance 15).
3. Crée un bloc `nuage` non opaque et « glissant », et configure sa couche de rendu cutout
   côté client.
4. Crée un bloc en **copiant** les réglages de l'obsidienne (`Settings.copy(Blocks.OBSIDIAN)`).

---

## 🧠 Ce qu'il faut retenir

- Un bloc = enregistrer le **`Block`** (dans `BLOCK`) **ET** son **`BlockItem`** (dans `ITEM`).
- Les **`AbstractBlock.Settings`** définissent dureté, son, lumière, outil requis…
- `Settings.copy(BlocVanilla)` réutilise des réglages existants.
- Le **rendu** (couche transparente) se règle **côté client** (`onInitializeClient`).
- BlockEntity et blocs à état suivent le même principe d'enregistrement (sujets avancés).

---

[⬅️ Précédent](./05-items.md) | [Sommaire](./README.md) | [Suivant : Groupes créatifs ➡️](./07-groupes-creatifs.md)
