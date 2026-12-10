<p align="right">
  <img src="https://img.shields.io/badge/EN-active-0A66C2?style=flat-square" height="20" alt="English" />
  <a href="./README.tr.md"><img src="https://img.shields.io/badge/TR-T%C3%BCrk%C3%A7e-555555?style=flat-square" height="20" alt="Türkçe" /></a>
</p>

# CubeWars

A 3D First-Person Survival Shooter built with **Unity** and **C#**. Enemies continuously spawn from randomized spawn points across the map and pursue the player; if 3 enemies reach the player before being eliminated, the game ends.

## Features

- **First-Person Aiming & UI:** Smooth mouse-look camera controls (`Mouse X` / `Mouse Y`) with locked cursor and vertically clamped camera pitch (`-90°` to `90°`), paired with a Canvas UI crosshair.
- **Raycast Combat & Weapon Animation:** `Physics.Raycast` hitscan shooting (`range = 100f`) triggered on `Fire1`, synchronized with weapon shoot/recoil animations via `Animator` (`SetTrigger("Shoot")`).
- **Continuous Enemy Spawning:** `GameManager` spawns enemy prefabs every 2 seconds at randomized positions selected from `Transform[] spawnPoints`.
- **Enemy Pursuit AI & Death VFX:** `EnemyAI` tracks and rotates toward the player (`LookAt`) in `FixedUpdate`; eliminating an enemy instantiates `Particle System.prefab` with automatic 2-second cleanup.
- **Health & Game Over System:** Collision-based 3-hit player health system (`OnCollisionEnter`); reaching `health <= 0` activates the Game Over UI, unlocks the cursor, and pauses the simulation (`Time.timeScale = 0f`).
- **Playable Windows Release:** Packaged as a standalone Windows build available under [GitHub Releases (`v1.0.0`)](https://github.com/Hakan-AKILLI/CubeWars/releases).

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Engine | Unity |
| Language | C# |
| Physics & Combat | `Physics.Raycast`, `OnCollisionEnter` |
| Animation & VFX | `Animator`, Particle System |
| UI | Unity Canvas UI |
| Distribution | Windows Standalone Build (`v1.0.0`) |

## Controls

| Input | Action |
| --- | --- |
| Mouse | Look around & aim |
| Left Click (`Fire1`) | Shoot |

## Project Structure

```text
CubeWars/
├── Assets/
│   ├── Scenes/
│   │   └── SampleScene.unity          # Main playable arena scene
│   ├── Scripts/
│   │   ├── PlayerContoller.cs         # Camera look, raycast shooting, health & Game Over
│   │   ├── EnemyAI.cs                 # Target tracking movement and death particle VFX
│   │   └── GameManager.cs             # Timed randomized enemy spawning
│   ├── Enemy.prefab                   # Enemy prefab
│   ├── GunContoller.controller        # Weapon Animator controller
│   └── Particle System.prefab         # Enemy elimination particle effect
├── Packages/
├── ProjectSettings/
└── README.md
```

## Getting Started

### 1. Play Directly (Windows)
Download **CubeWars v1.0.0 (Windows Build)** from [GitHub Releases](https://github.com/Hakan-AKILLI/CubeWars/releases), extract the archive, and launch the executable.

### 2. Run in Unity Editor
1. Clone the repository:
   ```bash
   git clone https://github.com/Hakan-AKILLI/CubeWars.git
   ```
2. Open the cloned `CubeWars` folder in **Unity Hub**.
3. Load `Assets/Scenes/SampleScene.unity` and press **Play**.

## Roadmap

- [ ] Player movement (WASD locomotion & jumping)
- [ ] Score / kill counter and progressive wave difficulty
- [ ] Sound effects and background audio
- [ ] Pause and restart menu UI

## Author

Hakan Akıllı: [GitHub](https://github.com/Hakan-AKILLI) · [LinkedIn](https://www.linkedin.com/in/Hakan-AKILLI)
