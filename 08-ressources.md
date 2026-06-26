# Chapitre 08 — Les ressources (assets)

[⬅️ Précédent](./07-groupes-creatifs.md) | [Sommaire](./README.md) | [Suivant ➡️](./09-evenements.md)

---

## 🎯 Objectifs

- Donner une **texture** et un **nom** à un item.
- Fournir les fichiers JSON de **modèle** et de **blockstate** d'un bloc.
- Comprendre l'arborescence `assets/`.
- Traduire son mod.

---

## 1. Pourquoi mes items sont roses et noirs ?

Le rose/noir (« missing texture »), c'est Minecraft qui dit : **« je n'ai pas de modèle ou
de texture pour ça »**. Les items/blocs custom ont besoin de fichiers de **ressources**
(côté client) que tu places dans `src/main/resources/assets/monmod/`.

> 🧠 Le **code** (chapitres précédents) crée l'objet ; les **ressources** lui donnent une
> apparence et un nom. Les deux sont nécessaires.

---

## 2. L'arborescence des assets

```
src/main/resources/assets/monmod/
├── lang/
│   └── fr_fr.json                 (traductions)
├── textures/
│   ├── item/
│   │   └── ruby.png               (16×16)
│   └── block/
│       └── bloc_de_rubis.png      (16×16)
├── models/
│   ├── item/
│   │   ├── ruby.json
│   │   └── bloc_de_rubis.json
│   └── block/
│       └── bloc_de_rubis.json
└── blockstates/
    └── bloc_de_rubis.json
```

⚠️ Le dossier **doit** porter le nom de ton **modid** (`monmod`).

---

## 3. Donner une apparence à un ITEM

### a) La texture
Place une image **16×16** PNG : `textures/item/ruby.png`.

### b) Le modèle d'item
`models/item/ruby.json` — pour un item plat classique :

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "monmod:item/ruby"
  }
}
```

- `item/generated` = modèle plat standard (la plupart des items).
- `layer0` pointe vers `textures/item/ruby.png` (sans l'extension, avec le modid).

Lance `runClient` : ton ruby a maintenant sa **texture** ! ✅

---

## 4. Donner une apparence à un BLOC

Un bloc demande **3 fichiers** JSON (en plus de la texture).

### a) La texture
`textures/block/bloc_de_rubis.png` (16×16).

### b) Le blockstate
`blockstates/bloc_de_rubis.json` — relie l'état du bloc à un modèle :

```json
{
  "variants": {
    "": { "model": "monmod:block/bloc_de_rubis" }
  }
}
```

(Le `""` = l'état par défaut. Un bloc orientable aurait plusieurs variantes.)

### c) Le modèle de bloc
`models/block/bloc_de_rubis.json` — un cube avec la même texture sur toutes les faces :

```json
{
  "parent": "minecraft:block/cube_all",
  "textures": {
    "all": "monmod:block/bloc_de_rubis"
  }
}
```

### d) Le modèle d'item du bloc
`models/item/bloc_de_rubis.json` — pour l'afficher dans l'inventaire, on hérite du modèle
de bloc :

```json
{
  "parent": "monmod:block/bloc_de_rubis"
}
```

> 🧠 Récapitulatif bloc : **1 texture + 3 JSON** (blockstate, modèle de bloc, modèle
> d'item). C'est verbeux : le chapitre 14 (**datagen**) montrera comment **générer** tout
> ça automatiquement.

---

## 5. Traduire : le fichier de langue

Sans traduction, tes items affichent leur clé brute (`item.monmod.ruby`). Le fichier
`lang/fr_fr.json` donne les **noms lisibles** :

```json
{
  "item.monmod.ruby": "Rubis",
  "item.monmod.amulette": "Amulette ancienne",
  "block.monmod.bloc_de_rubis": "Bloc de rubis",
  "itemgroup.monmod.general": "Mon Mod"
}
```

Format des clés :
- Item : `item.<modid>.<nom>`
- Bloc : `block.<modid>.<nom>`
- Onglet : `itemgroup.<modid>.<nom>`

> 💡 Fournis aussi **`en_us.json`** (anglais) : c'est la langue de **secours** du jeu. Sans
> elle, des outils peuvent signaler des traductions manquantes. Tu peux faire les deux.

---

## 6. Recharger les ressources sans relancer

En jeu, après avoir modifié des assets, appuie sur **F3 + T** pour **recharger** les
ressources sans redémarrer le client. Très pratique pour itérer sur les textures/modèles.

> ⚠️ F3+T recharge les **ressources** (assets), pas le **code Java**. Un changement de code
> nécessite de relancer `runClient`.

---

## 7. Vérifier ses erreurs

Si un item reste rose/noir, vérifie dans la console les messages du type :
```
Unable to load model: 'monmod:item/ruby'
```
Causes fréquentes :
- mauvais **chemin** ou **nom** de fichier (sensible à la casse),
- modid mal orthographié dans le JSON,
- texture absente ou mal nommée,
- JSON invalide (virgule en trop…).

---

## 📝 Exercices

1. Donne une texture et le nom « Rubis » à ton item `ruby`.
2. Fais apparaître correctement ton `bloc_de_rubis` (les 4 fichiers + texture).
3. Traduis ton onglet créatif et au moins 3 items en français.
4. Modifie une texture en jeu et recharge avec F3+T pour voir le changement.

---

## 🧠 Ce qu'il faut retenir

- Les **assets** (client) vivent dans `resources/assets/<modid>/`.
- Item = **texture** + **modèle** (`item/generated`, `layer0`).
- Bloc = **texture** + **blockstate** + **modèle de bloc** + **modèle d'item** (3 JSON).
- Les **noms** se définissent dans `lang/fr_fr.json` (clés `item.modid.nom`, `block.modid.nom`).
- **F3+T** recharge les ressources ; le **datagen** (ch. 14) automatise ces JSON.

---

[⬅️ Précédent](./07-groupes-creatifs.md) | [Sommaire](./README.md) | [Suivant : Les événements ➡️](./09-evenements.md)
