# Dead Arena: Jungle Night
Author - Abdullah yar
Welcome
A 3D zombie survival shooter that runs in the browser (Three.js). Your car crashed into a cursed jungle; survive 15 nights, lose one piece of your kit each night, and defeat the Monster on night 15 to drive back onto the road.

## How to play

Open `index.html` through a local web server (the game loads its 3D models and music from the files next to it, which browsers block when you double-click the file):

```bash
# from this folder
python -m http.server 8000
# then open http://localhost:8000
```

Or enable GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main` / root) and play at the Pages URL.

## Controls

| Key | Action |
|---|---|
| W A S D | Move |
| Mouse / Click | Aim / shoot |
| Right-click | Zoom |
| R | Reload |
| 1–5, mouse wheel | Switch weapons |
| F | Flashlight |
| Shift | Sprint (loud) |
| Q (hold) / C | Walk silently / crouch |
| Space | Jump |
| G | Grenade (only if "Take 5 grenades" is ticked; wins then earn 1 star at most) |
| V | Knife (silent) |
| B | Build a shelter |
| E | Hide in an almirah |
| Esc / P | Pause, settings (sensitivity, volume) |

## Features

- 15 nights; abilities lost on a night stay lost (flashlight, zoom, crouch, jump, grenades, quick reload, backpack, radar, shelter, sprint, knife, health regen, stamina)
- Stealth: darkness, flashlight, footstep noise, bushes, almirahs with closing doors, shelters
- Spawn tent, growing waves, storms, falling stones, the Monster boss
- Star ratings (time + reloads), weapon unlocks (pistol, rifle, revolver, auto pistol, SMG)
- Headshots kill instantly; 7 headshots in a row give 5 seconds of fire rounds
- Nightmare mode, menu / in-game / danger music, ending cutscene

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML, CSS, JavaScript) |
| `zombie.json` | Zombie 3D model (glTF) |
| `bush.json` | Bush 3D model (glTF) |
| `tree.json` | Tree 3D model, high + low detail (glTF) |
| `menu-music.mp3` | Main menu and pause music |
| `game-music.mp3` | In-game ambient music |
| `danger-music.mp3` | Plays when a zombie is close or health is low |
| `footsteps.mp3` | Player footsteps |
