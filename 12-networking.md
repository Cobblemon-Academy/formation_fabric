# Chapitre 12 — Le réseau (networking)

[⬅️ Précédent](./11-permissions.md) | [Sommaire](./README.md) | [Suivant ➡️](./13-mixins.md)

---

## 🎯 Objectifs

- Comprendre pourquoi client et serveur doivent communiquer.
- Définir un **payload** custom (1.21).
- Envoyer des paquets **serveur → client** (S2C) et **client → serveur** (C2S).
- Respecter la sécurité (ne jamais faire confiance au client).

---

## 1. Pourquoi du réseau ?

Client et serveur sont **deux programmes séparés** (même en solo, il y a un serveur
interne). Ils ne partagent pas leur mémoire. Pour qu'ils échangent des informations
custom, ton mod envoie des **paquets** (*packets*).

Exemples :
- **S2C** (serveur → client) : afficher une info custom à l'écran, déclencher un effet visuel.
- **C2S** (client → serveur) : signaler qu'on a appuyé sur une touche custom, valider une
  action d'un écran.

> ⚠️ **Règle de sécurité absolue :** le **serveur fait autorité**. Ne fais **jamais**
> confiance aux données venant du client (un client modifié peut mentir). Valide tout côté
> serveur.

---

## 2. L'API networking de 1.20.5+ / 1.21 : les Payloads

Depuis 1.20.5, le réseau utilise des **`CustomPayload`** : des objets typés (souvent des
**records**) avec un **codec** pour la (dé)sérialisation. C'est plus sûr que l'ancien
système de buffers bruts.

Trois étapes :
1. **Définir** un payload (record + `Id` + `Codec`).
2. **Enregistrer** son type (`PayloadTypeRegistry`).
3. **Envoyer** et **recevoir** (`ServerPlayNetworking` / `ClientPlayNetworking`).

---

## 3. Définir un payload

```java
package com.exemple.monmod.networking;

import com.exemple.monmod.MonMod;
import net.minecraft.network.RegistryByteBuf;
import net.minecraft.network.codec.PacketCodec;
import net.minecraft.network.codec.PacketCodecs;
import net.minecraft.network.packet.CustomPayload;

// Un payload qui transporte un simple message texte
public record MessagePayload(String message) implements CustomPayload {

    // Identifiant unique du type de paquet
    public static final CustomPayload.Id<MessagePayload> ID =
            new CustomPayload.Id<>(MonMod.id("message"));

    // Codec : comment écrire/lire le contenu (ici une String)
    public static final PacketCodec<RegistryByteBuf, MessagePayload> CODEC =
            PacketCodec.tuple(
                    PacketCodecs.STRING, MessagePayload::message,
                    MessagePayload::new
            );

    @Override
    public Id<? extends CustomPayload> getId() {
        return ID;
    }
}
```

> 🧠 Le **record** porte les données ; l'**`Id`** identifie le type ; le **`Codec`** décrit
> comment le transformer en octets. Pour plusieurs champs, on enchaîne dans
> `PacketCodec.tuple(...)`.

---

## 4. Enregistrer le type de payload

Dans `onInitialize()` (côté commun), on déclare le **sens** du paquet :

```java
import net.fabricmc.fabric.api.networking.v1.PayloadTypeRegistry;

public class ModNetworking {
    public static void register() {
        // Paquet du serveur VERS le client (S2C)
        PayloadTypeRegistry.playS2C().register(MessagePayload.ID, MessagePayload.CODEC);

        // Paquet du client VERS le serveur (C2S)
        PayloadTypeRegistry.playC2S().register(ActionPayload.ID, ActionPayload.CODEC);
    }
}
```

---

## 5. Serveur → Client (S2C) : envoyer

Côté **serveur**, on envoie à un joueur précis :

```java
import net.fabricmc.fabric.api.networking.v1.ServerPlayNetworking;

ServerPlayerEntity joueur = ...;
ServerPlayNetworking.send(joueur, new MessagePayload("Bravo, tu as gagné !"));
```

Côté **client**, on **reçoit** (à enregistrer dans `onInitializeClient`) :

```java
import net.fabricmc.fabric.api.client.networking.v1.ClientPlayNetworking;

ClientPlayNetworking.registerGlobalReceiver(MessagePayload.ID, (payload, context) -> {
    // context.client() = MinecraftClient ; exécuter sur le thread client :
    context.client().execute(() -> {
        // Sécurité : on est sur le thread de rendu
        context.client().inGameHud.setOverlayMessage(
                net.minecraft.text.Text.literal(payload.message()), false);
    });
});
```

> ⚠️ Le receveur est appelé sur le **thread réseau**. Pour toucher au jeu (rendu, HUD),
> repasse sur le thread principal avec **`context.client().execute(() -> ...)`** (l'équivalent
> du « async → sync » de Spigot).

---

## 6. Client → Serveur (C2S) : envoyer

Côté **client** (ex. sur appui d'une touche custom) :

```java
ClientPlayNetworking.send(new ActionPayload("saut_special"));
```

Côté **serveur**, on **reçoit et valide** :

```java
import net.fabricmc.fabric.api.networking.v1.ServerPlayNetworking;

ServerPlayNetworking.registerGlobalReceiver(ActionPayload.ID, (payload, context) -> {
    ServerPlayerEntity joueur = context.player();
    context.server().execute(() -> {
        // ✅ VALIDER côté serveur avant d'agir !
        if (!joueur.getItemCooldownManager().isCoolingDown(ModItems.BATON_FOUDRE)) {
            // exécuter l'action de façon autoritaire
        }
    });
});
```

> 🧠 Encore le pattern : le receveur tourne sur le thread réseau → `context.server().execute(...)`
> pour agir sur le monde. Et **toujours valider** : ne fais pas l'action juste parce que le
> client l'a demandée.

---

## 7. Récapitulatif des sens

```
         S2C (serveur → client)                 C2S (client → serveur)
   send : ServerPlayNetworking.send(joueur,    send : ClientPlayNetworking.send(payload)
          payload)
 reçoit : ClientPlayNetworking                reçoit : ServerPlayNetworking
          .registerGlobalReceiver(...)                 .registerGlobalReceiver(...)
```

| | S2C | C2S |
|---|-----|-----|
| Enregistrer le type | `playS2C().register(...)` | `playC2S().register(...)` |
| Envoyer | `ServerPlayNetworking.send` | `ClientPlayNetworking.send` |
| Recevoir | `ClientPlayNetworking.registerGlobalReceiver` | `ServerPlayNetworking.registerGlobalReceiver` |

---

## 📝 Exercices

1. Crée un `MessagePayload` (String) et enregistre-le en S2C.
2. Quand un joueur exécute `/notif <texte>`, envoie ce texte au client, qui l'affiche en
   barre d'action.
3. Crée un `ActionPayload` C2S et fais valider l'action côté serveur (avec un message log).
4. Ajoute un second champ (un `int`) à un payload via `PacketCodec.tuple` à 4 arguments.

---

## 🧠 Ce qu'il faut retenir

- Client et serveur communiquent par **paquets** ; le **serveur fait autorité** (ne crois jamais le client).
- En 1.21, un paquet = **payload** (record + `Id` + `Codec`), enregistré via `PayloadTypeRegistry`.
- **S2C** : `ServerPlayNetworking.send` / `ClientPlayNetworking.registerGlobalReceiver`.
- **C2S** : `ClientPlayNetworking.send` / `ServerPlayNetworking.registerGlobalReceiver`.
- Dans un receveur, repasse sur le bon thread avec **`context.client()/server().execute(...)`**.

---

[⬅️ Précédent](./11-permissions.md) | [Sommaire](./README.md) | [Suivant : Les Mixins ➡️](./13-mixins.md)
