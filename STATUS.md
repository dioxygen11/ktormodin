# Development status

Last updated 31 December 2026.

**Status:** Working. It has one feature and one side effect.

## Testing

- The 1.21.11 code loaded a world under its earlier version number, 1.0.0
- The current code builds in Docker (checked 31 December 2026)
- "Loaded a world" means the game started with the mod and entered a world. Each feature was not retested one by one

## Next steps

1. Cancel only the `setToDirt` call in `onLandedUpon` instead of the whole method, so fall damage works again
2. Remove `ExampleClientMixin` and replace the template description in `fabric.mod.json`

## Building

You need JDK 21. To build without installing Java, use Docker:

```bash
docker run --rm -v "$PWD":/project -w /project eclipse-temurin:21-jdk sh gradlew build --no-daemon
```

The mod is written to `build/libs/`. Files ending in `-sources.jar` are not for the `mods` folder.

The Minecraft, loader, Fabric API and mod versions are set in `gradle.properties`. Keep `depends` in `src/main/resources/fabric.mod.json` in line with them.
