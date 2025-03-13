# MCTS Process

First, we create the root node representing the current game state:
```
root = MCTSNode(current_board, player=1)
root.untried_moves = [5, 6, 7, 8] # example
```
The difficulty level selection defines the number of iterations. For each iteration, **we go through 4 MCTS phases**.

## MCTS Four Phases

1. **Selection**: Starting from the root, recursively select optimal child nodes according to the UCT formula until reaching a node that has unexplored moves available or is a terminal state.

2. **Expansion**: Create a new child node by randomly selecting one of the unexplored moves from the selected node.

3. **Simulation**: Perform a random playout from the new node until reaching a terminal state (game over), following game rules but making random legal moves.

4. **Backpropagation**: Update win/visit statistics for all nodes along the path from the expanded node back to the root, using the simulation result.


### Mini Example in Kalaha

Consider a simplified Kalaha board:
  [3][3][3][3]
[0]          [0]
  [3][3][3][3]

**Selection**: AI (Player 1) analyzes the tree and selects a promising node - in early iterations, this is just the root node.

**Expansion**: AI randomly selects an unexplored move, e.g., third pit: `[3][3][0][4] -> [0] -> [4][4][4][3]`

**Simulation**: From this new state, AI simulates random moves:
- Player 0 moves from first pit: `[3][3][0][4] -> [1] -> [0][5][5][4]`
- Player 1 moves from fourth pit: `[3][3][0][0] -> [2] -> [1][6][6][4]`
- ...until game over

**Backpropagation**: If Player 1 won this simulation, the expanded node and root get updated:
- Node for third pit move: visits=1, wins=1
- Root node: visits=1, wins=1

After many iterations, AI picks the move with highest visit count, which typically leads to better outcomes.
