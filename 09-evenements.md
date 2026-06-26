# Chapitre 09 — Les événements (Fabric API)

[⬅️ Précédent](./08-ressources.md) | [Sommaire](./README.md) | [Suivant ➡️](./10-commandes.md)

---

## 🎯 Objectifs

- Comprendre le système d'événements de la Fabric API.
- S'abonner aux événements courants (tick, interaction, connexion).
- Comprendre l'`ActionResult`.
- Savoir où trouver les événements.

---

## 1. Les événements en Fabric

Contrairement à Spigot (`@EventHandler`), la Fabric API expose des **objets `Event`**
auxquels on **s'abonne** avec `.register(...)`, en passant un **callback** (souvent une
lambda).

```java
NomDeLEvenement.EVENT.register((arguments) -> {
    // ton code
});
```

Ces abonnements se font dans `onInitialize()` (ou `onInitializeClient()` pour les events
client).

> 🧠 Différence de philosophie : Spigot **scanne** des annotations ; Fabric te fait
> **enregistrer explicitement** un callback sur un `Event`. C'est plus direct.

---

## 2. Événements de cycle serveur

```java
import net.fabricmc.fabric.api.event.lifecycle.v1.ServerLifecycleEvents;
import net.fabricmc.fabric.api.event.lifecycle.v1.ServerTickEvents;

@Override
public void onInitialize() {

    // Au démarrage du serveur
    ServerLifecycleEvents.SERVER_STARTED.register(server -> {
        MonMod.LOGGER.info("Le serveur a démarré !");
    });

    // À chaque tick du serveur (20 fois/seconde) — ATTENTION aux perfs
    ServerTickEvents.END_SERVER_TICK.register(server -> {
        // exécuté chaque tick : garde ce code TRÈS léger
    });
}
```

> ⚠️ `END_SERVER_TICK` se déclenche **20 fois par seconde**. N'y mets que du code léger, et
> utilise un compteur si tu veux agir « toutes les N secondes ».

---

## 3. Connexion / déconnexion des joueurs

```java
import net.fabricmc.fabric.api.networking.v1.ServerPlayConnectionEvents;
import net.minecraft.text.Text;

ServerPlayConnectionEvents.JOIN.register((handler, sender, server) -> {
    handler.getPlayer().sendMessage(
            Text.literal("Bienvenue sur le serveur !"), false);
});

ServerPlayConnectionEvents.DISCONNECT.register((handler, server) -> {
    MonMod.LOGGER.info("{} s'est déconnecté", handler.getPlayer().getName().getString());
});
```

- `handler.getPlayer()` donne le `ServerPlayerEntity`.
- `sendMessage(texte, false)` : `false` = dans le chat (`true` = barre d'action).

---

## 4. Interactions : casser/poser/utiliser

La Fabric API fournit des **callbacks** pour intercepter les actions du joueur.

```java
import net.fabricmc.fabric.api.event.player.AttackBlockCallback;
import net.fabricmc.fabric.api.event.player.UseBlockCallback;
import net.fabricmc.fabric.api.event.player.UseItemCallback;
import net.minecraft.util.ActionResult;

@Override
public void onInitialize() {

    // Clic gauche sur un bloc (tentative de cassage)
    AttackBlockCallback.EVENT.register((player, world, hand, pos, direction) -> {
        if (world.getBlockState(pos).getBlock() == net.minecraft.block.Blocks.BEDROCK) {
            player.sendMessage(Text.literal("Tu ne peux pas casser la bedrock !"), true);
            return ActionResult.FAIL;   // annule l'action
        }
        return ActionResult.PASS;       // laisse le jeu continuer
    });

    // Clic droit avec un item en main
    UseItemCallback.EVENT.register((player, world, hand) -> {
        // ...
        return TypedActionResult.pass(player.getStackInHand(hand));
    });
}
```

---

## 5. L'`ActionResult` (ou `TypedActionResult`)

C'est l'équivalent du `setCancelled` de Spigot, en plus expressif :

| Valeur | Effet |
|--------|-------|
| `ActionResult.SUCCESS` | l'action réussit (et s'arrête là) |
| `ActionResult.FAIL` | l'action est **annulée/bloquée** |
| `ActionResult.PASS` | « je ne décide pas », laisse les autres / le vanilla gérer |
| `ActionResult.CONSUME` | consommé sans animation |

> 🧠 Retourner **`PASS`** = ne rien changer. Retourner **`FAIL`** = empêcher l'action.
> C'est avec `FAIL` qu'on fait des protections (zones, blocs incassables…).

---

## 6. Exemple complet : foudre au clic droit

Reprenons le `BatonFoudreItem` du chapitre 05 et faisons-le frapper la foudre :

```java
@Override
public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
    if (!world.isClient()) {
        // Bloc visé jusqu'à 20 blocs
        HitResult hit = user.raycast(20, 1.0f, false);
        if (hit.getType() == HitResult.Type.BLOCK) {
            BlockPos pos = ((BlockHitResult) hit).getBlockPos();

            LightningEntity foudre = EntityType.LIGHTNING_BOLT.create(world);
            foudre.refreshPositionAfterTeleport(Vec3d.ofBottomCenter(pos));
            world.spawnEntity(foudre);
        }
    }
    return TypedActionResult.success(user.getStackInHand(hand));
}
```

> 🧠 Encore `!world.isClient()` : la **logique** (créer l'éclair) ne s'exécute que côté
> serveur. C'est LA règle à intérioriser en modding Fabric.

---

## 7. Où trouver les événements ?

La Fabric API regroupe ses events par thème. Quelques familles utiles :

| Famille | Exemples |
|---------|----------|
| `ServerLifecycleEvents` | démarrage/arrêt serveur, chargement de monde |
| `ServerTickEvents` | tick serveur/monde |
| `ServerPlayConnectionEvents` | connexion/déconnexion |
| `AttackBlockCallback`, `UseBlockCallback` | interactions blocs |
| `UseItemCallback`, `AttackEntityCallback` | interactions item/entité |
| `ServerEntityEvents` | (dé)chargement d'entités |
| `EntitySleepEvents`, `ServerPlayerEvents` | divers gameplay |

> 💡 Si un événement n'existe pas dans la Fabric API, on passe par un **Mixin**
> (chapitre 13) pour se greffer directement sur le code du jeu. La Fabric API couvre les
> cas courants ; les Mixins couvrent **tout le reste**.

---

## 📝 Exercices

1. Affiche un message de bienvenue traduit à chaque connexion (`ServerPlayConnectionEvents.JOIN`).
2. Empêche de casser le bloc de bedrock avec un message (`AttackBlockCallback`).
3. Crée un compteur sur `END_SERVER_TICK` qui logge un message toutes les 600 ticks (30 s).
4. Fais frapper la foudre au clic droit avec ton item `baton_foudre`.

---

## 🧠 Ce qu'il faut retenir

- En Fabric, on **s'abonne** à un `Event` avec `.EVENT.register(callback)` (souvent dans `onInitialize`).
- Events clés : cycle serveur, tick, connexion, interactions (`AttackBlockCallback`…).
- Le retour **`ActionResult`** contrôle l'action : `PASS` (rien), `FAIL` (annuler), `SUCCESS`.
- Toujours encadrer la **logique** par **`!world.isClient()`**.
- Pas d'event adapté ? → **Mixin** (chapitre 13).

---

[⬅️ Précédent](./08-ressources.md) | [Sommaire](./README.md) | [Suivant : Les commandes ➡️](./10-commandes.md)
