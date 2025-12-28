# Dragon Snake 🐉🐍

A modern, feature-rich implementation of the classic Snake game built with HTML5 Canvas and JavaScript. Dragon Snake offers a polished experience with multiple difficulty levels, customizable settings, and dynamic visuals.

## 🎮 Features

*   **Adaptive Difficulty**: Choose from 5 difficulty levels ranging from "Super Easy" to "Super Hard".
    *   *Super Easy*: Larger grid, slower speed.
    *   *Hard/Super Hard*: Introduces **Bombs** 💣 that spawn near food and must be avoided.
*   **Customizable Controls**: Play with **Arrow Keys** or **WASD**.
*   **Dynamic Screen Sizing**: Supports Full Screen, Max Square, 20x20, and 30x30 map sizes.
*   **Visual Effects**: 
    *   Particle effects when eating.
    *   Pulsing food and warning animations for bombs.
    *   Smooth rendering loop.
*   **Audio System**: synthesized sound effects for gameplay actions using the Web Audio API.
*   **Persistent Settings**: Your preferences (difficulty, controls, map size) are saved automatically using LocalStorage.

## 🕹️ How to Play

1.  **Objective**: Eat the food (red/pulsing orbs) to grow your dragon.
2.  **Avoid**: Do not hit the walls, yourself, or the purple bombs (in Hard modes).
3.  **Controls**:
    *   Use **Arrow Keys** or **WASD** to move (configurable in Settings).
    *   Press **ESC** or click the Pause button to pause the game.
    *   Navigate menus using the mouse or keyboard (Arrow keys to select, Enter/Space to confirm).

## 🛠️ Technology Stack

*   **Core**: HTML5, CSS3, Vanilla JavaScript (ES6+)
*   **Rendering**: HTML5 Canvas API
*   **Audio**: Web Audio API (No external assets required)
*   **Fonts**: 'Press Start 2P' from Google Fonts

## 🚀 Getting Started

Simply open `index.html` in any modern web browser to start playing. No build step or server is required.

```bash
# Clone the repository
git clone https://github.com/yourusername/dragon-snake.git

# Open the game
open index.html
```

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
