# Chapitre 14 — La génération de données (datagen)

[⬅️ Précédent](./13-mixins.md) | [Sommaire](./README.md) | [Suivant ➡️](./15-projet-final.md)

---

## 🎯 Objectifs

- Comprendre l'intérêt du **datagen**.
- Configurer la datagen Fabric.
- Générer modèles, langues, recettes, tags et loot tables.

---

## 1. Pourquoi générer les données ?

Au chapitre 08, on a écrit **à la main** les JSON de modèles, blockstates, traductions…
C'est **fastidieux et source d'erreurs** dès qu'on a beaucoup d'items/blocs.

Le **datagen** (*data generation*) **génère automatiquement** ces fichiers à partir de code
Java. Tu décris une fois en Java, et une tâche Gradle produit tous les JSON.

> 🧠 Avantages : moins d'erreurs de frappe, cohérence garantie, refactoring facile. La
> plupart des mods sérieux utilisent le datagen.

---

## 2. Activer la datagen

Dans `build.gradle`, active le datagen de Loom :

```groovy
loom {
    runs {
        datagen {
            inherit server
            name "Data Generation"
            vmArg "-Dfabric-api.datagen"
            vmArg "-Dfabric-api.datagen.output-dir=${file("src/main/generated")}"
            vmArg "-Dfabric-api.datagen.modid=monmod"
            runDir "build/datagen"
        }
    }
}

sourceSets {
    main {
        resources {
            srcDirs += [ "src/main/generated" ]
        }
    }
}
```

> 💡 Le générateur du template Fabric propose souvent une **case « datagen »** qui met tout
> ça en place automatiquement. Sinon, ce bloc le configure.

---

## 3. L'entrypoint de datagen

Crée une classe `DataGenerator` et déclare-la comme entrypoint **`fabric-datagen`** dans
`fabric.mod.json` :

```json
"entrypoints": {
  "main": ["com.exemple.monmod.MonMod"],
  "client": ["com.exemple.monmod.MonModClient"],
  "fabric-datagen": ["com.exemple.monmod.datagen.MonModDataGenerator"]
}
```

```java
package com.exemple.monmod.datagen;

import net.fabricmc.fabric.api.datagen.v1.DataGeneratorEntrypoint;
import net.fabricmc.fabric.api.datagen.v1.FabricDataGenerator;

public class MonModDataGenerator implements DataGeneratorEntrypoint {
    @Override
    public void onInitializeDataGenerator(FabricDataGenerator generator) {
        FabricDataGenerator.Pack pack = generator.createPack();

        pack.addProvider(ModModelProvider::new);
        pack.addProvider(ModLanguageProvider::new);
        pack.addProvider(ModRecipeProvider::new);
        pack.addProvider(ModLootTableProvider::new);
    }
}
```

Chaque **provider** génère un type de ressource.

---

## 4. Générer les modèles

```java
import net.fabricmc.fabric.api.datagen.v1.provider.FabricModelProvider;
import net.minecraft.data.client.*;

public class ModModelProvider extends FabricModelProvider {
    public ModModelProvider(FabricDataOutput output) { super(output); }

    @Override
    public void generateBlockStateModels(BlockStateModelGenerator gen) {
        // Bloc cube simple → génère blockstate + modèle de bloc + modèle d'item
        gen.registerSimpleCubeAll(ModBlocks.BLOC_DE_RUBIS);
    }

    @Override
    public void generateItemModels(ItemModelGenerator gen) {
        // Item plat → génère models/item/ruby.json
        gen.register(ModItems.RUBY, Models.GENERATED);
    }
}
```

> 🧠 `registerSimpleCubeAll` produit **les 3 JSON** d'un bloc cube d'un coup. Plus besoin
> d'écrire blockstate + modèles à la main (chapitre 08) ! Il reste juste à fournir la
> **texture** PNG.

---

## 5. Générer les traductions

```java
import net.fabricmc.fabric.api.datagen.v1.provider.FabricLanguageProvider;

public class ModLanguageProvider extends FabricLanguageProvider {
    public ModLanguageProvider(FabricDataOutput output) {
        super(output, "fr_fr");   // la langue générée
    }

    @Override
    public void generateTranslations(RegistryWrapper.WrapperLookup lookup,
                                     TranslationBuilder builder) {
        builder.add(ModItems.RUBY, "Rubis");
        builder.add(ModBlocks.BLOC_DE_RUBIS, "Bloc de rubis");
        builder.add("itemgroup.monmod.general", "Mon Mod");
    }
}
```

---

## 6. Générer une recette

```java
import net.fabricmc.fabric.api.datagen.v1.provider.FabricRecipeProvider;
import net.minecraft.data.recipe.*;
import net.minecraft.recipe.book.RecipeCategory;

public class ModRecipeProvider extends FabricRecipeProvider {
    public ModRecipeProvider(FabricDataOutput output, CompletableFuture<...> lookup) {
        super(output, lookup);
    }

    @Override
    public void generate(RecipeExporter exporter) {
        // 9 rubis → 1 bloc de rubis
        ShapedRecipeJsonBuilder.create(RecipeCategory.BUILDING_BLOCKS, ModBlocks.BLOC_DE_RUBIS)
            .pattern("RRR")
            .pattern("RRR")
            .pattern("RRR")
            .input('R', ModItems.RUBY)
            .criterion(hasItem(ModItems.RUBY), conditionsFromItem(ModItems.RUBY))
            .offerTo(exporter);
    }
}
```

> 💡 La signature exacte des providers (paramètres `CompletableFuture`…) varie légèrement
> entre versions de la Fabric API. Réfère-toi à l'auto-complétion et à la version exacte de
> ta Fabric API pour 1.21.1.

---

## 7. Tags et loot tables (aperçu)

- **Tags** : regrouper des blocs/items (`#monmod:minerais`) pour des recettes, du minage,
  des comportements. Provider `FabricTagProvider`.
- **Loot tables** : ce qu'un bloc **lâche** quand on le casse (sans table, ton bloc ne
  drope rien !). Provider `FabricBlockLootTableProvider`.

```java
// Loot : le bloc se drope lui-même
@Override
public void generate() {
    addDrop(ModBlocks.BLOC_DE_RUBIS);
}
```

> ⚠️ **Important :** sans loot table, ton bloc custom ne **lâche rien** au minage. La
> datagen de loot est donc quasi indispensable pour des blocs jouables.

---

## 8. Lancer la génération

```bash
./gradlew runDatagen
```

Les fichiers apparaissent dans `src/main/generated/`. Ils sont inclus dans le build (grâce
au `sourceSets` configuré). **Ne les édite pas à la main** : régénère-les.

> 🧠 Workflow : tu modifies le **code** des providers → `runDatagen` → les JSON sont
> régénérés → tu testes avec `runClient`.

---

## 📝 Exercices

1. Active la datagen et crée l'entrypoint `fabric-datagen`.
2. Génère automatiquement le modèle de ton `bloc_de_rubis` et de ton item `ruby`.
3. Génère les traductions françaises de tout ton contenu.
4. Ajoute une recette (9 rubis → 1 bloc) et la loot table du bloc, puis teste en jeu.

---

## 🧠 Ce qu'il faut retenir

- Le **datagen** génère les JSON (modèles, langues, recettes, tags, loot) **depuis du code Java**.
- On l'active dans `build.gradle` + un entrypoint **`fabric-datagen`** avec des **providers**.
- `registerSimpleCubeAll` / `Models.GENERATED` évitent d'écrire les modèles à la main.
- Sans **loot table**, un bloc custom ne **drope rien** : génère-la.
- `runDatagen` produit les fichiers ; ne les édite pas, **régénère-les**.

---

[⬅️ Précédent](./13-mixins.md) | [Sommaire](./README.md) | [Suivant : Projet final ➡️](./15-projet-final.md)
