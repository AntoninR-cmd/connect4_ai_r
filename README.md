# Connect 4 AI using Minimax (R)

## Description

This project implements an artificial intelligence to play Connect 4 using a Minimax algorithm with alpha-beta pruning.

The AI evaluates possible moves several steps ahead and selects the optimal move based on a scoring function that considers board configurations and winning opportunities.

---

## AI Strategy

The decision-making process is based on:

### 1. Immediate actions

* Play a winning move if available
* Block opponent's winning move

### 2. Minimax algorithm

* Recursive exploration of possible game states
* Alternates between maximizing (AI) and minimizing (opponent)
* Uses alpha-beta pruning to reduce computation time

### 3. Heuristic evaluation

Board states are scored based on:

* Number of aligned pieces (1, 2, 3, or 4)
* Potential winning combinations
* Threats from the opponent
* Central column control (more valuable positions)

---

## Implementation

Main components:

* `Play.OneShot` → main decision function
* `test` → Minimax with alpha-beta pruning
* `combinaison` → board evaluation function
* `scoreEspace` → scoring of local patterns
* `lignesLibres` → available positions
* `CoupGagnant` → detection of immediate winning moves

---

## Key Features

* Depth-limited search
* Alpha-beta pruning for optimization
* Heuristic evaluation of board states
* Prioritization of central moves

---

## Context

This project was developed as part of a course.

The game engine (board management, display, win detection) was provided separately.
The AI strategy and decision-making algorithm were fully implemented by myself.

---

## How to use

Load this script alongside the game engine and run:


Play.Computers.Puissance4(Play.OneShot, Play.OneShot.Random, Profondeur = 4)
Play.OneShot is the function used as an AI that I coded. 
Play.OneShot.Random is another function coded by my teacher.
So you can choose the Ai or function used to play in the game.
'Profondeur' defines the depth of the AI. It is the number of turn predicted by the AI to choose the best position to play. 

---

## Possible improvements

* Increase search depth with better optimization
* Improve heuristic evaluation function
* Implement Monte Carlo Tree Search (MCTS)
* Add reinforcement learning

---

## Author

Play.OneShot : Antonin RIVRON
Script and game script : Teacher Institut Agro Rennes Angers
