### Step 1: A Game Description document is created.
A json file describing the rules of the game is created.

### Step 2: A Game Definition is created from the Game Description
A "definition" is the full, expanded information for the game as expected by the game engine.

### Step 3A: A Game Instance is created from the Game Definition
The instance is the state of the game.

### Step 3B: Learning Models are initialized/loaded
For each Agent, either an empty learning model is created to begin training or an existing model is loaded.

### Step 4: Play Game
The Agents and dummies play the game. The actions and decisions are recorded for updating the learning model after training. 

### Step 5: Train Model
Take the gameplay recordings and feed them to the Agents to update their weights and update values in the learning model.

### Step 6: Persist Learning
Save the updated networks and model learnings.