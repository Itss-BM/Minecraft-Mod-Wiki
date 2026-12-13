# Installation

## What you need

| | |
|---|---|
| Minecraft | **Java Edition 1.21.1** |
| Mod loader | **NeoForge 21.1** (21.1.268 or newer) |
| Java | 21. The Minecraft launcher and CurseForge bring their own |
| Other mods | **None**: the mod has no dependencies |

## Install

You need the mod file, `minecraftmod-1.0.0.jar`.

=== "CurseForge app"

    1. **Create Custom Profile** → Minecraft **1.21.1** → Loader **NeoForge**.
    2. Open the profile → **⋯ → Open Folder**.
    3. Put `minecraftmod-1.0.0.jar` into the `mods` folder.
    4. Press **Play**.

=== "Official launcher"

    1. Download the **NeoForge installer** for 1.21.1 from [neoforged.net](https://neoforged.net/) and run it → **Install client**.
    2. Open the folder `.minecraft/mods` (create it if it's missing):
        - Windows: `%APPDATA%\.minecraft\mods`
        - macOS: `~/Library/Application Support/minecraft/mods`
        - Linux: `~/.minecraft/mods`
    3. Put `minecraftmod-1.0.0.jar` into it.
    4. In the launcher, choose the **NeoForge** profile and press **Play**.

=== "Server"

    1. Install a NeoForge 1.21.1 server.
    2. Put the same `minecraftmod-1.0.0.jar` into the server's `mods` folder.
    3. Every player needs the mod installed too.
    4. Settings are in `config/minecraftmod-common.toml` ([Config](../reference/config.md)).

## Check it works

On the title screen, **Mods** should list **System: Hunter's Awakening**. In a **new world**, you won't start at the world spawn: you wake up in a cave in front of a D-rank gate. That's the opening. Continue with **[Your First Hour](first-hour.md)**.

!!! tip "Adding the mod to an existing world"
    Players who have played the world before skip the opening and start straight away, as if they had accepted the System.
