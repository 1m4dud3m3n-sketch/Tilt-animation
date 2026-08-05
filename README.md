# Tilt Animation

A Roblox tilt animation system that creates smooth, realistic tilting and falling animations for objects and characters.

## Features

- **Tilt Back Animation**: Smoothly tilt objects backward
- **Fall Animation**: Create realistic falling animations with physics
- **Customizable**: Adjust speed, angle, and easing
- **Reusable**: Module-based system for easy integration

## Project Structure

```
Tilt-animation/
├── README.md
├── .gitignore
└── src/
    ├── TiltAnimationModule.lua      # Main animation module
    ├── ServerScripts/
    │   └── TiltHandler.lua          # Server-side tilt logic
    └── LocalScripts/
        └── TiltClient.lua           # Client-side input handling (optional)
```

## How to Use

1. **In Roblox Studio**, create a `ModuleScript` in `ServerScriptService`
2. **Paste the code** from `src/TiltAnimationModule.lua`
3. **Use it in your scripts**:

```lua
local TiltModule = require(game.ServerScriptService.TiltAnimationModule)

-- Create a tilt animation
TiltModule.TiltObject(part, {
    angle = 45,           -- Degrees to tilt
    speed = 1,            -- Animation duration in seconds
    returnToOriginal = true
})

-- Create a falling animation
TiltModule.FallObject(part, {
    speed = 2,
    bounceOnGround = true
})
```

## Installation with Rojo (Optional)

If you want to sync with GitHub using Rojo:

1. Install Rojo: https://github.com/rojo-rbx/rojo
2. Run: `rojo serve` in the project directory
3. In Roblox Studio, use the Rojo plugin to sync

## Examples

See the script files in `src/` for complete examples and documentation.

---

Made with ❤️ for Roblox developers
