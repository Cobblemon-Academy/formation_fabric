# Chapitre 10 — Les commandes (Brigadier)

[⬅️ Précédent](./09-evenements.md) | [Sommaire](./README.md) | [Suivant ➡️](./11-permissions.md)

---

## 🎯 Objectifs

- Enregistrer une commande avec `CommandRegistrationCallback`.
- Construire une commande avec **Brigadier** (`literal`, `argument`).
- Lire des arguments typés.
- Gérer le `CommandSource` et les retours.

---

## 1. Brigadier, le système de commandes de Minecraft

Minecraft utilise **Brigadier** : un système d'arbres de commandes typées (le même qui
gère `/give`, `/tp`…). Une commande est un **arbre** de nœuds : des mots-clés (`literal`)
et des arguments (`argument`).

```
/monmod soigner <cible>
   │       │        │
 literal literal  argument (joueur)
```

---

## 2. Enregistrer une commande

On s'abonne à `CommandRegistrationCallback` (Fabric API), dans `onInitialize()` :

```java
import net.fabricmc.fabric.api.command.v2.CommandRegistrationCallback;
import static net.minecraft.server.command.CommandManager.literal;

public class ModCommands {

    public static void register() {
        CommandRegistrationCallback.EVENT.register((dispatcher, registryAccess, env) -> {
            dispatcher.register(
                literal("ping").executes(context -> {
                    context.getSource().sendFeedback(
                            () -> net.minecraft.text.Text.literal("Pong !"), false);
                    return 1;   // 1 = succès (code de retour Brigadier)
                })
            );
        });
    }
}
```

Appelle `ModCommands.register()` dans `onInitialize()`. En jeu : `/ping` → « Pong ! ».

> 🧠 `executes(context -> {...})` définit ce que fait la commande. Le **code de retour**
> (un `int`) indique le succès : `1` (ou plus) = OK, `0` = échec. Convention Brigadier.

---

## 3. Le `ServerCommandSource`

`context.getSource()` renvoie le **`ServerCommandSource`** : qui exécute la commande
(joueur, console, bloc de commande).

```java
ServerCommandSource source = context.getSource();

source.sendFeedback(() -> Text.literal("Message"), false);  // false = pas de log aux admins
source.sendError(Text.literal("Erreur !"));                  // message d'erreur (rouge)

ServerPlayerEntity joueur = source.getPlayer();   // peut être null (console)
source.getEntity();                                // l'entité exécutante
source.getWorld();                                 // le monde
```

> 💡 `sendFeedback` prend un **`Supplier<Text>`** (`() -> ...`) : le texte n'est calculé que
> si nécessaire. C'est une optimisation introduite récemment.

---

## 4. Ajouter des arguments

Les arguments utilisent `argument(nom, type)`. Exemple avec un nombre :

```java
import static net.minecraft.server.command.CommandManager.argument;
import com.mojang.brigadier.arguments.IntegerArgumentType;

dispatcher.register(
    literal("donnerxp")
        .then(argument("montant", IntegerArgumentType.integer(1, 1000))
            .executes(context -> {
                int montant = IntegerArgumentType.getInteger(context, "montant");
                ServerPlayerEntity joueur = context.getSource().getPlayerOrThrow();
                joueur.addExperience(montant);
                context.getSource().sendFeedback(
                        () -> Text.literal("Tu as reçu " + montant + " XP"), false);
                return 1;
            }))
);
```

Types d'arguments courants :

| Type | Récupération |
|------|--------------|
| `IntegerArgumentType.integer()` | `IntegerArgumentType.getInteger(ctx, "nom")` |
| `StringArgumentType.string()` | `StringArgumentType.getString(ctx, "nom")` |
| `BoolArgumentType.bool()` | `BoolArgumentType.getBool(ctx, "nom")` |
| `EntityArgumentType.player()` | `EntityArgumentType.getPlayer(ctx, "nom")` |
| `BlockPosArgumentType.blockPos()` | `BlockPosArgumentType.getBlockPos(ctx, "nom")` |

> ⚠️ `EntityArgumentType`, `BlockPosArgumentType` viennent de
> `net.minecraft.command.argument.*`. Ils apportent l'auto-complétion et la validation
> **gratuitement** (sélecteurs `@a`, `@p`…).

---

## 5. Sous-commandes (arbre)

On imbrique les `.then(...)` pour créer des sous-commandes :

```java
dispatcher.register(
    literal("monmod")
        .then(literal("version").executes(ctx -> {
            ctx.getSource().sendFeedback(() -> Text.literal("MonMod v1.0"), false);
            return 1;
        }))
        .then(literal("soigner")
            .then(argument("cible", EntityArgumentType.player())
                .executes(ctx -> {
                    ServerPlayerEntity cible = EntityArgumentType.getPlayer(ctx, "cible");
                    cible.setHealth(cible.getMaxHealth());
                    ctx.getSource().sendFeedback(
                            () -> Text.literal(cible.getName().getString() + " soigné !"), true);
                    return 1;
                })))
);
```

Donne : `/monmod version` et `/monmod soigner <joueur>`.

---

## 6. Restreindre l'accès avec `.requires(...)`

Par défaut, tout le monde peut exécuter une commande. On restreint avec `.requires(...)`,
qui prend un **prédicat** sur le `ServerCommandSource`. Le plus courant : exiger un **niveau
d'opérateur**.

```java
dispatcher.register(
    literal("admincommande")
        .requires(source -> source.hasPermissionLevel(2))   // niveau OP 2
        .executes(ctx -> {
            // ...
            return 1;
        })
);
```

Niveaux d'opérateur : `0` (tous), `1`, `2` (commandes de triche), `3`, `4` (tout).

> 🧠 `hasPermissionLevel(n)` est le système **vanilla**. Il est binaire et lié à l'op-level.
> Pour des permissions **fines** par nœud (comme `monmod.commande.soigner`), on utilise la
> **Fabric Permissions API** → c'est exactement le sujet du **chapitre suivant** !

---

## 7. Le piège des deux côtés (commandes client)

Les commandes ci-dessus sont **serveur** (`CommandManager`). La Fabric API permet aussi des
commandes **purement client** (`ClientCommandManager`, fournies par `fabric-command-api`),
exécutées sans serveur. Pour la majorité des cas (gameplay), on reste sur les commandes
**serveur**.

---

## 📝 Exercices

1. Crée `/ping` qui répond « Pong ! ».
2. Crée `/heal [cible]` : sans argument, se soigne ; avec un argument joueur, soigne la cible.
3. Crée `/setblock2 <position>` qui pose ton `bloc_de_rubis` à la position donnée
   (`BlockPosArgumentType`).
4. Restreins une commande `/monmod reload` au niveau d'opérateur 2.

---

## 🧠 Ce qu'il faut retenir

- On enregistre les commandes via **`CommandRegistrationCallback.EVENT.register(...)`**.
- **Brigadier** construit un arbre : `literal(...)` (mots-clés) et `argument(nom, type)`.
- `context.getSource()` = le **`ServerCommandSource`** (`sendFeedback`, `getPlayer`…).
- Les arguments typés apportent validation et auto-complétion ; `executes` renvoie un `int`.
- `.requires(s -> s.hasPermissionLevel(n))` restreint ; pour du **fin**, voir la Permissions API (ch. 11).

---

[⬅️ Précédent](./09-evenements.md) | [Sommaire](./README.md) | [Suivant : Les permissions ➡️](./11-permissions.md)
