# Snake Game

A classic Snake game built with Java Swing for a college project. Simple and fun to play!

## About

This is a basic implementation of the classic Snake game where you control a snake that grows longer as it eats apples. The game ends if the snake hits the wall or runs into itself.

## Screenshots

![Gameplay](scrrenshots/Screenshot%202025-10-15%20235148.png)

![Game Over Screen](scrrenshots/Screenshot%202025-10-15%20235155.png)

## How to Play

- Use **Arrow Keys** to control the snake's direction
  - ↑ Up
  - ↓ Down
  - ← Left
  - → Right
- Eat the red apples to grow longer and increase your score
- Don't hit the walls or your own body
- Press **SPACE** to restart after game over

## Requirements

- Java Development Kit (JDK) 8 or higher

## How to Run

1. Compile the Java files:
   ```bash
   javac src/*.java
   ```

2. Run the game:
   ```bash
   java -cp src SnakeGame
   ```

## Features

- Classic snake gameplay
- Score tracking
- Restart functionality
- Simple graphics with Swing

## Project Structure

```
SnakeGame/
├── src/
│   ├── SnakeGame.java    # Main class
│   ├── GameFrame.java    # Window setup
│   └── GamePanel.java    # Game logic and rendering
└── scrrenshots/          # Game screenshots
```

That's it! Just a simple college project to practice Java and have some fun.
