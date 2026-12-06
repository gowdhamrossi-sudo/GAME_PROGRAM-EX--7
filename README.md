# GAME_PROGRAM-EX--7
# EXPERIMENT: Implement AI Chasing When AI Sees the Player

## Aim:

To implement an AI character in Unreal Engine that detects the player using AI Perception and chases the player when they enter its field of vision.

## Algorithm:

1. Start the Unreal Engine project and initialize the AI Character.
2. Activate AI Perception to continuously detect nearby actors.
3. Retrieve the actors currently visible to the AI.
4. Identify the player character among the detected actors.
5. Store the player's reference in the Blackboard.
6. Retrieve the player reference through the Behaviour Tree.
7. Execute the Move To task to chase the player.
8. Continue updating the player's location while chasing.
9. Stop chasing when the player is no longer perceived, according to the configured Al logic.
10. End.

## Procedure:

1. Create an AI Character Blueprint and add an AI Perception component.
2. Configure the Sight sense with the required sight radius and peripheral vision angle.
3. Create a Blackboard asset with an Object-type key named MyPlayer.
4. In the AI Controller Blueprint, add the On Perception Updated event.
5. Connect AI Perception to Get Currently Perceived Actors and its output to a For Each Loop.
6. Connect Array Element to the Object input of Cast To BP_ThirdPersonCharacter.
7. Connect Cast Success to Set Value as Object.
8. Connect the Blackboard reference to Target, Make Literal Name (MyPlayer) to Key Name, and the
cast output to Object Value.
9. Create a Behaviour Tree, assign the Blackboard and add a Move To task using the MyPlayer key.
10. Configure the AI Controller to run the Behaviour Tree and assign it to the AI Character.
11. Place a Nav Mesh Bounds Volume over the walkable area and test the AI in Play mode.

## Output:
<img width="1535" height="826" alt="Screenshot 2026-12-03 191342" src="https://github.com/user-attachments/assets/e7e1b05e-a0e8-4604-930a-4b9dd6c9255e" />

### AIController - Event Graph:

<img width="1290" height="462" alt="Screenshot 2026-12-03 191625" src="https://github.com/user-attachments/assets/3df42807-72b3-4e81-b84a-c30a5726446a" />

### Blackboard

<img width="1920" height="1080" alt="Screenshot 2026-12-03 191646" src="https://github.com/user-attachments/assets/da7ad06b-73a9-4921-bee0-c5319f7b3d7b" />

### Behaviour Tree

<img width="1335" height="847" alt="Screenshot 2026-12-03 191656" src="https://github.com/user-attachments/assets/64077949-97f6-4e73-bdf5-2960032d152c" />


## Result:
Thus, AI chasing behaviour was successfully implemented in Unreal Engine using AI Perception, Blackboard and Behaviour Tree.

