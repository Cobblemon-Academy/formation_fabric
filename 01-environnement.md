# Chapitre 01 — Environnement & création du projet

[⬅️ Précédent](./00-introduction.md) | [Sommaire](./README.md) | [Suivant ➡️](./02-anatomie-mod.md)

---

## 🎯 Objectifs

- Installer Java 21 et IntelliJ.
- Générer un projet Fabric pour 1.21.1.
- Configurer **Loom 0.13.6** et **Loader 0.18.2**.
- Lancer le jeu de test avec `runClient`.

---

## 1. Java 21 et IntelliJ

Comme pour Spigot 1.21 :
- **JDK 21** (Temurin) : [adoptium.net](https://adoptium.net).
- **IntelliJ IDEA Community** : [jetbrains.com/idea](https://www.jetbrains.com/idea/).

Vérifie : `java -version` doit afficher 21.

---

## 2. Générer le projet (le plus simple)

Le moyen officiel : le **Fabric Template Mod Generator**.

1. Va sur **[fabricmc.net/develop/template](https://fabricmc.net/develop/template/)**.
2. Renseigne :
   - **Package name** : `com.exemple.monmod`
   - **Mod name** : `MonMod`
   - **Minecraft version** : `1.21.1`
   - Coche **Fabric API**.
3. Télécharge le `.zip`, décompresse-le, et **ouvre le dossier dans IntelliJ** (« Open »).

IntelliJ détecte Gradle et configure tout automatiquement (première synchro un peu longue).

> 💡 Alternative : cloner le dépôt **fabric-example-mod** sur GitHub. Le générateur reste
> le plus simple pour débuter.

---

## 3. Structure du projet généré

```
MonMod/
├── build.gradle              ← configuration Gradle + Loom
├── gradle.properties         ← les VERSIONS (à ajuster)
├── settings.gradle
└── src/main/
    ├── java/com/exemple/monmod/
    │   ├── MonMod.java            (entrypoint principal)
    │   └── MonModClient.java      (entrypoint client)
    └── resources/
        ├── fabric.mod.json       ← le manifeste du mod
        ├── monmod.mixins.json    ← config des Mixins
        └── assets/monmod/        ← textures, modèles, langues
```

---

## 4. Configurer `gradle.properties` (les versions)

C'est ici qu'on fixe **tes versions demandées** :

```properties
# Performances Gradle
org.gradle.jvmargs=-Xmx2G
org.gradle.parallel=true

# --- Versions Fabric ---
minecraft_version=1.21.1
yarn_mappings=1.21.1+build.3
loader_version=0.18.2

# Fabric API (dernière build pour 1.21.1)
fabric_version=0.102.0+1.21.1

# --- Ton mod ---
mod_version=1.0.0
maven_group=com.exemple
archives_base_name=monmod
```

---

## 5. Configurer `build.gradle` (Loom + dépendances)

```groovy
plugins {
    id 'fabric-loom' version '0.13.6'   // ← version Loom demandée
    id 'maven-publish'
}

version = project.mod_version
group = project.maven_group

base {
    archivesName = project.archives_base_name
}

repositories {
    // Dépôt pour la Fabric Permissions API (chapitre 11)
    maven {
        name = "Nucleoid (permissions)"
        url = "https://maven.nucleoid.xyz/"
    }
}

dependencies {
    // Le jeu + les mappings + le loader
    minecraft "com.mojang:minecraft:${project.minecraft_version}"
    mappings "net.fabricmc:yarn:${project.yarn_mappings}:v2"
    modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"

    // La Fabric API
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"

    // Fabric Permissions API (lucko) — 'include' = embarqué dans le jar (Jar-in-Jar)
    modImplementation include("me.lucko:fabric-permissions-api:0.3.1")
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.withType(JavaCompile).configureEach {
    it.options.release = 21
    it.options.encoding = "UTF-8"
}
```

> 🧠 **`modImplementation`** (et non `implementation`) indique à Loom qu'il s'agit de
> dépendances **de mod**, qu'il doit « remapper » pour fonctionner avec le jeu.
> **`include(...)`** embarque la dépendance dans ton `.jar` final pour que les joueurs
> n'aient pas à l'installer séparément (technique **Jar-in-Jar**).

Après modification, clique sur **« Reload Gradle »** (🐘).

---

## 6. ⚠️ Note de compatibilité des versions (à lire)

Tu as demandé **Loom 0.13.6** et **Loader 0.18.2**. Sois conscient de ceci :

- **Loom 0.13.6** est une version **ancienne** (époque MC 1.18–1.19). Officiellement, pour
  **1.21.1**, on utilise plutôt **Loom 1.7.x ou 1.8.x**. Avec une vieille version de Loom,
  la résolution des mappings/Minecraft 1.21.1 **peut échouer**.
- **Loader 0.18.2** : à l'heure d'écriture, les versions publiées du Loader tournent autour
  de **0.16.x**. Vérifie le numéro réellement disponible.

👉 **Si le projet refuse de se synchroniser ou de se construire**, ajuste **uniquement** ces
deux lignes vers des versions compatibles connues, par exemple :

```groovy
// build.gradle
id 'fabric-loom' version '1.7.4'
```
```properties
# gradle.properties
loader_version=0.16.5
```

> 🧠 **Bonne nouvelle :** ces numéros ne concernent que **l'outillage**. Tout le **code**
> que tu écriras dans cette formation (items, blocs, events, permissions…) reste
> **identique** quelle que soit la version de Loom/Loader. Tu n'auras rien à réécrire.

Pour connaître les versions exactes recommandées, le générateur de template
([fabricmc.net/develop](https://fabricmc.net/develop/)) affiche toujours les bons numéros
pour la version de Minecraft choisie.

---

## 7. Générer les sources (Minecraft lisible)

Pour explorer le code de Minecraft (avec les noms Yarn) et avoir l'auto-complétion, lance
une fois :

```bash
./gradlew genSources      # Mac/Linux
gradlew.bat genSources    # Windows
```

Cela décompile Minecraft avec les mappings : tu peux désormais **lire le code du jeu** dans
IntelliJ (très utile pour les Mixins).

---

## 8. Lancer le jeu de test

Loom fournit des tâches de lancement prêtes à l'emploi :

```bash
./gradlew runClient       # lance un client Minecraft avec ton mod
./gradlew runServer       # lance un serveur dédié avec ton mod
```

Dans IntelliJ, des configurations **« Minecraft Client »** et **« Minecraft Server »**
apparaissent aussi (bouton ▶). Lance **runClient** : un Minecraft s'ouvre, avec ton mod
déjà chargé. 🎉

> 💡 `runClient` permet aussi le **hot-swap** partiel : certaines modifs de code sont prises
> en compte sans relancer. Pour les changements structurels, relance le client.

---

## ✅ Checklist

- [ ] `java -version` = 21.
- [ ] Projet ouvert dans IntelliJ, Gradle synchronisé.
- [ ] `gradle.properties` configuré (versions).
- [ ] `genSources` exécuté.
- [ ] `runClient` ouvre Minecraft avec le mod.

---

## 🧠 Ce qu'il faut retenir

- Génère le projet via le **template officiel** (fabricmc.net/develop/template).
- Les **versions** se règlent dans `gradle.properties` ; **Loom** dans `build.gradle`.
- **`modImplementation`** pour les mods, **`include(...)`** pour embarquer (Jar-in-Jar).
- ⚠️ Loom 0.13.6 / Loader 0.18.2 sont vieux pour 1.21.1 → si ça casse, monte vers Loom 1.7+ / Loader 0.16.x.
- `genSources` (lire le jeu), `runClient` / `runServer` (tester).

---

[⬅️ Précédent](./00-introduction.md) | [Sommaire](./README.md) | [Suivant : Anatomie d'un mod ➡️](./02-anatomie-mod.md)
