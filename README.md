# Mystic Launcher Android prototype v0.3.0

Native Android Java starter project with a purple/black launcher UI.

## Included prototype features
- Home, Versions, Browse, Modpacks, Mods, Resource Packs, Shaders, Settings
- Online project search using the public Modrinth API
- Project-type filters: mod, modpack, resource pack, shader
- Downloads a selected project's latest available file into the matching private app library
- Import local files using Android's document picker
- Lists and deletes locally imported files
- Sample Minecraft version selector and performance preset UI

## Important limitations
This is source code, not a built/tested APK. The online browser has not been device-tested.
- The version selector is only a sample list and not the full official Minecraft catalog.
- The search request uses the selected version for download lookup, but this prototype does not yet filter by mod loader, Java version, or Android renderer compatibility.
- If a project has no exact version match, the current prototype may fall back to its first returned version. Check compatibility before using it.
- Modpack files are downloaded as archives but are not parsed or installed with dependencies.
- Downloaded mods, resource packs, and shaders are stored in the launcher's private app library; they are not yet installed into a running Minecraft instance.
- No Microsoft sign-in, official game libraries/assets download, Fabric/Forge/NeoForge/Quilt installer, Java runtime, renderer integration, or real game launch is included yet.
- Support for all Minecraft versions requires runtime integration, correct version metadata, loader handling, and compatibility checks.

## Build
Open in Android Studio, sync Gradle, then choose Build > Build APK(s).
Package: `com.mystic.launcher`

## Build an APK using GitHub Actions (no Android Studio on your phone needed)
1. Create a GitHub repository and upload the contents of this project ZIP (including the hidden `.github` folder).
2. Open the repository's **Actions** tab.
3. Run **Build Mystic Launcher APK** (or push to main/master to trigger it).
4. Open the completed workflow run, scroll to **Artifacts**, and download `Mystic-Launcher-debug-APK`.
5. Extract the artifact ZIP and install `app-debug.apk` on your Android phone.

The GitHub workflow builds a debug APK in GitHub's hosted environment. This still requires you to upload the project to GitHub and run the workflow. It does not mean the APK has already been built or tested.
