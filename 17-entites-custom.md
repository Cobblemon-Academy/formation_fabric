# Chapitre 17 — Les entités custom

[⬅️ Précédent](./16-distribution.md) | [Sommaire](./README.md) | [Suivant ➡️](./18-ecrans-gui.md)

> 🎓 **Chapitre avancé.** On suppose les chapitres 00–14 maîtrisés (registres, items,
> events, client/serveur, networking).

---

## 🎯 Objectifs

- Comprendre l'anatomie d'une entité et de son `EntityType`.
- Créer un **projectile** complet (rendu inclus).
- Créer un **mob** avec attributs et **IA** (goals).
- Enregistrer le **rendu** côté client.

---

## 1. Anatomie d'une entité

Une entité custom se compose de **plusieurs pièces** :

```
┌──────────────────────────────────────────────────────┐
│ EntityType<T>   → enregistré dans Registries.ENTITY_TYPE │  (commun)
│ Classe Entity   → la logique (tick, collisions, IA)      │  (commun)
│ Attributs       → vie, vitesse… (mobs)                   │  (commun)
│ EntityRenderer  → comment la dessiner                    │  (CLIENT)
│ EntityModel     → la forme 3D (mobs)                     │  (CLIENT)
└──────────────────────────────────────────────────────┘
```

> 🧠 Comme toujours en Fabric : la **logique** (type, classe, attributs) est **commune**,
> le **rendu** (renderer, modèle) est **client uniquement** (`onInitializeClient`).

On va voir **deux** entités : un **projectile** (rendu simple, exemple complet) puis un
**mob** (IA + attributs).

---

# Partie A — Un projectile

## 2. Pourquoi commencer par un projectile ?

Un projectile (boule de feu, flèche custom…) a un **rendu très simple** : on peut le
dessiner comme un **item qui vole**, sans construire de modèle 3D. C'est l'exemple idéal
pour un premier exemple **complet et fonctionnel**.

On va créer une **« orbe magique »** lancée à la main, qui explose à l'impact.

---

## 3. La classe du projectile

On hérite de **`ThrownItemEntity`** (un projectile qui a un item associé) :

```java
package com.exemple.monmod.entity;

import net.minecraft.entity.EntityType;
import net.minecraft.entity.LivingEntity;
import net.minecraft.entity.projectile.thrown.ThrownItemEntity;
import net.minecraft.item.Item;
import net.minecraft.util.hit.EntityHitResult;
import net.minecraft.util.hit.HitResult;
import net.minecraft.world.World;

public class OrbeMagiqueEntity extends ThrownItemEntity {

    // Constructeur requis par l'EntityType (réseau / chargement)
    public OrbeMagiqueEntity(EntityType<? extends ThrownItemEntity> type, World world) {
        super(type, world);
    }

    // Constructeur pratique pour le lancer
    public OrbeMagiqueEntity(World world, LivingEntity lanceur) {
        super(ModEntities.ORBE_MAGIQUE, lanceur, world);
    }

    // L'item utilisé pour le rendu (et les particules par défaut)
    @Override
    protected Item getDefaultItem() {
        return ModItems.RUBY;   // on réutilise notre item rubis comme apparence
    }

    // Collision avec une entité
    @Override
    protected void onEntityHit(EntityHitResult result) {
        super.onEntityHit(result);
        result.getEntity().damage(getDamageSources().magic(), 6.0f);
    }

    // Collision générale (bloc ou entité) → effet + suppression
    @Override
    protected void onCollision(HitResult hitResult) {
        super.onCollision(hitResult);
        if (!getWorld().isClient()) {
            // petite explosion sans casser de blocs
            getWorld().createExplosion(this, getX(), getY(), getZ(),
                    2.0f, World.ExplosionSourceType.NONE);
            discard();   // supprime le projectile
        }
    }
}
```

> 🧠 `onCollision` est appelé pour **tout** impact (bloc ou entité) ; `onEntityHit` est
> spécifique aux entités. On encadre l'effet par `!getWorld().isClient()` (logique serveur).

---

## 4. Enregistrer l'`EntityType`

```java
package com.exemple.monmod.entity;

import com.exemple.monmod.MonMod;
import net.minecraft.entity.EntityType;
import net.minecraft.entity.SpawnGroup;
import net.minecraft.registry.*;

public class ModEntities {

    public static final EntityType<OrbeMagiqueEntity> ORBE_MAGIQUE = enregistrer(
        "orbe_magique",
        EntityType.Builder.<OrbeMagiqueEntity>create(OrbeMagiqueEntity::new, SpawnGroup.MISC)
            .dimensions(0.25f, 0.25f)    // largeur, hauteur de la hitbox
            .maxTrackingRange(64)        // distance d'envoi au client
            .trackingTickInterval(10)
    );

    private static <T extends net.minecraft.entity.Entity> EntityType<T> enregistrer(
            String nom, EntityType.Builder<T> builder) {
        RegistryKey<EntityType<?>> key = RegistryKey.of(
                RegistryKeys.ENTITY_TYPE, MonMod.id(nom));
        return Registry.register(Registries.ENTITY_TYPE, key.getValue(), builder.build(key));
    }

    public static void register() {
        MonMod.LOGGER.info("Entités enregistrées.");
    }
}
```

> 🟣 **Sensible à la version :** la signature de `EntityType.Builder.build(...)` a changé
> récemment. En **1.21.1**, elle prend une `RegistryKey<EntityType<?>>` (comme ci-dessus).
> Sur d'autres versions, elle peut prendre une `String`. Si le compilateur proteste, adapte
> ce seul appel — la logique reste identique.

Appelle `ModEntities.register()` dans `onInitialize()`.

---

## 5. Le rendu du projectile (client)

Magie de simplicité : `FlyingItemEntityRenderer` dessine l'entité comme son item.

```java
// Dans MonModClient.onInitializeClient()
import net.fabricmc.fabric.api.client.rendering.v1.EntityRendererRegistry;
import net.minecraft.client.render.entity.FlyingItemEntityRenderer;

EntityRendererRegistry.register(ModEntities.ORBE_MAGIQUE, FlyingItemEntityRenderer::new);
```

C'est tout ! L'orbe sera rendue avec la texture de l'item `RUBY` (son `getDefaultItem()`).

> 🧠 Pour un projectile, **pas besoin de modèle 3D** : `FlyingItemEntityRenderer` réutilise
> le rendu d'item. C'est pourquoi on commence par là.

---

## 6. Lancer le projectile depuis un item

Crée un item « lanceur » (ou réutilise le clic droit), dans son `use` :

```java
@Override
public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
    if (!world.isClient()) {
        OrbeMagiqueEntity orbe = new OrbeMagiqueEntity(world, user);
        orbe.setItem(new ItemStack(ModItems.RUBY));   // apparence
        // Vitesse depuis le regard du joueur
        orbe.setVelocity(user, user.getPitch(), user.getYaw(), 0f, 1.5f, 1f);
        world.spawnEntity(orbe);

        world.playSound(null, user.getBlockPos(),
                SoundEvents.ENTITY_SNOWBALL_THROW, user.getSoundCategory(), 1f, 1f);
    }
    user.getItemCooldownManager().set(this, 20);
    return TypedActionResult.success(user.getStackInHand(hand));
}
```

Teste : `runClient`, clic droit → l'orbe vole et explose à l'impact. 🎉

---

# Partie B — Un mob

## 7. La classe du mob

Un mob hérite d'une classe d'entité vivante : `PathAwareEntity` (se déplace), ou plus
spécialisé `AnimalEntity`, `HostileEntity`… Voici un **golem de rubis** passif :

```java
package com.exemple.monmod.entity;

import net.minecraft.entity.EntityType;
import net.minecraft.entity.ai.goal.*;
import net.minecraft.entity.attribute.*;
import net.minecraft.entity.mob.PathAwareEntity;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.world.World;

public class GolemRubisEntity extends PathAwareEntity {

    public GolemRubisEntity(EntityType<? extends PathAwareEntity> type, World world) {
        super(type, world);
    }

    // Les attributs par défaut (vie, vitesse...)
    public static DefaultAttributeContainer.Builder createAttributes() {
        return PathAwareEntity.createMobAttributes()
                .add(EntityAttributes.GENERIC_MAX_HEALTH, 40.0)
                .add(EntityAttributes.GENERIC_MOVEMENT_SPEED, 0.25)
                .add(EntityAttributes.GENERIC_KNOCKBACK_RESISTANCE, 0.8);
    }

    // L'intelligence artificielle : une liste de "goals" priorisés
    @Override
    protected void initGoals() {
        this.goalSelector.add(1, new SwimGoal(this));
        this.goalSelector.add(2, new WanderAroundFarGoal(this, 0.8));
        this.goalSelector.add(3, new LookAtEntityGoal(this, PlayerEntity.class, 6.0f));
        this.goalSelector.add(4, new LookAroundGoal(this));
    }
}
```

> 🧠 L'**IA** de Minecraft = des **goals** (objectifs) avec une **priorité** (nombre bas =
> prioritaire). Le `goalSelector` choisit à chaque tick le goal le plus prioritaire dont
> les conditions sont remplies. Exemples : `WanderAroundFarGoal` (errer),
> `LookAtEntityGoal` (regarder un joueur), `MeleeAttackGoal` (attaquer)…

---

## 8. Enregistrer le mob et ses attributs

```java
// Dans ModEntities
public static final EntityType<GolemRubisEntity> GOLEM_RUBIS = enregistrer(
    "golem_rubis",
    EntityType.Builder.<GolemRubisEntity>create(GolemRubisEntity::new, SpawnGroup.CREATURE)
        .dimensions(0.9f, 1.9f)
        .maxTrackingRange(8)
);
```

⚠️ Un mob **doit** avoir ses attributs enregistrés, sinon **crash** au spawn. On le fait
avec la Fabric API, dans `onInitialize()` :

```java
import net.fabricmc.fabric.api.object.builder.v1.entity.FabricDefaultAttributeRegistry;

FabricDefaultAttributeRegistry.register(
        ModEntities.GOLEM_RUBIS, GolemRubisEntity.createAttributes());
```

> ⚠️ **Erreur classique :** oublier `FabricDefaultAttributeRegistry.register(...)` → le mob
> crashe dès qu'il apparaît (« Entity has no attributes »).

---

## 9. Le rendu d'un mob (modèle + renderer)

Un mob a une forme 3D : il faut un **modèle** et un **renderer**. C'est la partie la plus
verbeuse du modding. Les pièces :

1. Une **`EntityModelLayer`** (identifiant du modèle) + son `TexturedModelData`.
2. Un **`EntityModel<T>`** (la géométrie en `ModelPart`).
3. Un **`EntityRenderer`** qui relie modèle + texture.

### Option simple : réutiliser un modèle vanilla

Pour débuter, le plus rapide est de **réutiliser** un modèle existant. Exemple : afficher
ton golem avec le modèle du golem de fer.

```java
// MonModClient.onInitializeClient()
import net.fabricmc.fabric.api.client.rendering.v1.EntityRendererRegistry;

EntityRendererRegistry.register(ModEntities.GOLEM_RUBIS, GolemRubisRenderer::new);
```

```java
package com.exemple.monmod.client;

import net.minecraft.client.render.entity.*;
import net.minecraft.client.render.entity.model.*;
import net.minecraft.entity.mob.PathAwareEntity;
import net.minecraft.util.Identifier;
import com.exemple.monmod.MonMod;
import com.exemple.monmod.entity.GolemRubisEntity;

public class GolemRubisRenderer
        extends MobEntityRenderer<GolemRubisEntity, IronGolemEntityModel<GolemRubisEntity>> {

    private static final Identifier TEXTURE = MonMod.id("textures/entity/golem_rubis.png");

    public GolemRubisRenderer(EntityRendererFactory.Context ctx) {
        // On réutilise le modèle (layer) du golem de fer vanilla
        super(ctx, new IronGolemEntityModel<>(ctx.getPart(EntityModelLayers.IRON_GOLEM)), 0.7f);
    }

    @Override
    public Identifier getTexture(GolemRubisEntity entity) {
        return TEXTURE;   // ta propre texture
    }
}
```

Il te suffit de fournir `assets/monmod/textures/entity/golem_rubis.png` (au format de la
texture du golem de fer).

> 🧠 Réutiliser un modèle vanilla évite de coder une géométrie complète. Pour un modèle
> **vraiment** custom, tu déclareras ta propre `EntityModelLayer` avec
> `EntityModelLayerRegistry.registerModelLayer(layer, () -> texturedModelData)` et une
> classe `EntityModel`. C'est un gros sujet à part entière (souvent fait via Blockbench
> + exporteur).

---

## 10. L'œuf d'apparition (spawn egg)

Pour obtenir ton mob en créatif, ajoute un **œuf d'apparition** :

```java
// Dans ModItems
import net.minecraft.item.SpawnEggItem;

public static final Item GOLEM_RUBIS_EGG = registrer("golem_rubis_egg",
        new SpawnEggItem(ModEntities.GOLEM_RUBIS, 0xAA0000, 0x550000, new Item.Settings()));
```

> 🟣 **Sensible à la version :** en 1.21+, `SpawnEggItem` est parfois remplacé par des
> approches dédiées et l'ordre/forme des arguments peut varier. Vérifie via `genSources`.
> Tu peux aussi ajouter l'œuf à ton onglet créatif (chapitre 07).

---

## 11. Faire apparaître par code

```java
GolemRubisEntity golem = ModEntities.GOLEM_RUBIS.create(world);
golem.refreshPositionAndAngles(x, y, z, 0, 0);
world.spawnEntity(golem);
```

(`SpawnEggItem` fait tout ça automatiquement quand on clique au sol.)

---

## 📝 Exercices

1. Crée le projectile « orbe magique » complet et lance-le depuis un item.
2. Fais que l'orbe applique l'effet **Lévitation** à l'entité touchée au lieu de l'explosion.
3. Crée le `golem_rubis` avec ses attributs (n'oublie pas `FabricDefaultAttributeRegistry`).
4. Donne-lui le rendu en réutilisant le modèle du golem de fer + ta texture.
5. Ajoute un œuf d'apparition et place-le dans ton onglet créatif.

---

## 🧠 Ce qu'il faut retenir

- Une entité = **`EntityType`** + classe **Entity** (commun) + **renderer**/**modèle** (client).
- Un **projectile** (`ThrownItemEntity`) se rend simplement avec **`FlyingItemEntityRenderer`** (aucun modèle 3D).
- Un **mob** a des **attributs** (à enregistrer via `FabricDefaultAttributeRegistry`, sinon crash) et une **IA** (`goals` priorisés).
- Le rendu d'un mob réutilise volontiers un **modèle vanilla** + une **texture custom** pour débuter.
- Le **`SpawnEggItem`** fournit l'œuf d'apparition.

---

[⬅️ Précédent](./16-distribution.md) | [Sommaire](./README.md) | [Suivant : Écrans & interfaces (GUI) ➡️](./18-ecrans-gui.md)
