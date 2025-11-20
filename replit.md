# Falling Blocks Shooter Game

## Overview
An enhanced HTML5 Canvas falling-blocks shooter game with a start screen, lives system, numbered blocks requiring multiple hits, falling power-ups, and progressive difficulty. Built with pure vanilla JavaScript, HTML, and CSS in a single file.

## Recent Changes
*Created: November 20, 2025*
- Initial game implementation with visual enhancements
- **Updated: November 20, 2025**
  - Added start screen with game instructions
  - Changed player from round disk to rectangle shape
  - Implemented lives system (3 lives, display with hearts)
  - Added numbered blocks requiring multiple bullet hits (1-5 hits)
  - Created falling power-up system with three types
  - Removed keyboard cheat code in favor of collectible power-ups
  - Updated color scheme from blue to neutral grays and blacks
  - Increased player speed from 6 to 9 for smoother movement

## Features

### Start Screen
- Animated star field background
- Game title and instructions
- Start button to begin gameplay
- Shows controls and gameplay tips

### Player
- **Shape**: Rectangle (40x25 pixels)
- **Controls**: Arrow keys to move, Spacebar to shoot
- **Appearance**: Blue glowing rectangle with border effects
- **Power-up indicators**: Visual glow effects when power-ups are active

### Lives System
- Start with 3 lives (displayed as hearts ❤️❤️❤️)
- Lose a life when:
  - A block collides with the player
  - A block reaches the bottom of the screen
- Game Over when lives reach zero
- Can gain extra lives from power-ups (max 10 lives)

### Blocks with Numbers
- Each block displays a number (1-5) indicating hits required
- Blocks must be hit multiple times to destroy
- Number decreases with each bullet hit
- White flash animation on each hit
- Colorful blocks with rounded corners and shadows
- Points awarded: hits required × 10

### Falling Power-Ups
Three types of power-ups randomly fall from the top:

1. **❤️ Extra Life (Red)**
   - Adds one life (max 10 lives)
   - +25 score bonus

2. **⏱️ Slow Blocks (Blue)**
   - Slows block falling speed by 50%
   - Lasts 6 seconds
   - Blue glow effect on player

3. **⚡ Double Bullets (Yellow)**
   - Shoots two bullets simultaneously
   - Lasts 6 seconds
   - Yellow glow effect on player

Power-ups:
- Rotate while falling
- Glow with their respective colors
- Collected by touching the player
- Spawn randomly every 300 frames (~5 seconds)

### Visual Enhancements
- **Background**: Gradient with animated star field
- **Blocks**: Rounded corners, drop shadows, hit flash animations, centered numbers
- **Player**: Rectangle with glow effects and power-up indicators
- **Bullets**: Cyan bullets with glowing trail effects
- **Particles**: Color-matched particle explosions (15 particles per block destroyed)
- **Power-ups**: Rotating glowing boxes with emoji symbols
- **UI**: Clean text for score, level, and lives with proper styling

### Gameplay Mechanics
- **Level System**: 
  - Level increases every 10 blocks destroyed
  - Block speed increases by 0.3 per level
  - Spawn rate increases (frequency) by 3 frames per level
- **Scoring**: 
  - Base points = hits required × 10 per block
  - Power-up bonus = 25 points each
- **Difficulty**: Progressive increase in speed and spawn rate

### Game Over & Restart
- Game Over screen shows when lives reach zero
- Displays final score
- Restart button to play again
- Returns to full game state reset

## Technical Details

### Game Architecture
- **Canvas Size**: 800x600 pixels
- **Frame Rate**: ~60 FPS (using requestAnimationFrame)
- **Physics**: Velocity-based movement with gravity for particles

### Code Organization
1. **Game State**: Central state tracking score, level, lives, difficulty
2. **Player Object**: Rectangle with position, dimensions, and properties
3. **Classes**:
   - `Block`: Numbered blocks with hit points system
   - `PowerUp`: Falling power-ups with rotation and type
   - `Bullet`: Projectiles with trail effects
   - `Particle`: Explosion particles with gravity
4. **Main Systems**:
   - Start screen animation
   - Star field background
   - Lives management
   - Multi-hit block system
   - Power-up spawning and collection
   - Collision detection (rect-rect and circle-rect)
   - Level progression
   - Particle effects

### Key Game Variables
- **Lives**: 3 starting lives, max 10
- **Fire Rate**: 10 frames between shots
- **Block Hits**: 1-5 hits required per block
- **Power-up Duration**: 360 frames (6 seconds at 60fps)
- **Power-up Spawn Rate**: Every 300 frames
- **Block Spawn Rate**: 90 frames at level 1 (decreases with level)

## Controls
- **Arrow Keys**: Move player rectangle
- **Spacebar**: Shoot bullets
- **Mouse Click**: Start/Restart game buttons

## Project Structure
```
/
├── index.html    # Complete game in single file (HTML + CSS + JS)
└── replit.md     # This documentation file
```

## Power-Up Strategy Tips
- **Extra Life**: Collect when low on lives for safety
- **Slow Blocks**: Best used during high levels when blocks fall fast
- **Double Bullets**: Great for clearing numbered blocks quickly

## Future Enhancement Ideas
- Sound effects (shooting, explosions, power-ups, level-up)
- Multiple enemy types (moving blocks, zigzag patterns)
- Boss battles every 5 levels
- Combo system for consecutive hits
- High score persistence with localStorage
- More power-up types (shield, triple shot, freeze)
- Mobile touch controls
- Difficulty selection menu
- Achievements system

## Development Notes
- No external libraries required
- Single-file architecture for easy deployment
- Well-commented code throughout
- Efficient collision detection
- Optimized particle system with automatic cleanup
- Power-ups use emoji symbols for visual clarity
