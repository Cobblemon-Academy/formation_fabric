# Chapitre 15 — Projet final : le « RubyMod »

[⬅️ Précédent](./14-datagen.md) | [Sommaire](./README.md) | [Suivant ➡️](./16-distribution.md)

---

## 🎯 Objectif

Construire un **mod complet** qui réunit tout ce que tu as appris :
- un **item** (rubis) et un **bloc** (bloc de rubis) avec onglet créatif ;
- un **bâton magique** qui frappe la foudre, **protégé par une permission** ;
- une **commande** `/ruby` protégée par la **Fabric Permissions API** ;
- un **événement** de bienvenue ;
- un **paquet réseau** S2C pour un message à l'écran.

> 💡 Code-le toi-même chapitre par chapitre. Voici l'assemblage commenté.

---

## 1. Structure

```
com.exemple.rubymod
├── RubyMod.java               (entrypoint main)
├── RubyModClient.java         (entrypoint client)
├── item/
│   ├── ModItems.java
│   ├── ModItemGroups.java
│   └── BatonFoudreItem.java
├── block/ModBlocks.java
├── command/ModCommands.java
├── networking/
│   ├── ModNetworking.java
│   └── HudMessagePayload.java
└── event/ModEvents.java
```

---

## 2. L'entrypoint principal

```java
package com.exemple.rubymod;

import net.fabricmc.api.ModInitializer;
import net.minecraft.util.Identifier;
import org.slf4j.*;

public class RubyMod implements ModInitializer {
    public static final String MOD_ID = "rubymod";
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);

    public static Identifier id(String chemin) {
        return Identifier.of(MOD_ID, chemin);
    }

    @Override
    public void onInitialize() {
        LOGGER.info("RubyMod s'initialise...");

        ModItems.register();
        ModBlocks.register();
        ModItemGroups.register();
        ModNetworking.register();
        ModCommands.register();
        ModEvents.register();

        LOGGER.info("RubyMod prêt !");
    }
}
```

---

## 3. Items, bloc et onglet

```java
// ModItems.java
public class ModItems {
    public static final Item RUBY = registrer("ruby", new Item(new Item.Settings()));
    public static final Item BATON_FOUDRE = registrer("baton_foudre",
            new BatonFoudreItem(new Item.Settings().maxCount(1).rarity(Rarity.EPIC)));

    private static Item registrer(String nom, Item item) {
        return Registry.register(Registries.ITEM, RubyMod.id(nom), item);
    }
    public static void register() { RubyMod.LOGGER.info("Items OK"); }
}
```

```java
// ModBlocks.java
public class ModBlocks {
    public static final Block BLOC_DE_RUBIS = registrer("bloc_de_rubis",
            new Block(AbstractBlock.Settings.create().strength(5f, 6f)
                    .sounds(BlockSoundGroup.METAL).requiresTool()));

    private static Block registrer(String nom, Block bloc) {
        Block b = Registry.register(Registries.BLOCK, RubyMod.id(nom), bloc);
        Registry.register(Registries.ITEM, RubyMod.id(nom),
                new BlockItem(b, new Item.Settings()));
        return b;
    }
    public static void register() { RubyMod.LOGGER.info("Blocs OK"); }
}
```

```java
// ModItemGroups.java
public class ModItemGroups {
    public static final ItemGroup RUBY_GROUP = Registry.register(
        Registries.ITEM_GROUP, RubyMod.id("general"),
        FabricItemGroup.builder()
            .icon(() -> new ItemStack(ModItems.RUBY))
            .displayName(Text.translatable("itemgroup.rubymod.general"))
            .entries((ctx, entries) -> {
                entries.add(ModItems.RUBY);
                entries.add(ModItems.BATON_FOUDRE);
                entries.add(ModBlocks.BLOC_DE_RUBIS);
            })
            .build());
    public static void register() { RubyMod.LOGGER.info("Onglet OK"); }
}
```

---

## 4. Le bâton de foudre (avec permission)

```java
package com.exemple.rubymod.item;

import com.exemple.rubymod.networking.HudMessagePayload;
import me.lucko.fabric.api.permissions.v0.Permissions;
import net.fabricmc.fabric.api.networking.v1.ServerPlayNetworking;
import net.minecraft.entity.EntityType;
import net.minecraft.entity.LightningEntity;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.item.*;
import net.minecraft.server.network.ServerPlayerEntity;
import net.minecraft.util.*;
import net.minecraft.util.hit.*;
import net.minecraft.util.math.Vec3d;
import net.minecraft.world.World;

public class BatonFoudreItem extends Item {
    public BatonFoudreItem(Settings settings) { super(settings); }

    @Override
    public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
        ItemStack stack = user.getStackInHand(hand);

        // Vérifier la permission (niveau op 2 par défaut si pas de mod de permissions)
        if (!Permissions.check(user, "rubymod.item.baton_foudre", 2)) {
            if (!world.isClient()) {
                user.sendMessage(net.minecraft.text.Text.literal(
                        "§cTu n'as pas la permission d'utiliser le bâton."), true);
            }
            return TypedActionResult.fail(stack);
        }

        if (!world.isClient()) {
            HitResult hit = user.raycast(30, 1.0f, false);
            if (hit.getType() == HitResult.Type.BLOCK) {
                Vec3d pos = ((BlockHitResult) hit).getPos();
                LightningEntity foudre = EntityType.LIGHTNING_BOLT.create(world);
                if (foudre != null) {
                    foudre.refreshPositionAfterTeleport(pos);
                    world.spawnEntity(foudre);
                }
                // Cooldown de 3 secondes
                user.getItemCooldownManager().set(this, 60);
                // Message à l'écran via réseau (S2C)
                ServerPlayNetworking.send((ServerPlayerEntity) user,
                        new HudMessagePayload("§e⚡ Foudre invoquée !"));
            }
        }
        return TypedActionResult.success(stack);
    }
}
```

> 🧠 On combine ici : **permission** (ch. 11), **raycast + entité** (ch. 09/12),
> **cooldown**, et **networking** (ch. 12). C'est l'intérêt d'un projet final : tout se
> connecte.

---

## 5. Le paquet réseau (HUD)

```java
// HudMessagePayload.java
public record HudMessagePayload(String message) implements CustomPayload {
    public static final Id<HudMessagePayload> ID =
            new Id<>(RubyMod.id("hud_message"));
    public static final PacketCodec<RegistryByteBuf, HudMessagePayload> CODEC =
            PacketCodec.tuple(PacketCodecs.STRING, HudMessagePayload::message,
                              HudMessagePayload::new);
    @Override public Id<? extends CustomPayload> getId() { return ID; }
}
```

```java
// ModNetworking.java (côté commun : enregistrer le type)
public class ModNetworking {
    public static void register() {
        PayloadTypeRegistry.playS2C().register(HudMessagePayload.ID, HudMessagePayload.CODEC);
    }
}
```

```java
// RubyModClient.java (réception côté client)
public class RubyModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        ClientPlayNetworking.registerGlobalReceiver(HudMessagePayload.ID, (payload, ctx) -> {
            ctx.client().execute(() ->
                ctx.client().inGameHud.setOverlayMessage(
                    net.minecraft.text.Text.literal(payload.message()), false));
        });
    }
}
```

---

## 6. La commande `/ruby` (avec permission)

```java
// ModCommands.java
public class ModCommands {
    public static void register() {
        CommandRegistrationCallback.EVENT.register((dispatcher, access, env) -> {
            dispatcher.register(
                literal("ruby")
                    .requires(Permissions.require("rubymod.commande.ruby", 2))
                    .then(literal("give").executes(ctx -> {
                        ServerPlayerEntity p = ctx.getSource().getPlayerOrThrow();
                        p.giveItemStack(new ItemStack(ModItems.RUBY, 16));
                        ctx.getSource().sendFeedback(
                                () -> Text.literal("§a16 rubis ajoutés !"), false);
                        return 1;
                    }))
                    .then(literal("baton").executes(ctx -> {
                        ServerPlayerEntity p = ctx.getSource().getPlayerOrThrow();
                        p.giveItemStack(new ItemStack(ModItems.BATON_FOUDRE));
                        ctx.getSource().sendFeedback(
                                () -> Text.literal("§aBâton de foudre reçu !"), false);
                        return 1;
                    }))
            );
        });
    }
}
```

---

## 7. L'événement de bienvenue

```java
// ModEvents.java
public class ModEvents {
    public static void register() {
        ServerPlayConnectionEvents.JOIN.register((handler, sender, server) -> {
            handler.getPlayer().sendMessage(
                    Text.translatable("message.rubymod.bienvenue"), false);
        });
    }
}
```

Et la traduction (`lang/fr_fr.json`) :

```json
{
  "item.rubymod.ruby": "Rubis",
  "item.rubymod.baton_foudre": "Bâton de foudre",
  "block.rubymod.bloc_de_rubis": "Bloc de rubis",
  "itemgroup.rubymod.general": "Ruby Mod",
  "message.rubymod.bienvenue": "Bienvenue ! Essaie le Bâton de foudre ⚡"
}
```

---

## 8. Permissions à déclarer (pour la doc / LuckPerms)

| Nœud | Permet |
|------|--------|
| `rubymod.item.baton_foudre` | utiliser le bâton de foudre |
| `rubymod.commande.ruby` | utiliser `/ruby give` et `/ruby baton` |

Sans mod de permissions, ces nœuds retombent sur l'**op niveau 2** (défaut fourni).

---

## 9. Tester

1. `runDatagen` (modèles + langues) puis `runClient`.
2. `/ruby give` → tu reçois des rubis. `/ruby baton` → le bâton.
3. Clic droit avec le bâton en visant un bloc → la foudre frappe, message HUD, cooldown.
4. (Avec LuckPerms) retire la permission `rubymod.item.baton_foudre` à un joueur non-op →
   il ne peut plus l'utiliser. ✅

---

## 10. 🚀 Améliorations

- **Datagen complet** : recettes (9 rubis → bloc), loot table du bloc.
- **Minerai de rubis** : un bloc `minerai_de_rubis` qui drope des rubis (loot + tags).
- **Armure/outils en rubis** : matériau custom.
- **Mixin** : rendre le porteur du bâton résistant à la foudre.
- **Touche custom client** (keybind) qui envoie un paquet C2S pour une capacité.
- **Config** : durée du cooldown, portée du raycast paramétrables.

---

## 🧠 Ce que ce projet t'a fait pratiquer

- ✅ Registres, items, blocs, onglet créatif
- ✅ Item à comportement (`use`, raycast, entité, cooldown)
- ✅ **Permissions** (Fabric Permissions API) sur item **et** commande
- ✅ Commandes Brigadier avec sous-commandes
- ✅ Événements (connexion)
- ✅ **Networking** S2C (message HUD)
- ✅ Traductions et séparation client/serveur

**Félicitations, tu as un mod Fabric complet !** 🎉

---

[⬅️ Précédent](./14-datagen.md) | [Sommaire](./README.md) | [Suivant : Distribution & aller plus loin ➡️](./16-distribution.md)
