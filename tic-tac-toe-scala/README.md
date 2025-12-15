# Tic Tac Toe Scala Application

A web-based Tic Tac Toe game built with Scala using Scalatra framework and Prolog for the AI opponent.

## Features

- Play against another player (two-player mode)
- Play against an intelligent bot powered by Prolog
- Lightweight web interface
- Responsive design

## Prerequisites

- Java 11+
- Scala and SBT
- SWI-Prolog

## Running the Application

### Option 1: Direct Execution (requires Scala/Java/SWI-Prolog)

```bash
cd /path/to/tic-tac-toe-scala
sbt run
```

Then open your browser at `http://localhost:8080`

### Option 2: Using Docker (Recommended to avoid overloading your laptop)

Build and run with Docker:

```bash
docker-compose up --build
```

Then open your browser at `http://localhost:8080`

To stop the application:

```bash
docker-compose down
```

## How to Play

1. Open the application in your browser
2. Click "Play vs Player" to toggle between two-player and vs-bot modes
3. Click on any empty cell to make a move
4. In vs-bot mode, the bot will automatically respond after your move
5. Click "Reset Game" to start a new game

## Architecture

- Backend: Scala with Scalatra web framework
- Frontend: HTML/CSS/JavaScript
- AI Logic: SWI-Prolog with minimax algorithm
- Deployment: Docker container with OpenJDK and SWI-Prolog

The application implements a smart bot using Prolog's logical programming capabilities to determine optimal moves using the minimax algorithm.

## Troubleshooting

If you experience performance issues:
- Use the Docker option which limits resource consumption
- Close other applications while running the game
- The bot response might take 1-2 seconds as it calculates the best move