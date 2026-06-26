# Chapitre 11 — Les permissions (Fabric Permissions API)

[⬅️ Précédent](./10-commandes.md) | [Sommaire](./README.md) | [Suivant ➡️](./12-networking.md)

---

## 🎯 Objectifs

- Comprendre les limites des permissions vanilla (op-level).
- Installer et utiliser la **Fabric Permissions API** de lucko.
- Protéger une **commande** par un nœud de permission.
- Vérifier une permission **n'importe où** dans le code.

---

## 1. Le problème des permissions vanilla

Au chapitre 10, on a vu `source.hasPermissionLevel(2)`. C'est le système **vanilla** :

- Il n'a que **5 niveaux** (0 à 4).
- Il est **binaire** : op ou pas op.
- Impossible de dire « ce joueur peut `/heal` mais **pas** `/fly` ».

Pour des **permissions fines** (un nœud par fonctionnalité, attribuable par groupe), on
utilise la **Fabric Permissions API** — une petite API standard, créée par **lucko**
(l'auteur de LuckPerms), que les plugins de permissions (LuckPerms…) savent alimenter.

> 🧠 C'est l'équivalent Fabric du `hasPermission("monmod.heal")` de Spigot. Le mod
> **vérifie** un nœud ; un mod de permissions (LuckPerms) **fournit** la réponse selon les
> groupes.

---

## 2. Installer la Fabric Permissions API

### a) Le dépôt et la dépendance (`build.gradle`)

(Déjà ajoutés au chapitre 01, on les rappelle ici.)

```groovy
repositories {
    maven {
        name = "Nucleoid"
        url = "https://maven.nucleoid.xyz/"
    }
}

dependencies {
    // 'include' embarque l'API dans ton jar (Jar-in-Jar) :
    // les joueurs n'ont rien à installer en plus.
    modImplementation include("me.lucko:fabric-permissions-api:0.3.1")
}
```

> 🧠 **`include(...)`** est important : la Fabric Permissions API est une **toute petite**
> bibliothèque, on l'**embarque** dans notre mod. Pas besoin que l'utilisateur l'installe
> séparément.

### b) Pas de dépendance obligatoire dans `fabric.mod.json`
Comme on l'embarque, inutile de la déclarer en `depends`. (Tu peux l'y ajouter si tu
préfères la garder externe.)

---

## 3. Vérifier une permission : `Permissions.check`

La classe centrale est `me.lucko.fabric.api.permissions.v0.Permissions`.

```java
import me.lucko.fabric.api.permissions.v0.Permissions;

// Sur un joueur
if (Permissions.check(player, "monmod.commande.heal")) {
    // le joueur a la permission
}

// Avec un niveau d'op par défaut (utilisé si AUCUN mod de permissions n'est installé)
if (Permissions.check(player, "monmod.commande.heal", 2)) {
    // vrai si : la permission est accordée OU (à défaut) le joueur est op niveau 2
}
```

> 🧠 **Le 3e paramètre (niveau par défaut) est crucial.** S'il n'y a **aucun** plugin de
> permissions sur le serveur, l'API se rabat sur l'**op-level** : ainsi, ta commande reste
> utilisable par les admins même sans LuckPerms. **Mets toujours un défaut raisonnable.**

| Appel | Comportement si pas de mod de permissions |
|-------|-------------------------------------------|
| `check(src, "node")` | renvoie `false` (personne ne l'a) |
| `check(src, "node", 2)` | renvoie `true` pour les **op niveau ≥ 2** |

---

## 4. Protéger une commande : `Permissions.require`

Pour les commandes Brigadier, l'API fournit `Permissions.require(node, defaut)` qui renvoie
directement un **prédicat** utilisable dans `.requires(...)` :

```java
import me.lucko.fabric.api.permissions.v0.Permissions;
import static net.minecraft.server.command.CommandManager.literal;
import static net.minecraft.server.command.CommandManager.argument;

CommandRegistrationCallback.EVENT.register((dispatcher, access, env) -> {
    dispatcher.register(
        literal("heal")
            // ⬇️ remplace .requires(s -> s.hasPermissionLevel(2))
            .requires(Permissions.require("monmod.commande.heal", 2))
            .executes(ctx -> {
                ServerPlayerEntity p = ctx.getSource().getPlayerOrThrow();
                p.setHealth(p.getMaxHealth());
                ctx.getSource().sendFeedback(() -> Text.literal("Soigné !"), false);
                return 1;
            })
    );
});
```

> 🧠 Compare au chapitre 10 : on a simplement **remplacé**
> `s -> s.hasPermissionLevel(2)` par `Permissions.require("monmod.commande.heal", 2)`. La
> commande est désormais contrôlée par un **nœud nommé**, attribuable finement — tout en
> restant utilisable par les op si aucun mod de permissions n'est présent.

---

## 5. Permissions par fonctionnalité

Comme en Spigot, on découpe en sous-permissions :

```java
// /heal sans argument : se soigner soi-même
.requires(Permissions.require("monmod.heal", 2))

// /heal <autre> : soigner quelqu'un d'autre — permission distincte
literal("heal")
    .then(argument("cible", EntityArgumentType.player())
        .requires(Permissions.require("monmod.heal.others", 3))
        .executes(ctx -> { /* ... */ }))
```

Convention de nommage : `modid.categorie.action`, par ex. :
- `monmod.commande.heal`
- `monmod.commande.heal.others`
- `monmod.item.baton_foudre.utiliser`

---

## 6. Vérifier ailleurs que dans une commande

`Permissions.check` marche partout où tu as une entité, un joueur ou un `CommandSource` —
par exemple dans un **événement** :

```java
UseItemCallback.EVENT.register((player, world, hand) -> {
    if (player.getStackInHand(hand).getItem() == ModItems.BATON_FOUDRE) {
        if (!Permissions.check(player, "monmod.item.baton_foudre", 2)) {
            player.sendMessage(Text.literal("§cTu n'as pas la permission."), true);
            return TypedActionResult.fail(player.getStackInHand(hand));
        }
        // ... déclencher l'effet ...
    }
    return TypedActionResult.pass(player.getStackInHand(hand));
});
```

> 💡 `Permissions.check` accepte aussi un `CommandOutput`, une `Entity`, un
> `ServerCommandSource`… ce qui le rend utilisable dans la plupart des contextes.

---

## 7. Attribuer les permissions : LuckPerms

La Fabric Permissions API **vérifie** les permissions, mais ne les **attribue** pas. Pour
gérer qui a quoi, on installe **LuckPerms** (version Fabric) sur le serveur. LuckPerms
s'enregistre comme **fournisseur** de la Fabric Permissions API : tes `Permissions.check`
interrogent alors automatiquement ses groupes/joueurs.

En jeu (avec LuckPerms) :
```
/lp user Steve permission set monmod.commande.heal true
/lp group vip permission set monmod.item.baton_foudre true
/lp user Steve parent add vip
```

> 🧠 **Découplage parfait :** ton mod ne dépend **pas** de LuckPerms. Il appelle
> l'interface standard (`Permissions`). Si LuckPerms est là, il répond ; sinon, on retombe
> sur l'op-level par défaut. Exactement comme Vault côté Spigot.

---

## 8. Valeurs précises : TriState et Options

Pour des cas avancés, l'API expose plus que des booléens :

```java
import net.minecraft.util.TriState;   // ou la TriState de l'API selon version

// État à trois valeurs : TRUE / FALSE / DEFAULT (non défini)
// Permet de distinguer "explicitement refusé" de "non défini".
// Permissions.getPermissionValue(source, "node")  → un TriState

// Options (méta) : préfixe, suffixe, valeurs custom fournies par LuckPerms
// Options.get(source, "prefix")
```

> 💡 Pour 99 % des besoins, `check` et `require` suffisent. Les `TriState`/`Options` servent
> aux cas pointus (distinguer « refusé » de « non défini », lire un préfixe…).

---

## 📝 Exercices

1. Ajoute le dépôt + la dépendance `include("me.lucko:fabric-permissions-api:0.3.1")`.
2. Protège ta commande `/heal` avec `Permissions.require("monmod.commande.heal", 2)`.
3. Crée `monmod.heal.others` pour soigner autrui et teste les deux cas.
4. Dans un `UseItemCallback`, exige `monmod.item.baton_foudre` avant de déclencher l'effet.
5. (Si tu as LuckPerms) Accorde le nœud à un joueur non-op et vérifie que ça marche.

---

## 🧠 Ce qu'il faut retenir

- Les permissions **vanilla** (op-level) sont limitées ; la **Fabric Permissions API** apporte des **nœuds fins**.
- On l'**embarque** avec `include("me.lucko:fabric-permissions-api:0.3.1")` (dépôt Nucleoid).
- `Permissions.check(cible, "node", defautOp)` vérifie ; `Permissions.require("node", defautOp)` protège une commande.
- **Toujours fournir un niveau d'op par défaut** : la commande reste utilisable par les admins sans mod de permissions.
- **LuckPerms** (Fabric) attribue les nœuds ; ton mod reste **découplé** (interface standard).

---

[⬅️ Précédent](./10-commandes.md) | [Sommaire](./README.md) | [Suivant : Le réseau (networking) ➡️](./12-networking.md)
