# Chapitre 07 — Les groupes créatifs (onglets)

[⬅️ Précédent](./06-blocs.md) | [Sommaire](./README.md) | [Suivant ➡️](./08-ressources.md)

---

## 🎯 Objectifs

- Ajouter ses items à un onglet existant.
- Créer son **propre onglet** créatif.
- Comprendre `ItemGroupEvents`.

---

## 1. Le problème

Tes items existent (`/give` fonctionne), mais ils n'apparaissent dans **aucun onglet** de
l'inventaire créatif. Il faut les **ajouter** à un groupe (`ItemGroup`).

Depuis 1.19.3, on n'ajoute plus les items au groupe à la création : on utilise un
**événement** de la Fabric API, `ItemGroupEvents`.

---

## 2. Ajouter à un onglet existant

```java
import net.fabricmc.fabric.api.itemgroup.v1.ItemGroupEvents;
import net.minecraft.item.ItemGroups;

public class ModItems {
    // ... tes items ...

    public static void register() {
        // Ajouter RUBY à l'onglet "Ingrédients"
        ItemGroupEvents.modifyEntriesEvent(ItemGroups.INGREDIENTS)
                .register(entries -> {
                    entries.add(RUBY);
                    entries.add(AMULETTE);
                });
    }
}
```

Quelques onglets vanilla (`ItemGroups`) :

| Constante | Onglet |
|-----------|--------|
| `ItemGroups.INGREDIENTS` | Ingrédients |
| `ItemGroups.TOOLS` | Outils |
| `ItemGroups.COMBAT` | Combat |
| `ItemGroups.FOOD_AND_DRINK` | Nourriture |
| `ItemGroups.BUILDING_BLOCKS` | Blocs de construction |
| `ItemGroups.NATURAL` | Blocs naturels |

> 🧠 `modifyEntriesEvent(groupe)` te donne un callback où tu **ajoutes** tes entrées avec
> `entries.add(...)`. Pratique pour ranger tes items dans les onglets logiques.

---

## 3. Créer son propre onglet

Pour regrouper tout ton mod dans un onglet dédié, enregistre un nouvel `ItemGroup` :

```java
package com.exemple.monmod.item;

import com.exemple.monmod.MonMod;
import net.fabricmc.fabric.api.itemgroup.v1.FabricItemGroup;
import net.minecraft.item.ItemGroup;
import net.minecraft.item.ItemStack;
import net.minecraft.registry.Registry;
import net.minecraft.registry.Registries;
import net.minecraft.text.Text;

public class ModItemGroups {

    public static final ItemGroup MONMOD_GROUP = Registry.register(
            Registries.ITEM_GROUP,
            MonMod.id("general"),
            FabricItemGroup.builder()
                    .icon(() -> new ItemStack(ModItems.RUBY))      // icône de l'onglet
                    .displayName(Text.translatable("itemgroup.monmod.general"))
                    .entries((context, entries) -> {
                        // Les items affichés dans CET onglet
                        entries.add(ModItems.RUBY);
                        entries.add(ModItems.AMULETTE);
                        entries.add(ModItems.BATON_FOUDRE);
                        entries.add(ModBlocks.BLOC_DE_RUBIS);
                    })
                    .build());

    public static void register() {
        MonMod.LOGGER.info("Onglet créatif enregistré.");
    }
}
```

Appelle `ModItemGroups.register()` dans `onInitialize()` (**après** `ModItems`/`ModBlocks`,
car l'onglet référence leurs items).

---

## 4. Le nom de l'onglet (traduction)

`Text.translatable("itemgroup.monmod.general")` référence une **clé de traduction**. Tu
dois la définir dans ton fichier de langue (chapitre 08) :

```json
// assets/monmod/lang/fr_fr.json
{
  "itemgroup.monmod.general": "Mon Mod"
}
```

> 💡 On utilise toujours `Text.translatable(cle)` plutôt qu'un texte en dur : ça permet de
> **traduire** ton mod dans toutes les langues. On détaille au chapitre suivant.

---

## 5. Ordre d'appel important

```java
@Override
public void onInitialize() {
    ModItems.register();       // 1. d'abord les items
    ModBlocks.register();      // 2. puis les blocs
    ModItemGroups.register();  // 3. enfin les onglets (qui référencent les deux)
}
```

> ⚠️ Si tu enregistres l'onglet **avant** les items, tu obtiendras des `null` ou un crash :
> l'onglet a besoin que les items existent déjà.

---

## 📝 Exercices

1. Ajoute tes items du chapitre 05 à l'onglet `INGREDIENTS`.
2. Crée un onglet `monmod:general` avec une icône, un nom traduit, et tous tes items/blocs.
3. Vérifie en jeu (`runClient`) que l'onglet apparaît avec ton contenu.
4. Ajoute un bloc à l'onglet `BUILDING_BLOCKS` en plus de ton onglet custom.

---

## 🧠 Ce qu'il faut retenir

- Ajouter à un onglet existant : **`ItemGroupEvents.modifyEntriesEvent(groupe)`** + `entries.add(...)`.
- Créer un onglet : `Registry.register(Registries.ITEM_GROUP, id, FabricItemGroup.builder()...)`.
- Le nom passe par **`Text.translatable(cle)`** (à définir dans le fichier de langue).
- Enregistre les onglets **après** les items/blocs qu'ils référencent.

---

[⬅️ Précédent](./06-blocs.md) | [Sommaire](./README.md) | [Suivant : Les ressources ➡️](./08-ressources.md)
