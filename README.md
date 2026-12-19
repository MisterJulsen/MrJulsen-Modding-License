# MrJulsen's Modding License

A **source-available** license created specifically for Minecraft mods. The core concepts of this license are: Players, modpack creators, server owners and other developers can use the mods freely. Re-uploads and competing forks are not permitted while the project is maintained. Once a project is abandoned, it automatically becomes available under the GNU LGPL 3.0.

> [!IMPORTANT]
> This is a non-binding summary. Only the [license text](LICENSE.md) is legally binding. This license is source-available, not open source.

### ✅ You may

- Use the mod for any purpose: in modpacks, on servers, in videos and streams
- Include unmodified copies in modpacks
- Modify the mod for your **own** use and share it within a **private context** (e.g. the members of your private server)
- Fork the repository on GitHub to study the code, experiment or contribute
- Create addons and resource packs under any license, including addons that change the mod's behavior at runtime
- Copy some methods, classes or utility functions into your own projects (with credit)
- Link to the official sources and download the mod from them, also via launchers

### ⚠️ You may, under conditions

- Distribute **patched versions** (bug fixes, compatibility fixes, behavior or config adjustments, but no new features) in your modpack or on your own server. They must be marked as unofficial, be free of charge and have the source code of their patches publicly available.
- Publish **ports** to game versions or mod loaders that are not supported, such as older game versions. They must be marked as unofficial, credit the author, match an official release in features, remain under this license and be free of charge.
- **Bundle** the mod with another mod, but only if declaring it as an external dependency isn't reasonably possible
- Use **individual assets** in other works with credit, unless they are marked as restricted. Larger sets of assets require permission.

### ❌ You may not

- Re-upload or mirror the mod, modified or not, on any platform without permission
- Publish forks, re-releases, reimplementations based on the source code or conversions to other programming languages, game versions or mod loaders (except ports as described above). This applies whether the work is done manually, by automated means or with AI.
- Sell the mod or put it behind a paywall. Charging for your own work, content or services is fine.
- Use the mod to train or develop AI systems. Using AI tools to work with the code, for example to build an addon, is fine.
- Use the mod's name, logo or mod ID for your own projects, except for factual references such as "compatible with ..."
- Claim authorship of the mod

### Abandoned projects

If there has been no release and no change to the source code for 24 months, or the author declares the project discontinued, it becomes available under the [GNU LGPL 3.0](https://www.gnu.org/licenses/lgpl-3.0.html) and anyone may continue it.

## Who is this license for?

This license is meant for mods whose authors want to keep the source code public, but don't want their projects being cloned and republished while they are still actively working on them. With AI tools, copies of a mod can be created within hours, and casual players often choose the version that offers more content without knowing where it originally came from. This license keeps the source code open to everyone while leaving publication to the original author. If development ever stops, the project automatically becomes available under the LGPL, so it won't be lost.

This license is not suitable for every project. Libraries and other projects that serve as a foundation for others are usually better off with a permissive license or LGPL.

## How to use

1. Copy [LICENSE.md](./LICENSE.md) into the main branch of your repository and replace `[YEAR]` and `[AUTHOR]`.
2. Copy [DECLARATIONS.md](./Templates/DECLARATIONS.md) into the main branch of your repository and fill in the gaps. [See the example of the declarations file here](./Example/DECLARATIONS.example.md).
3. Add a License section to your README that refers to both files.
4. Use `LicenseRef-MrJulsen-Modding-License-1.0` as license identifier in your mod metadata and select a custom license on Modrinth and CurseForge.

## Declarations

Each project keeps a `DECLARATIONS.md` in its repository. Declarations can only extend your rights, never restrict them. The history of the file documents when each entry was made or withdrawn, and withdrawing a declaration does not affect works published before its withdrawal. If the file is missing, the default terms of the license apply.

When writing declarations:

- Use the exact name of all mod loaders (e.g. `Forge` or `NeoForge`)
- Use the exact game versions, and write ranges as `1.21 and newer` or `1.20 to 1.20.6`
- Write additional permissions as full sentences, including any conditions
- Set the status to `Discontinued` to declare the project discontinued
- Withdraw a declaration by removing it in a separate commit
- Restricted assets only apply to releases made after they were listed

## About

Copyright (c) 2026 MrJulsen. Anyone may copy and distribute copies of the license text and fill in its placeholders to apply it to their own projects. Modified versions must not be called "MrJulsen's Modding License" and must not suggest endorsement by MrJulsen.

This license was written for MrJulsen's own projects by a non-lawyer and has not been reviewed by a lawyer. Others may use it as well, but it is not maintained as a general-purpose license and no support is provided for its use in other projects.