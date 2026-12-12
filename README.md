<p align="center"><img src="3rdparty/photon/photon-logo.png"/></p>

# Fusion Starter for Godot

A multiplayer game sample for **Godot** that demonstrates best practices for building networked games with **Photon Fusion**. Three progressively complex examples — third-person character, platformer, and shooter — cover everything from basic player spawning to full game loops with RPCs, health systems, and networked enemies.

Built with CC0 assets by [Kenney](https://kenney.nl/), [Kay Lousberg](https://www.kaylousberg.com/), and [Quaternius](https://quaternius.com/). This is the Godot equivalent of the [Fusion Starter](https://doc.photonengine.com/fusion/current/game-samples/fusion-starter) for Unity.

## Features

- **Seamless Multiplayer** — Connect to Photon Cloud and join/create rooms with a single click
- **Property Replication** — Automatic state synchronization via FusionReplicator
- **Networked Spawning** — Players and objects spawned across all clients via FusionSpawner
- **Smooth Interpolation** — Built-in spring-damper and snapshot interpolation for remote players
- **Jolt Physics** — Fast and accurate 3D physics with interpolation enabled
- **Gamepad Support** — Full controller support alongside keyboard input
- **CC0 Assets** — All 3D models, sprites, and sound effects are public domain

## Sample Scenes

### 1. Third Person Character
Multiplayer third-person character controller with movement and camera controls. Demonstrates player spawning, property replication, and basic networked movement.

### 2. Platformer
Interactive multiplayer platformer with coin collection, falling platforms, and obstacle avoidance. Demonstrates RPCs, networked game objects with cooldown respawns, and a simple game loop.

### 3. Shooter
First-person multiplayer arena shooter with hit-scan weapons, enemy chickens, health systems, and a score-based game loop. Demonstrates FPS controls, health/damage RPCs, kill rewards, and networked enemies.

## Getting Started

### Requirements

- [Godot 4.7+](https://godotengine.org/download) (Forward+ renderer)
- Free [Photon Engine account](https://www.photonengine.com/)
- Photon Fusion addon (included)

### Setup

1. Clone or download this repository
2. Create a Fusion 3 app in the [Photon Dashboard](https://dashboard.photonengine.com/) and copy the App ID
3. Open the project in Godot 4.7+
4. Set your App ID in **Project Settings > Fusion > Connection > App Id**
5. Run the menu scene — use the in-game menu to connect and join or create a room

### Controls

| Action | Keyboard | Gamepad |
|--------|----------|---------|
| Move | WASD | Left Stick |
| Camera | Arrow Keys / Mouse | Right Stick |
| Jump | Space | B / South |
| Fire | Left Click | Right Trigger |

## Project Structure

```
1-third_person_character/   Third person character sample
2-platformer/               Platformer sample
3-shooter/                  Shooter sample
3rdparty/                   Third party assets (models, textures, sprites)
addons/fusion/              Photon Fusion GDExtension addon
shared/                     Shared resources (UI, audio bus layout)
.claude/docs/               Godot & Fusion class reference for AI-assisted development
```

## Networking

This project uses **Photon Fusion**, a GDExtension addon that connects to Photon Cloud for room-based multiplayer. Key classes:

| Class | Purpose |
|---|---|
| `Fusion` | Connection, rooms, scene loading, RPCs (singleton) |
| `FusionReplicator` | Property replication & authority |
| `FusionSpawner` | Networked object spawning |

Connection flow: `Fusion.connect_to_photon()` &rarr; `Fusion.join_or_create_room()` — the App ID is read from Project Settings automatically. See `shared/scripts/ui_connection.gd` for the full flow.

Check out the [Fusion Godot documentation](https://doc.photonengine.com/fusion-godot/current/fusion-intro) for guides, API reference, and more samples.
