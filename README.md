# CatchNotes

CatchNotes is an iOS game designed for teenagers to learn the basic notes of the music scales. Players control a character that moves left and right to catch falling music notes while avoiding bombs. Each note caught increases the player's score, but hitting a bomb ends the round and restarts the game.

## Gameplay

- **Objective:** Catch as many falling music notes as possible to increase your score.
- **Controls:** Tap the left side of the screen to move left, or the right side to move right.
- **Notes:** Seven different music note sprites (Note 1 through Note 7) fall from the top of the screen representing the notes of a music scale.
- **Bombs:** Bomb items also spawn randomly. If the player collides with a bomb, the game resets after a 2-second delay.
- **Scoring:** Each note caught awards 1 point, displayed on-screen via a score label.

## Tech Stack

- **Language:** Swift
- **Framework:** SpriteKit (Apple's 2D game framework)
- **Platform:** iOS (iPhone and iPad)
- **IDE:** Xcode
- **Minimum Architecture:** armv7

## Project Structure

```
CatchNotes/
├── CatchNotes.xcodeproj/          # Xcode project configuration
├── CatchNotes/                    # Main application source
│   ├── AppDelegate.swift          # Application lifecycle delegate
│   ├── GameViewController.swift   # Root view controller; loads the main menu scene
│   ├── Info.plist                 # App configuration (bundle ID, orientations, etc.)
│   ├── Classes/
│   │   ├── Player Class/
│   │   │   └── Player.swift       # Player sprite with movement and physics
│   │   ├── SceneClasses/
│   │   │   ├── GameplaySceneClass.swift  # Core gameplay logic, collision handling, scoring
│   │   │   └── MainMenuScene.swift       # Main menu with start button
│   │   └── ItemsControllerClasses/
│   │       └── ItemController.swift      # Spawns notes and bombs with random positioning
│   ├── Scenes/
│   │   ├── GameplayScene.sks      # SpriteKit scene file for gameplay
│   │   └── MainMenu.sks          # SpriteKit scene file for the main menu
│   ├── Assets.xcassets/           # Image assets
│   │   ├── Note 1 – Note 7       # Music note sprites
│   │   ├── Bomb                   # Bomb sprite
│   │   ├── hand-icon              # Hand icon graphic
│   │   ├── start_button           # Start button graphic
│   │   └── poVgz                  # Background image
│   └── Base.lproj/
│       ├── Main.storyboard        # Main storyboard
│       └── LaunchScreen.storyboard # Launch screen storyboard
├── CatchNotesTests/               # Unit test target
│   └── CatchNotesTests.swift
└── CatchNotesUITests/             # UI test target
    └── CatchNotesUITests.swift
```

## Key Classes

| Class | Description |
|---|---|
| `GameViewController` | Sets up the SKView and presents the `MainMenuScene` on launch. |
| `MainMenuScene` | Displays the main menu; transitions to the gameplay scene when the Start button is tapped. |
| `GameplaySceneClass` | Manages the game loop: player movement, item spawning, collision detection, scoring, and game-over/restart logic. |
| `Player` | An `SKSpriteNode` subclass representing the player. Handles horizontal movement within screen bounds and configures its physics body. |
| `ItemController` | Responsible for randomly spawning music note and bomb sprites at random horizontal positions. Approximately 60% of spawned items are notes and 40% are bombs. |
| `ColliderType` | A struct defining physics category bitmasks for collision detection between the player and items. |

## Setup Instructions

### Prerequisites

- macOS with Xcode installed (Xcode 9 or later recommended)
- An iOS device or iOS Simulator

### Build and Run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd CatchNotes
   ```

2. Open the project in Xcode:
   ```bash
   open CatchNotes.xcodeproj
   ```

3. Select a target device or simulator in the Xcode toolbar.

4. Press **Cmd + R** to build and run the application.

### Running Tests

- **Unit Tests:** Press **Cmd + U** in Xcode or use `Product > Test` from the menu bar.
- **UI Tests:** Included in the `CatchNotesUITests` target and run alongside unit tests.

## License

Copyright 2018 smm. All rights reserved.
