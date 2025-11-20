# Falling Blocks Shooter Game

## Overview
An enhanced HTML5 Canvas falling-blocks shooter game with polished visuals, progressive difficulty, particle effects, and a hidden cheat code. Built with pure vanilla JavaScript, HTML, and CSS.

## Recent Changes
*Created: November 20, 2025*
- Initial game implementation with all requested features
- Visual enhancements including gradients, animated stars, glowing effects
- Level progression system with increasing difficulty
- Particle explosion effects on block destruction
- Hidden "boost" cheat code functionality
- Game Over screen with restart capability

## Features

### Visual Enhancements
- **Background**: Gradient background with animated star field that slowly falls
- **Blocks**: Rounded corners, drop shadows, and white flash animation when hit
- **Player Disk**: Blue glowing disk with ring effect and pulsing animation when shooting
- **Bullets**: Cyan bullets with glowing trail effects
- **Particles**: Color-matched particle explosions when blocks are destroyed (15 particles per explosion)
- **UI**: Clean, glowing text for score and level display

### Gameplay
- **Controls**: Arrow keys to move, Spacebar to shoot
- **Level System**: 
  - Level increases every 10 blocks destroyed
  - Each level increases block fall speed by 0.3
  - Each level decreases spawn rate (increases frequency) by 3 frames
- **Scoring**: 10 points per block destroyed
- **Game Over**: Triggered when a block touches the player or reaches the bottom
- **Restart**: Click the restart button on Game Over screen

### Hidden Cheat Code
- **Activation**: Type "boost" during gameplay (case-insensitive)
- **Effect**: Doubles fire rate for 6 seconds
- **Visual Feedback**: Player disk glows yellow with pulsing outer ring
- **Unobtrusive**: No on-screen instructions, must be discovered

## Technical Details

### Game Architecture
- **Canvas Size**: 800x600 pixels
- **Frame Rate**: ~60 FPS (using requestAnimationFrame)
- **Physics**: Simple velocity-based movement for bullets and particles, gravity for particles

### Code Organization
1. **Game State**: Central state object tracking score, level, difficulty parameters
2. **Player Object**: Player properties including position, speed, fire rate
3. **Classes**:
   - `Block`: Falling blocks with rounded rectangle rendering
   - `Bullet`: Projectiles with trail effects
   - `Particle`: Explosion particles with gravity
4. **Main Systems**:
   - Star field background animation
   - Collision detection (circle-rect and rect-rect)
   - Level progression system
   - Particle effects system
   - Cheat code detection via keyboard buffer

### Performance Optimizations
- Efficient particle cleanup (limited lifespan)
- Object pooling through array splicing
- Minimal shadow blur operations
- Simple collision detection algorithms

## Project Structure
```
/
├── index.html    # Complete game in single file (HTML + CSS + JS)
└── replit.md     # This documentation file
```

## Future Enhancement Ideas
- Sound effects (shooting, explosions, level-up)
- Multiple block types with different point values
- Power-up drops (shield, multi-shot, slow-motion)
- High score persistence with localStorage
- Additional cheat codes and easter eggs
- Mobile touch controls
- Difficulty selection menu

## Development Notes
- No external libraries required
- All code well-commented for clarity
- Single-file architecture for easy deployment
- Responsive to different screen sizes (canvas fixed at 800x600)
