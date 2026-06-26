# Chapitre 19 — BlockEntity persistant, génération de minerais & keybindings

[⬅️ Précédent](./18-ecrans-gui.md) | [🏠 Sommaire](./README.md)

> 🎓 **Chapitre avancé** en trois parties indépendantes. Chacune répond à un besoin
> concret fréquent. La **Partie A** complète le chapitre 18 (la persistance d'une GUI).

- **[Partie A](#partie-a--un-blockentity-persistant)** — Un bloc qui **stocke des données** (coffre custom persistant).
- **[Partie B](#partie-b--générer-des-minerais)** — Ajouter un **minerai** à la génération du monde.
- **[Partie C](#partie-c--les-touches-personnalisées-keybindings)** — Des **touches** clavier custom (client).

---

# Partie A — Un BlockEntity persistant

## A.1 Qu'est-ce qu'un BlockEntity ?

Un **bloc** normal n'a pas de mémoire : il ne connaît que son `BlockState`. Pour qu'un bloc
**stocke des données** (un inventaire, un compteur, du texte…), il lui faut un
**`BlockEntity`** (ce que vanilla utilise pour les coffres, fours, pancartes…).

```
Block             → l'objet "type" placé dans le monde (sans données propres)
BlockEntity       → la "mémoire" attachée à CE bloc à CETTE position
BlockEntityType   → enregistré, relie le Block à sa classe BlockEntity
```

On va créer un **coffre de rubis** : un bloc avec un inventaire de 9 slots **persistant**
(sauvegardé sur le disque). Il réutilise le `ScreenHandler` du chapitre 18.

---

## A.2 Une petite interface utilitaire : `ImplementedInventory`

Implémenter `Inventory` à la main est verbeux. La communauté Fabric utilise une interface
« copier-coller » qui fait le gros du travail à partir d'une simple liste. Crée
`ImplementedInventory.java` :

```java
package com.exemple.monmod.util;

import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.inventory.Inventory;
import net.minecraft.item.ItemStack;
import net.minecraft.util.collection.DefaultedList;

public interface ImplementedInventory extends Inventory {

    DefaultedList<ItemStack> getItems();   // la seule méthode à fournir

    static ImplementedInventory of(DefaultedList<ItemStack> items) {
        return () -> items;
    }

    @Override default int size() { return getItems().size(); }

    @Override default boolean isEmpty() {
        for (ItemStack s : getItems()) if (!s.isEmpty()) return false;
        return true;
    }

    @Override default ItemStack getStack(int slot) { return getItems().get(slot); }

    @Override default ItemStack removeStack(int slot, int amount) {
        ItemStack result = net.minecraft.inventory.Inventories
                .splitStack(getItems(), slot, amount);
        if (!result.isEmpty()) markDirty();
        return result;
    }

    @Override default ItemStack removeStack(int slot) {
        return net.minecraft.inventory.Inventories.removeStack(getItems(), slot);
    }

    @Override default void setStack(int slot, ItemStack stack) {
        getItems().set(slot, stack);
        if (stack.getCount() > stack.getMaxCount()) stack.setCount(stack.getMaxCount());
        markDirty();
    }

    @Override default void clear() { getItems().clear(); }
    @Override default void markDirty() { }
    @Override default boolean canPlayerUse(PlayerEntity player) { return true; }
}
```

> 🧠 Cette interface fournit toute la mécanique d'`Inventory`. Ta classe n'aura qu'à
> **stocker la liste** d'items et déclarer `getItems()`.

---

## A.3 La classe BlockEntity (avec persistance NBT)

```java
package com.exemple.monmod.block.entity;

import com.exemple.monmod.screen.CoffrePortableScreenHandler;
import com.exemple.monmod.util.ImplementedInventory;
import net.minecraft.block.BlockState;
import net.minecraft.block.entity.BlockEntity;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.entity.player.PlayerInventory;
import net.minecraft.inventory.Inventories;
import net.minecraft.item.ItemStack;
import net.minecraft.nbt.NbtCompound;
import net.minecraft.registry.RegistryWrapper;
import net.minecraft.screen.ScreenHandler;
import net.minecraft.screen.NamedScreenHandlerFactory;
import net.minecraft.text.Text;
import net.minecraft.util.collection.DefaultedList;
import net.minecraft.util.math.BlockPos;
import org.jetbrains.annotations.Nullable;

public class CoffreRubisBlockEntity extends BlockEntity
        implements ImplementedInventory, NamedScreenHandlerFactory {

    // L'inventaire : 9 slots, vides au départ
    private final DefaultedList<ItemStack> inventaire =
            DefaultedList.ofSize(9, ItemStack.EMPTY);

    public CoffreRubisBlockEntity(BlockPos pos, BlockState state) {
        super(ModBlockEntities.COFFRE_RUBIS, pos, state);
    }

    @Override
    public DefaultedList<ItemStack> getItems() {
        return inventaire;
    }

    // ── Sauvegarde sur le disque ──
    @Override
    protected void writeNbt(NbtCompound nbt, RegistryWrapper.WrapperLookup registries) {
        super.writeNbt(nbt, registries);
        Inventories.writeNbt(nbt, inventaire, registries);
    }

    // ── Chargement depuis le disque ──
    @Override
    protected void readNbt(NbtCompound nbt, RegistryWrapper.WrapperLookup registries) {
        super.readNbt(nbt, registries);
        Inventories.readNbt(nbt, inventaire, registries);
    }

    // ── Ouverture de l'écran (chapitre 18) ──
    @Override
    public Text getDisplayName() {
        return Text.literal("Coffre de Rubis");
    }

    @Override
    public @Nullable ScreenHandler createMenu(int syncId, PlayerInventory inv, PlayerEntity player) {
        return new CoffrePortableScreenHandler(syncId, inv, this);
    }
}
```

> ⚠️ **Sensible à la version :** depuis 1.20.5/1.21, `writeNbt`/`readNbt` reçoivent un
> **`RegistryWrapper.WrapperLookup registries`** (avant, ils n'avaient que le `NbtCompound`).
> `Inventories.writeNbt/readNbt` prennent aussi ce paramètre. Si tu vois une signature
> différente, c'est une autre version.

> 🧠 **`markDirty()` est la clé de la persistance.** Quand le contenu change, le jeu doit
> savoir qu'il faut re-sauvegarder. Notre `ImplementedInventory` appelle `markDirty()` dans
> `setStack` ; on le surcharge ci-dessous via le BlockEntity (qui le relie au monde).

Ajoute la surcharge de `markDirty` héritée du BlockEntity — en réalité `BlockEntity`
fournit déjà `markDirty()` qui notifie le monde. Notre interface a un `markDirty()` vide
par défaut ; comme `BlockEntity.markDirty()` existe aussi, **celui du BlockEntity gagne**.
Parfait : le contenu est marqué « à sauvegarder » automatiquement.

---

## A.4 Le bloc associé

Un bloc à BlockEntity hérite de **`BlockWithEntity`** :

```java
package com.exemple.monmod.block;

import com.exemple.monmod.block.entity.CoffreRubisBlockEntity;
import com.mojang.serialization.MapCodec;
import net.minecraft.block.*;
import net.minecraft.block.entity.BlockEntity;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.util.ActionResult;
import net.minecraft.util.hit.BlockHitResult;
import net.minecraft.world.World;
import org.jetbrains.annotations.Nullable;

public class CoffreRubisBlock extends BlockWithEntity {

    // 1.21 : BlockWithEntity exige un CODEC
    public static final MapCodec<CoffreRubisBlock> CODEC = createCodec(CoffreRubisBlock::new);

    public CoffreRubisBlock(Settings settings) {
        super(settings);
    }

    @Override
    protected MapCodec<? extends BlockWithEntity> getCodec() {
        return CODEC;
    }

    // Créer le BlockEntity associé
    @Override
    public @Nullable BlockEntity createBlockEntity(net.minecraft.util.math.BlockPos pos, BlockState state) {
        return new CoffreRubisBlockEntity(pos, state);
    }

    // Rendre le bloc visible (par défaut un BlockEntity est "invisible")
    @Override
    protected BlockRenderType getRenderType(BlockState state) {
        return BlockRenderType.MODEL;
    }

    // Clic droit → ouvrir l'inventaire
    @Override
    protected ActionResult onUse(BlockState state, World world, net.minecraft.util.math.BlockPos pos,
                                 PlayerEntity player, BlockHitResult hit) {
        if (!world.isClient()) {
            BlockEntity be = world.getBlockEntity(pos);
            if (be instanceof CoffreRubisBlockEntity coffre) {
                player.openHandledScreen(coffre);   // 'coffre' est un NamedScreenHandlerFactory
            }
        }
        return ActionResult.SUCCESS;
    }
}
```

> 🟣 **Sensible à la version :** la signature de `onUse` (et l'existence de `getCodec`)
> varient. En **1.21.1**, `onUse(state, world, pos, player, hit)` renvoie un `ActionResult`
> et `BlockWithEntity` impose `getCodec()`. Suis l'auto-complétion si ça diffère.

---

## A.5 Enregistrer le `BlockEntityType`

```java
package com.exemple.monmod.block.entity;

import com.exemple.monmod.MonMod;
import com.exemple.monmod.block.ModBlocks;
import net.fabricmc.fabric.api.object.builder.v1.block.entity.FabricBlockEntityTypeBuilder;
import net.minecraft.block.entity.BlockEntityType;
import net.minecraft.registry.Registries;
import net.minecraft.registry.Registry;

public class ModBlockEntities {

    public static final BlockEntityType<CoffreRubisBlockEntity> COFFRE_RUBIS =
        Registry.register(Registries.BLOCK_ENTITY_TYPE, MonMod.id("coffre_rubis"),
            FabricBlockEntityTypeBuilder.create(
                    CoffreRubisBlockEntity::new, ModBlocks.COFFRE_RUBIS).build());

    public static void register() {
        MonMod.LOGGER.info("BlockEntities enregistrés.");
    }
}
```

⚠️ **Ordre d'initialisation :** le bloc (`ModBlocks.COFFRE_RUBIS`) doit être enregistré
**avant** son BlockEntityType. Dans `onInitialize` : `ModBlocks.register()` puis
`ModBlockEntities.register()`.

> 🧠 Récap des pièces d'un BlockEntity : **Block** (`BlockWithEntity`) + **classe
> BlockEntity** (NBT + inventaire) + **BlockEntityType** enregistré. Et un `ScreenHandler`
> (ch. 18) pour l'UI. Le contenu est désormais **persistant** : pose le bloc, range des
> items, casse-le… non, garde-le, redémarre le serveur → le contenu est **toujours là**. ✅

---

# Partie B — Générer des minerais

## B.1 Le principe de la génération de monde

Ajouter un minerai à la génération naturelle se fait en **trois concepts** :

```
ConfiguredFeature  → QUOI générer (un filon de minerai, sa taille, ce qu'il remplace)
PlacedFeature      → développeOÙ / COMBIEN (hauteur, fréquence, nombre par chunk)
BiomeModification   → DANS QUELS biomes l'ajouter
```

> 🧠 En 1.21, les `ConfiguredFeature` et `PlacedFeature` vivent dans des **registres
> dynamiques** : on les définit via **datagen** (chapitre 14) ou JSON, puis on les
> **rattache** aux biomes par code avec la Fabric API.

On va générer un **minerai de rubis** dans la pierre et la deepslate.

---

## B.2 Déclarer les clés (RegistryKey)

```java
package com.exemple.monmod.world;

import com.exemple.monmod.MonMod;
import net.minecraft.registry.RegistryKey;
import net.minecraft.registry.RegistryKeys;
import net.minecraft.world.gen.feature.ConfiguredFeature;
import net.minecraft.world.gen.feature.PlacedFeature;

public class ModConfiguredFeatures {
    public static final RegistryKey<ConfiguredFeature<?, ?>> MINERAI_RUBIS =
            RegistryKey.of(RegistryKeys.CONFIGURED_FEATURE, MonMod.id("minerai_rubis"));
}

class ModPlacedFeatures {
    public static final RegistryKey<PlacedFeature> MINERAI_RUBIS_PLACED =
            RegistryKey.of(RegistryKeys.PLACED_FEATURE, MonMod.id("minerai_rubis_placed"));
}
```

---

## B.3 Définir le filon (via datagen / bootstrap)

Dans un provider de datagen (cf. chapitre 14), on décrit le **ConfiguredFeature** : quel
bloc placer, dans quoi, et la taille du filon.

```java
// Bootstrap du ConfiguredFeature
public static void bootstrapConfigured(Registerable<ConfiguredFeature<?, ?>> context) {
    // Cibles : remplacer la pierre ET la deepslate
    RuleTest pierre = new TagMatchRuleTest(BlockTags.STONE_ORE_REPLACEABLES);
    RuleTest deepslate = new TagMatchRuleTest(BlockTags.DEEPSLATE_ORE_REPLACEABLES);

    List<OreFeatureConfig.Target> cibles = List.of(
        OreFeatureConfig.createTarget(pierre, ModBlocks.MINERAI_RUBIS.getDefaultState()),
        OreFeatureConfig.createTarget(deepslate, ModBlocks.MINERAI_RUBIS_DEEPSLATE.getDefaultState())
    );

    context.register(ModConfiguredFeatures.MINERAI_RUBIS,
        new ConfiguredFeature<>(Feature.ORE, new OreFeatureConfig(cibles, 6)));
    //                                        taille du filon : 6 blocs
}
```

---

## B.4 Définir le placement (fréquence + hauteur)

```java
public static void bootstrapPlaced(Registerable<PlacedFeature> context) {
    var configured = context.getRegistryLookup(RegistryKeys.CONFIGURED_FEATURE);

    context.register(ModPlacedFeatures.MINERAI_RUBIS_PLACED,
        new PlacedFeature(
            configured.getOrThrow(ModConfiguredFeatures.MINERAI_RUBIS),
            List.of(
                CountPlacementModifier.of(8),                 // 8 filons par chunk
                SquarePlacementModifier.of(),                  // dispersion horizontale
                HeightRangePlacementModifier.uniform(          // entre y=-64 et y=64
                    YOffset.fixed(-64), YOffset.fixed(64)),
                BiomePlacementModifier.of()
            )));
}
```

| Modifier | Rôle |
|----------|------|
| `CountPlacementModifier.of(n)` | n tentatives par chunk |
| `HeightRangePlacementModifier` | plage de hauteur |
| `RarityFilterPlacementModifier.of(n)` | 1 chance sur n (minerais rares) |
| `SquarePlacementModifier` / `BiomePlacementModifier` | dispersion / filtrage biome |

> 🧠 Plus `count` est élevé et la plage de hauteur large, plus le minerai est **commun**.
> Le diamant vanilla, par exemple, a un `count` faible et une plage profonde → rare.

---

## B.5 Rattacher le minerai aux biomes

Enfin, dans `onInitialize()`, on **ajoute** la PlacedFeature aux biomes avec la Fabric API :

```java
import net.fabricmc.fabric.api.biome.v1.BiomeModifications;
import net.fabricmc.fabric.api.biome.v1.BiomeSelectors;
import net.minecraft.world.gen.GenerationStep;

public class ModWorldGen {
    public static void register() {
        BiomeModifications.addFeature(
            BiomeSelectors.foundInOverworld(),               // dans tout l'Overworld
            GenerationStep.Feature.UNDERGROUND_ORES,         // à l'étape des minerais
            ModPlacedFeatures.MINERAI_RUBIS_PLACED
        );
    }
}
```

`BiomeSelectors` permet de cibler : `foundInOverworld()`, `foundInTheNether()`,
`tag(...)`, `includeByKey(...)`, etc.

> ⚠️ N'oublie pas le **datagen** des ConfiguredFeature/PlacedFeature (B.3, B.4) **et** les
> ressources du bloc minerai (modèle, loot table qui drope des rubis). Sans loot table, ton
> minerai ne lâche rien (chapitre 14) !

---

# Partie C — Les touches personnalisées (keybindings)

## C.1 Pourquoi un keybinding ?

Une **touche custom** permet au joueur de déclencher une action de ton mod (ouvrir un menu,
activer une capacité…). C'est du code **purement client** : on enregistre la touche, on
détecte son appui chaque tick, et — si l'action affecte le jeu — on envoie un **paquet C2S**
au serveur (chapitre 12).

---

## C.2 Enregistrer la touche

Dans `onInitializeClient()` :

```java
package com.exemple.monmod;

import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.minecraft.client.option.KeyBinding;
import net.minecraft.client.util.InputUtil;
import org.lwjgl.glfw.GLFW;

public class MonModClient implements net.fabricmc.api.ClientModInitializer {

    private static KeyBinding TOUCHE_CAPACITE;

    @Override
    public void onInitializeClient() {
        TOUCHE_CAPACITE = KeyBindingHelper.registerKeyBinding(new KeyBinding(
            "key.monmod.capacite",                 // clé de traduction du nom
            InputUtil.Type.KEYSYM,                  // type : touche clavier
            GLFW.GLFW_KEY_R,                        // touche par défaut : R
            "category.monmod.general"               // catégorie (dans les options)
        ));

        // Vérifier l'appui à chaque tick client
        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            while (TOUCHE_CAPACITE.wasPressed()) {
                if (client.player != null) {
                    client.player.sendMessage(
                        net.minecraft.text.Text.literal("§aCapacité activée !"), true);
                    // ICI : envoyer un paquet C2S pour exécuter une vraie action serveur
                }
            }
        });
    }
}
```

> 🧠 **`while (key.wasPressed())`** (et non `if`) : `wasPressed()` dépile les appuis
> accumulés depuis le dernier tick. La boucle `while` les traite tous proprement. C'est
> l'idiome officiel.

---

## C.3 Traduire le nom et la catégorie

Dans `assets/monmod/lang/fr_fr.json`, ajoute les clés référencées :

```json
{
  "key.monmod.capacite": "Activer la capacité",
  "category.monmod.general": "Mon Mod"
}
```

Le joueur verra alors « Activer la capacité » dans **Options → Commandes**, sous la
catégorie « Mon Mod », et pourra **réassigner** la touche.

---

## C.4 Du client au serveur

⚠️ Le keybinding est **client**. Pour une action qui modifie le monde (donner un item,
lancer un sort…), tu **ne peux pas** le faire directement : le client n'a pas autorité.
Envoie un **paquet C2S** (chapitre 12) que le serveur **valide et exécute** :

```java
// Dans le END_CLIENT_TICK, à l'appui :
ClientPlayNetworking.send(new CapacitePayload());
```

```java
// Côté serveur (réception)
ServerPlayNetworking.registerGlobalReceiver(CapacitePayload.ID, (payload, context) -> {
    ServerPlayerEntity joueur = context.player();
    context.server().execute(() -> {
        // ✅ valider (cooldown, permission…) puis exécuter
    });
});
```

> 🧠 Schéma complet : **touche (client)** → `wasPressed()` → **paquet C2S** → **validation +
> action (serveur)**. C'est le pont obligatoire entre une saisie locale et un effet de jeu.

---

## 📝 Exercices

### Partie A
1. Crée le `CoffreRubisBlock` + son BlockEntity 9 slots et vérifie que le contenu **persiste**
   après un redémarrage.
2. Passe l'inventaire à 27 slots (adapte le `ScreenHandler` du chapitre 18 et la liste).

### Partie B
3. Crée un `minerai_rubis` (pierre + deepslate) et fais-le générer dans l'Overworld.
4. Rends-le **rare** en profondeur avec `RarityFilterPlacementModifier` et une plage de
   hauteur basse ; n'oublie pas sa **loot table**.

### Partie C
5. Crée une touche `key.monmod.capacite` (défaut `G`) qui affiche un message en barre d'action.
6. Relie-la à un paquet C2S qui, côté serveur, applique au joueur l'effet **Vitesse** 5 s
   (avec un cooldown).

---

## 🧠 Ce qu'il faut retenir

**Partie A — BlockEntity :**
- Un **BlockEntity** donne une **mémoire** à un bloc (`BlockWithEntity` + classe + `BlockEntityType`).
- La persistance passe par **`writeNbt`/`readNbt`** (avec `RegistryWrapper.WrapperLookup` en 1.21) et **`markDirty()`**.
- `createMenu` (via `NamedScreenHandlerFactory`) ouvre la GUI du chapitre 18 → contenu **persistant**.

**Partie B — Génération :**
- Trois concepts : **ConfiguredFeature** (quoi), **PlacedFeature** (où/combien), **BiomeModification** (quels biomes).
- Features définies en **datagen** ; rattachées aux biomes via **`BiomeModifications.addFeature`**.
- La **fréquence** dépend de `count`, `rarity` et de la plage de hauteur ; pense à la **loot table**.

**Partie C — Keybindings :**
- Touche enregistrée **côté client** via `KeyBindingHelper`, détectée avec **`while (key.wasPressed())`** dans `END_CLIENT_TICK`.
- Nom et catégorie sont des **clés de traduction**.
- Pour agir sur le monde : **paquet C2S** validé et exécuté **côté serveur**.

---

[⬅️ Précédent](./18-ecrans-gui.md) | [🏠 Retour au sommaire](./README.md)

🎉 Tu maîtrises maintenant trois piliers avancés du modding : **stockage persistant**,
**génération de monde** et **contrôles client**. Avec les chapitres 17–19, tu as de quoi
créer des mods riches et complets ! 🚀
