# Aura · JavaFX build configuration

A reference for the Java 21 build and module settings of a desktop media player. The Maven artifact is named `AuraPlayer`. The project metadata and output name still refer to [XR3Player](https://github.com/goxr3plus/XR3Player).

## What this checkout contains

| File | What to inspect |
| --- | --- |
| [Maven project](pom.xml) | JavaFX 21 dependencies, compiler targets, resources and packaging |
| [VM options](Readme.txt) | Module exports used by JFoenix and ControlsFX when accessing JavaFX internals |

## Inspect the build

With JDK 21 and Maven installed, run these commands from the repository root.

```sh
mvn -version
mvn help:effective-pom
```

The effective POM shows the settings Maven resolves after applying defaults. Check the dependency versions there before reusing the VM options. Each `--add-exports` flag grants a named module access to an internal JavaFX package and may need adjustment when upgrading the toolkit.

The application sources and resources referenced under `src/main` are absent. You can inspect the configuration here. Launching the player requires the matching source tree and entry point.
