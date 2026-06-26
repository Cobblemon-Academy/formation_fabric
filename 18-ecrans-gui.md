# Chapitre 18 — Écrans & interfaces (GUI)

[⬅️ Précédent](./17-entites-custom.md) | [🏠 Sommaire](./README.md)

> 🎓 **Chapitre avancé.** On manipule ici le rendu et le réseau : assure-toi d'être à
> l'aise avec la séparation client/serveur (chapitres 03, 09, 12).

---

## 🎯 Objectifs

- Comprendre l'architecture des GUI à conteneur (`ScreenHandler` + `Screen`).
- Créer un menu avec des **slots** (un coffre portable).
- Gérer le **shift-clic** (`quickMove`).
- Ouvrir l'écran depuis un item.

---

## 1. L'architecture d'une GUI à slots

Une interface avec des **slots** (comme un coffre, un four) repose sur **deux** classes
qui vivent de **deux côtés** :

```
        SERVEUR (logique)                 CLIENT (rendu)
   ┌────────────────────────┐       ┌──────────────────────┐
   │ ScreenHandler          │◄─────►│ Screen                │
   │  - les slots           │ sync  │  - dessine le fond    │
   │  - l'inventaire        │       │  - affiche les items  │
   │  - quickMove / canUse  │       │  - gère la souris     │
   └────────────────────────┘       └──────────────────────┘
```

- Le **`ScreenHandler`** (commun, mais c'est la **logique**) gère les slots et le contenu.
  Minecraft **synchronise** automatiquement son état entre serveur et client.
- Le **`Screen`** (client) **dessine** l'interface.

> 🧠 Tu ne gères **pas** la synchro des items toi-même : le moteur de `ScreenHandler` s'en
> charge. Tu décris les **slots**, le jeu fait le reste. C'est l'inverse du « GUI par
> inventaire » de Spigot où tu interceptes chaque clic.

On va créer un **coffre portable** : un item qui ouvre 9 slots de rangement.

---

## 2. Enregistrer le `ScreenHandlerType`

```java
package com.exemple.monmod.screen;

import com.exemple.monmod.MonMod;
import net.minecraft.registry.*;
import net.minecraft.resource.featuretoggle.FeatureFlags;
import net.minecraft.screen.ScreenHandlerType;

public class ModScreenHandlers {

    public static final ScreenHandlerType<CoffrePortableScreenHandler> COFFRE_PORTABLE =
        Registry.register(Registries.SCREEN_HANDLER, MonMod.id("coffre_portable"),
            new ScreenHandlerType<>(CoffrePortableScreenHandler::new,
                                    FeatureFlags.VANILLA_FEATURES));

    public static void register() {
        MonMod.LOGGER.info("ScreenHandlers enregistrés.");
    }
}
```

Appelle `ModScreenHandlers.register()` dans `onInitialize()`.

> 🟣 Pour passer des **données supplémentaires** à l'ouverture (ex. la position d'un bloc),
> on utilise un **`ExtendedScreenHandlerType`** avec un `Codec` (comme les payloads du
> chapitre 12). Ici, on reste sur le type simple.

---

## 3. Le `ScreenHandler` (logique des slots)

```java
package com.exemple.monmod.screen;

import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.entity.player.PlayerInventory;
import net.minecraft.inventory.Inventory;
import net.minecraft.inventory.SimpleInventory;
import net.minecraft.item.ItemStack;
import net.minecraft.screen.ScreenHandler;
import net.minecraft.screen.slot.Slot;

public class CoffrePortableScreenHandler extends ScreenHandler {

    private final Inventory inventory;
    private static final int TAILLE = 9;   // 9 slots de rangement

    // ── Constructeur CLIENT : appelé par le ScreenHandlerType (syncId + inv joueur) ──
    public CoffrePortableScreenHandler(int syncId, PlayerInventory playerInventory) {
        this(syncId, playerInventory, new SimpleInventory(TAILLE));
    }

    // ── Constructeur complet (serveur fournit l'inventaire réel) ──
    public CoffrePortableScreenHandler(int syncId, PlayerInventory playerInventory,
                                       Inventory inventory) {
        super(ModScreenHandlers.COFFRE_PORTABLE, syncId);
        this.inventory = inventory;
        inventory.onOpen(playerInventory.player);

        // 1) Nos slots custom (une rangée de 9)
        for (int col = 0; col < TAILLE; col++) {
            this.addSlot(new Slot(inventory, col, 8 + col * 18, 18));
        }

        // 2) L'inventaire du joueur (3 rangées)
        for (int row = 0; row < 3; row++) {
            for (int col = 0; col < 9; col++) {
                this.addSlot(new Slot(playerInventory, col + row * 9 + 9,
                        8 + col * 18, 50 + row * 18));
            }
        }
        // 3) La barre d'action (hotbar)
        for (int col = 0; col < 9; col++) {
            this.addSlot(new Slot(playerInventory, col, 8 + col * 18, 108));
        }
    }

    @Override
    public boolean canUse(PlayerEntity player) {
        return this.inventory.canPlayerUse(player);
    }

    // ── Shift-clic : déplace l'item entre les sections ──
    @Override
    public ItemStack quickMove(PlayerEntity player, int index) {
        ItemStack resultat = ItemStack.EMPTY;
        Slot slot = this.slots.get(index);

        if (slot != null && slot.hasStack()) {
            ItemStack original = slot.getStack();
            resultat = original.copy();

            if (index < TAILLE) {
                // depuis nos slots → vers l'inventaire du joueur
                if (!this.insertItem(original, TAILLE, this.slots.size(), true)) {
                    return ItemStack.EMPTY;
                }
            } else {
                // depuis l'inventaire du joueur → vers nos slots
                if (!this.insertItem(original, 0, TAILLE, false)) {
                    return ItemStack.EMPTY;
                }
            }

            if (original.isEmpty()) {
                slot.setStack(ItemStack.EMPTY);
            } else {
                slot.markDirty();
            }
        }
        return resultat;
    }
}
```

> 🧠 **Les coordonnées des slots** (`8 + col*18`, etc.) correspondent aux pixels de la
> texture de fond. `8` et `18` sont les valeurs vanilla standard (un slot fait 18 px). On
> ajoute toujours : nos slots **puis** l'inventaire joueur (3 rangées) **puis** la hotbar.

> ⚠️ La méthode **`quickMove`** (shift-clic) est **obligatoire** : sans elle, le shift-clic
> plante. Le code ci-dessus est le **patron standard** à réutiliser ; adapte juste `TAILLE`.

---

## 4. La texture de fond

Place une image de conteneur dans
`assets/monmod/textures/gui/container/coffre_portable.png`.

- Taille classique : **176 × 166** pixels (les dimensions par défaut d'un `HandledScreen`).
- Tu peux partir de la texture du coffre vanilla et l'adapter à 9 slots.

---

## 5. Le `Screen` (rendu, côté client)

```java
package com.exemple.monmod.client.screen;

import com.exemple.monmod.MonMod;
import com.exemple.monmod.screen.CoffrePortableScreenHandler;
import net.minecraft.client.gui.DrawContext;
import net.minecraft.client.gui.screen.ingame.HandledScreen;
import net.minecraft.entity.player.PlayerInventory;
import net.minecraft.text.Text;
import net.minecraft.util.Identifier;

public class CoffrePortableScreen extends HandledScreen<CoffrePortableScreenHandler> {

    private static final Identifier TEXTURE =
            MonMod.id("textures/gui/container/coffre_portable.png");

    public CoffrePortableScreen(CoffrePortableScreenHandler handler,
                                PlayerInventory inventory, Text title) {
        super(handler, inventory, title);
    }

    @Override
    protected void drawBackground(DrawContext context, float delta, int mouseX, int mouseY) {
        int x = (width - backgroundWidth) / 2;     // centrer horizontalement
        int y = (height - backgroundHeight) / 2;   // centrer verticalement
        context.drawTexture(TEXTURE, x, y, 0, 0, backgroundWidth, backgroundHeight);
    }

    @Override
    public void render(DrawContext context, int mouseX, int mouseY, float delta) {
        super.render(context, mouseX, mouseY, delta);
        drawMouseoverTooltip(context, mouseX, mouseY);   // tooltips des items survolés
    }

    @Override
    protected void init() {
        super.init();
        // centrer le titre
        titleX = (backgroundWidth - textRenderer.getWidth(title)) / 2;
    }
}
```

> 🟣 **Sensible à la version :** la signature de `DrawContext.drawTexture(...)` change
> souvent entre versions de Minecraft (ajout des dimensions de texture, puis d'un
> `RenderLayer` en 1.21.2+). Le code ci-dessus vise **1.21.1** ; si le compilateur
> proteste, regarde l'auto-complétion de `drawTexture` pour ta version exacte.

---

## 6. Enregistrer le Screen (client)

On relie le `ScreenHandlerType` à son `Screen` dans `onInitializeClient()` :

```java
// MonModClient.onInitializeClient()
import net.minecraft.client.gui.screen.ingame.HandledScreens;

HandledScreens.register(ModScreenHandlers.COFFRE_PORTABLE, CoffrePortableScreen::new);
```

> ⚠️ C'est du code **client** → dans `onInitializeClient`, jamais dans `onInitialize`. Le
> serveur dédié n'a pas d'écran : il ne connaît que le `ScreenHandler`.

---

## 7. Ouvrir l'écran depuis un item

Côté serveur, on appelle `openHandledScreen` avec une **fabrique** qui crée le
`ScreenHandler` :

```java
// Dans le use() de ton item "coffre portable"
import net.minecraft.screen.SimpleNamedScreenHandlerFactory;

@Override
public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
    if (!world.isClient() && user instanceof ServerPlayerEntity serveurJoueur) {
        serveurJoueur.openHandledScreen(new SimpleNamedScreenHandlerFactory(
            (syncId, playerInventory, player) ->
                new CoffrePortableScreenHandler(syncId, playerInventory),
            Text.literal("Coffre Portable")
        ));
    }
    return TypedActionResult.success(user.getStackInHand(hand));
}
```

Teste : `runClient`, clic droit avec l'item → l'écran s'ouvre avec 9 slots. ✅

> 🧠 `openHandledScreen` déclenche tout : le serveur crée le `ScreenHandler`, l'envoie au
> client, qui ouvre le `Screen` enregistré. Tu n'as **rien** à synchroniser à la main.

---

## 8. ⚠️ La persistance du contenu

Avec `new SimpleInventory(9)`, le contenu est **temporaire** : il est **perdu** à la
fermeture (chaque ouverture crée un inventaire neuf). C'est voulu pour un exemple simple.

Pour un rangement **persistant**, il faut **stocker** l'inventaire quelque part :
- dans un **BlockEntity** (pour un bloc-coffre custom) — l'approche standard ;
- dans les **composants de données** de l'ItemStack (pour un vrai « sac » qui garde son
  contenu) — plus avancé en 1.21 (`ContainerComponent`).

Ces deux pistes dépassent ce chapitre, mais le **ScreenHandler/Screen** que tu viens
d'écrire reste **identique** : seule la **source** de l'inventaire change.

---

## 9. Récapitulatif des pièces

```
ModScreenHandlers.COFFRE_PORTABLE   → enregistré (commun)         [chapitre §2]
CoffrePortableScreenHandler         → slots + quickMove (commun)  [§3]
texture gui/container/...png        → le fond (assets)            [§4]
CoffrePortableScreen                → rendu (client)              [§5]
HandledScreens.register(...)        → liaison (client)            [§6]
openHandledScreen(factory)          → ouverture (serveur)         [§7]
```

> 🧠 C'est **toujours** ce schéma pour une GUI à slots : type + handler (commun), texture +
> screen + register (client), open (serveur). Que ce soit un four, une machine ou un sac.

---

## 📝 Exercices

1. Crée le « coffre portable » 9 slots complet et ouvre-le depuis un item.
2. Passe-le à **27 slots** (3 rangées) : adapte `TAILLE`, les boucles de slots et la
   texture (ajuste `backgroundHeight`).
3. Ajoute un titre centré et vérifie les tooltips au survol.
4. (Avancé) Empêche un certain item (ex. la bedrock) d'être placé dans tes slots en créant
   une sous-classe de `Slot` qui redéfinit `canInsert`.
5. (Réflexion) Quelle pièce changerais-tu pour rendre le contenu **persistant** ? (Indice :
   la source de l'`Inventory`.)

---

## 🧠 Ce qu'il faut retenir

- Une GUI à slots = **`ScreenHandler`** (commun, logique/slots) + **`Screen`** (client, rendu) ; la synchro est **automatique**.
- Enregistre un **`ScreenHandlerType`** (commun) et lie le `Screen` avec **`HandledScreens.register`** (client).
- Ajoute les slots dans l'ordre : **custom → inventaire joueur → hotbar** ; implémente **`quickMove`** (shift-clic).
- Ouvre avec **`player.openHandledScreen(factory)`** côté serveur.
- `SimpleInventory` est **temporaire** ; pour persister, adosse l'inventaire à un **BlockEntity** ou aux **composants** de l'item.
- 🟣 Le rendu (`drawTexture`) est **sensible à la version** : adapte selon ta version exacte.

---

[⬅️ Précédent](./17-entites-custom.md) | [🏠 Retour au sommaire](./README.md)

🎉 **Bravo, tu sais désormais créer des entités et des interfaces complètes !** Ce sont
deux des compétences les plus demandées en modding Fabric. 🚀
