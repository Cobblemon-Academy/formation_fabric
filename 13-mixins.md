# Chapitre 13 — Les Mixins

[⬅️ Précédent](./12-networking.md) | [Sommaire](./README.md) | [Suivant ➡️](./14-datagen.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est un Mixin et quand l'utiliser.
- Écrire un Mixin avec `@Inject`.
- Comprendre les points d'injection (`@At`) et le `CallbackInfo`.
- Connaître les autres injecteurs et les bonnes pratiques.

---

## 1. Pourquoi les Mixins ?

La Fabric API couvre les besoins **courants** (events, registres…). Mais parfois, tu veux
modifier un comportement du jeu pour lequel **aucun event n'existe**. C'est là
qu'interviennent les **Mixins** : ils **injectent ton code à l'intérieur** d'une classe de
Minecraft, à un endroit précis.

```
Classe du jeu :  PlayerEntity { ... tick() { ...code vanilla... } }
                                         ▲
Ton Mixin :  @Inject(method="tick", at=@At("HEAD"))  → ton code s'exécute ici
```

> ⚠️ Les Mixins sont **puissants mais délicats** : tu touches au cœur du jeu. Une erreur
> peut crasher Minecraft ou créer des incompatibilités. À utiliser **seulement quand
> nécessaire**.

---

## 2. Anatomie d'un Mixin

Un Mixin est une classe annotée **`@Mixin(ClasseCible.class)`**, placée dans le package
déclaré dans `monmod.mixins.json` (chapitre 02).

```java
package com.exemple.monmod.mixin;

import net.minecraft.entity.player.PlayerEntity;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

@Mixin(PlayerEntity.class)   // ← la classe du jeu qu'on modifie
public class PlayerEntityMixin {

    // S'injecte au DÉBUT de la méthode tick() de PlayerEntity
    @Inject(method = "tick", at = @At("HEAD"))
    private void monmod$auDebutDuTick(CallbackInfo ci) {
        // 'this' est en réalité un PlayerEntity (cast autorisé)
        // ton code custom exécuté à chaque tick du joueur
    }
}
```

Puis déclare-le dans `monmod.mixins.json` :

```json
{
  "package": "com.exemple.monmod.mixin",
  "compatibilityLevel": "JAVA_21",
  "mixins": ["PlayerEntityMixin"],
  "injectors": { "defaultRequire": 1 }
}
```

> 🧠 Convention : préfixe tes méthodes injectées par `monmod$` pour éviter les **collisions**
> avec d'autres mods qui mixent la même classe. C'est une bonne pratique importante.

---

## 3. Les points d'injection (`@At`)

`@At` indique **où** s'injecter dans la méthode :

| `@At` | Position |
|-------|----------|
| `@At("HEAD")` | tout au **début** de la méthode |
| `@At("TAIL")` | tout à la **fin** (avant le dernier return) |
| `@At("RETURN")` | à **chaque** instruction `return` |
| `@At(value="INVOKE", target="...")` | juste avant un **appel de méthode** précis |

```java
@Inject(method = "tick", at = @At("TAIL"))
private void monmod$aLaFinDuTick(CallbackInfo ci) { ... }
```

---

## 4. Annuler le comportement vanilla (`cancellable`)

Avec `cancellable = true`, ton injection peut **annuler** la méthode d'origine via le
`CallbackInfo` :

```java
@Inject(method = "damage", at = @At("HEAD"), cancellable = true)
private void monmod$annulerDegats(DamageSource source, float amount, CallbackInfoReturnable<Boolean> cir) {
    if (/* condition : joueur invincible custom */ false) {
        cir.setReturnValue(false);   // la méthode renvoie false et s'arrête
    }
}
```

- Méthode **`void`** → `CallbackInfo ci` → `ci.cancel()`.
- Méthode **qui renvoie une valeur** → `CallbackInfoReturnable<T> cir` →
  `cir.setReturnValue(valeur)` (annule **et** impose le retour).

> 🧠 `setReturnValue` est l'équivalent « ultime » du `setCancelled` : tu remplaces
> carrément ce que la méthode renvoie.

---

## 5. Accéder à `this` (l'instance ciblée)

Dans un Mixin sur `PlayerEntity`, `this` **est** un `PlayerEntity` à l'exécution. Pour
l'utiliser proprement, on caste :

```java
@Inject(method = "tick", at = @At("HEAD"))
private void monmod$tick(CallbackInfo ci) {
    PlayerEntity joueur = (PlayerEntity) (Object) this;
    if (joueur.getHealth() < 5) {
        // ...
    }
}
```

Le double cast `(PlayerEntity)(Object) this` est l'idiome standard (le compilateur ne sait
pas que ton Mixin « devient » la classe cible).

---

## 6. Les autres types d'injecteurs (aperçu)

| Annotation | Usage |
|------------|-------|
| `@Inject` | insérer du code à un point donné (le plus courant) |
| `@Redirect` | **remplacer** un appel de méthode/accès par le tien |
| `@ModifyArg` | modifier un **argument** passé à un appel |
| `@ModifyVariable` | modifier une **variable locale** |
| `@Accessor` | accéder à un champ **privé** du jeu |
| `@Invoker` | appeler une méthode **privée** du jeu |

`@Accessor` et `@Invoker` (les « accessor mixins ») sont très utiles pour **lire** des
champs privés sans tout réécrire :

```java
@Mixin(SomeClass.class)
public interface SomeClassAccessor {
    @Accessor("champPrive")
    int monmod$getChampPrive();
}
```

---

## 7. Quand NE PAS utiliser un Mixin

✅ **Utilise un Mixin si :** aucun event/hook de la Fabric API ne couvre ton besoin, et tu
dois vraiment modifier le comportement interne du jeu.

❌ **Évite si :** la Fabric API propose déjà un event (utilise-le, c'est plus stable), ou si
tu peux faire la même chose par les registres/API normales.

> 🧠 **Hiérarchie de préférence :** API normale → event Fabric API → **Mixin en dernier
> recours**. Les Mixins sont fragiles entre versions et peuvent entrer en conflit entre mods.

---

## 8. Déboguer un Mixin

- Un crash au lancement mentionnant « Mixin apply failed » = ta cible (`method`, `target`)
  ne correspond pas. Vérifie le **nom** et la **signature** (avec `genSources`).
- `defaultRequire: 1` impose que le Mixin **s'applique** ; s'il échoue, le jeu crashe (utile
  pour repérer les erreurs tôt).
- Active les exports Mixin (`-Dmixin.debug.export=true`) pour inspecter le bytecode généré
  (avancé).

---

## 📝 Exercices

1. Crée un Mixin sur `PlayerEntity` qui logge un message au `HEAD` de `tick()` (attention :
   filtre pour ne pas spammer — par ex. une fois toutes les 100 ticks).
2. Crée un Mixin `cancellable` qui empêche le joueur de prendre des dégâts de chute (méthode
   à repérer via `genSources`).
3. Crée un `@Accessor` pour lire un champ privé d'une classe du jeu et l'afficher.
4. Réfléchis : pour « message à la connexion », vaut-il mieux un Mixin ou l'event du
   chapitre 09 ? (Réponse : l'**event**.)

---

## 🧠 Ce qu'il faut retenir

- Un **Mixin** injecte ton code **dans** une classe du jeu (`@Mixin(Cible.class)` + `@Inject`).
- `@At` choisit l'endroit (`HEAD`, `TAIL`, `RETURN`, `INVOKE`).
- `cancellable = true` + `ci.cancel()` / `cir.setReturnValue(...)` annule le vanilla.
- `@Accessor` / `@Invoker` accèdent aux membres **privés** du jeu.
- **Préférence :** API → event Fabric → **Mixin en dernier recours** (fragile, conflits possibles).

---

[⬅️ Précédent](./12-networking.md) | [Sommaire](./README.md) | [Suivant : La génération de données ➡️](./14-datagen.md)
