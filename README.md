# Survival Island

Unity project based on Survival Island Template Editor **v1.1.2**, with Watermelon Core **v2.7.3**.

## Open and run

1. Install Unity **6000.3.27f2** (Unity 6.3 LTS).
2. Add this project folder in Unity Hub and let Package Manager resolve dependencies.
3. Open `Assets/Project Files/Game/Scenes/Init.unity`.
4. Enter Play Mode.

Build scenes retain the template order: Init, Game, World 1 [Full Demo], World 2 [Alt Demo].

## Local compatibility fixes

- Declare built-in Unity modules, uGUI and Visual Scripting dependencies omitted from the supplied manifest.
- Resolve Hierarchy reflection against the actual TreeView/controller GUI types used by Unity 6.3, with null handling when no Hierarchy window is available.

## Validation

- Unity import and C# compilation completed successfully.
- A 34-second Editor Play Mode smoke check started from Init and loaded Game and World 1 [Full Demo].
- The check confirmed an instantiated player, loaded world, and active camera. No errors/exceptions were recorded by the check.
- This does not validate every gameplay interaction, an Android/iOS build, ads, IAP, or store submission.

## Distribution

This repository contains third-party template code and assets. Their original licenses and ownership continue to apply; this repository does not grant redistribution rights. Review the applicable licenses before making the source public or distributing a game.

Before store release, configure the application identifier, signing, platform build settings, monetization, and store listing for your game.

Generated Unity caches, build output, signing keys, and temporary verification scripts are excluded from source control.
