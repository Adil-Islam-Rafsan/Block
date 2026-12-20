# BLOCKVERSE — Realistic Graphics Browser Voxel Sandbox

An original Minecraft-inspired voxel sandbox prototype with a visual upgrade.

## Run
Open `index.html` in a modern browser with internet access. Three.js and its post-processing modules load from jsDelivr.
For a public browser link, upload `index.html` to GitHub and enable GitHub Pages (Settings → Pages → Deploy from branch → main / root).

## Controls
Desktop:
- Click the game to capture the mouse; move mouse to look.
- WASD / arrow keys to move; Space to jump.
- Left click mines the targeted block; right click places the selected block.
- Number keys 1–7 select hotbar blocks; Esc releases the mouse.

Mobile:
- Left joystick moves; drag the right side of the screen to look.
- Use JUMP, MINE, PLACE and FLY buttons.
- Tap a hotbar slot to select a block.

## Graphics upgrade
- Procedural block surface textures with material roughness
- ACES filmic tone mapping and bloom post-processing
- Custom atmospheric sky gradient with sun glow and day/night tint
- Exponential atmospheric fog
- Dynamic directional sunlight and shadow mapping
- Animated water shader with wave highlights and view-angle reflections
- Improved ambient sky lighting

## Prototype notes
This is an original browser voxel sandbox prototype, not an official Minecraft product. It does not yet include full survival systems, crafting recipes, mobs, multiplayer, chunk streaming, or a downloadable shader-pack system. The graphics are custom real-time browser shaders and lighting effects, not full path-traced RTX. For performance, bloom is reduced on touch devices. A modern WebGL2-capable browser and internet connection are recommended.
