# BasketFruitGame

An original 2D arcade game built with **Unity (2022.3.62f3)** for the Game Development Lab project. Players move the basket to catch falling fruits across multiple levels with UI menus, pause/resume controls, scene transitions, and visual feedback.

## Playable Build (itch.io)
- **Game Page:** https://hagarelganzory51-gif.itch.io/basketfruitgame

> Note: Make sure the build is published (not left in `DRAFT`) and updated with the full Windows `.zip` archive before final grading.

## Project Structure
- `Assets/_Scenes/` — `MainMenu`, `Level1`, `Level2`
- `Assets/Backgrounds/` — Background sprites (`bg`)
- `Assets/Prefabs/` — Reusable game objects (`Fruit`)
- `Assets/Sprites/` — C# scripts (`BasketController`, `FallingItem`, `GameManager`, `ItemSpawner`, `MainMenuUI`)
- `Assets/Audio/` & `Assets/Effects/` — Audio and visual effect assets
- `Packages/` & `ProjectSettings/` — Unity configuration and dependencies

## Features & Lab Concepts
- Multi-level progression (`MainMenu` → `Level1` → `Level2` → `MainMenu`)
- UI screens: Main Menu, Pause Menu (`Time.timeScale`), Win & Lose panels
- 2D physics, colliders, prefab instantiation, and modular C# scripts
- Canvas UI layout with stretched background and layered sprites

## How to Run Locally
1. Download and extract the Windows build archive from the itch.io page.
2. Run `BasketFruitGame.exe`.
3. Alternatively, open the project folder in **Unity 2022.3.62f3** and load `Assets/_Scenes/MainMenu.unity`.

## Course
- **Course:** Game Development Lab (Unity 2D Game Project)
