# Building from Source

## Requirements

- **Java 25** or later (must match `java_version` in `gradle.properties`, which the Gradle toolchain uses)
- **Git**

No other tools are needed. The Gradle wrapper (Gradle 9.6.0) is included in the repo.

---

## Steps

```bash
git clone https://github.com/scr0ols/SoundTweaks.git
cd SoundTweaks
./gradlew build
```

On Windows:

```text
gradlew.bat build
```

`build` builds both loaders. The mod jars are at:

```text
fabric/build/libs/fabric-soundtweaks-<version>.jar
neoforge/build/libs/neoforge-soundtweaks-<version>.jar
```

For the current release, `<version>` is `1.3.1+26.3`. Use the jar for your loader, and ignore the ones with `-sources` in the name.

To build a single loader:

```bash
./gradlew :fabric:build
./gradlew :neoforge:build
```

---

## Running in a dev environment

To launch a Minecraft client with the mod loaded for testing, pick the loader:

```bash
./gradlew :fabric:runClient
./gradlew :neoforge:runClient
```

The Fabric run starts with Fabric Loader and Fabric API. The NeoForge run starts with NeoForge. Each loader module keeps its own `run/` directory for the game data, separate from your normal `.minecraft`.

---

## Tests

The unit tests live in `common/src/test`. Run them with:

```bash
./gradlew test
```

---

## Project structure

The project is split into three Gradle modules: `common`, `fabric` and `neoforge`. Code that does not need a loader API goes in `common`, and each loader module compiles it into its own jar.

<details>
<summary>Project structure</summary>

```text
common/
  src/main/java/com/scr0ols/soundtweaks/
    SoundTweaks.java               Shared mod class
    Platform.java                  Loader-supplied facts (config directory)
    SoundCategory.java             Sound category enum with prefix matching
    SoundRegistry.java             Registers all game sounds on startup
    MissingBlockRegistry.java      Block entries not in the sound event registry
    VolumeConfig.java              Persistent config for sounds and blocks
    PresetConfig.java              Preset data and persistence
    VolumeResolver.java            Resolves effective volume at playback time
    SoundDeduplicationConfig.java  Sound deduplication config
    ShortcutKeyMigration.java      One-time conversion of saved preset shortcuts from GLFW key codes to SDL scancodes
    PerfStats.java                 Performance stats

    layout/                        Screen and dialog layout calculations (Rect, MainScreenLayout, PresetsScreenLayout, ...)

  src/client/java/com/scr0ols/soundtweaks/client/
    ClientLogic.java               Client behaviour shared by every loader (the loader only registers keybinds and forwards events)
    SoundDisplayHelper.java        Display name formatting for sounds

    gui/
      SoundTweaksScreen.java       Main screen (opened with K)
      PresetsScreen.java           Preset management screen
      SoundListWidget.java         Scrollable list of sound/block entries
      FilterDropdown.java          Reusable category/object dropdown
      ...                          (slider buttons, preset editor widgets, import dialog)

    mixin/
      SoundEngineMixin.java        Intercepts SoundEngine.play() to apply volume
      SoundEngineAccessor.java     Accessor for SoundEngine internals
      AbstractSoundInstanceMixin.java
      LevelMixin.java              Intercepts block-level sound playback

  src/main/resources/assets/soundtweaks/
    icon.png
    lang/                          Translation files (en_us.json, pt_pt.json, ...)

  src/test/java/                   Unit tests (layout and shortcut migration)

fabric/
  src/main/java/com/scr0ols/soundtweaks/fabric/
    SoundTweaksFabric.java         Fabric main entrypoint
  src/client/java/com/scr0ols/soundtweaks/fabric/
    SoundTweaksFabricClient.java   Fabric client entrypoint
  src/main/resources/
    fabric.mod.json
    soundtweaks.mixins.json        Common mixin config (empty list)
  src/client/resources/
    soundtweaks.client.mixins.json Client mixin config

neoforge/
  src/main/java/com/scr0ols/soundtweaks/neoforge/
    SoundTweaksNeoForge.java       NeoForge entrypoint
    SoundTweaksNeoForgeClient.java NeoForge client entrypoint
  src/main/templates/META-INF/
    neoforge.mods.toml             Mod metadata template, filled in at build time
  src/main/resources/
    soundtweaks.mixins.json        Mixin config
    assets/soundtweaks/banner.png
```

</details>

---

## Dependencies

Defined in ['gradle.properties'](https://github.com/scr0ols/SoundTweaks/blob/main/gradle.properties).

## License

[GPL-3.0](https://github.com/scr0ols/SoundTweaks/blob/main/LICENSE)
