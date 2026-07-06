# Back to Basics

Back to Basics is a 3D casual prototype where the player explores an open field to challenge distinct AI characters to classic Rock-Paper-Scissors matches. Winning rounds disables the AI's internal systems and causes them to collapse to later win, while reaching five total defeats ends the game session.

### Core Blueprints

*   **BP_FirstPersonCharacter**

    Manages player movement, handles input choices during a match, and tracks persistent win and loss thresholds across all encounters to determine the final game ending states.  
    [View the Blueprint on BlueprintUE](https://blueprintue.com/blueprint/1n5mhjb4/)

*   **BP_Als**

    Manages the AI's autonomous behavior, including an infinite NavMesh roaming system, dynamic speed breaking that pauses the AI when the player is close, and a rotational matrix that forces the AI to look at the player during an interaction.  
    [View the Blueprint on BlueprintUE](https://blueprintue.com/blueprint/aq5xwaop/#)

*   **BP_GameTable**

    Acts as the central match controller by smoothly blending the camera to a tabletop view, processing the randomized choice evaluation matrix, updating the player's score variables, and triggering the physics ragdoll sequence on a defeated opponent.  
    [View the Blueprint on BlueprintUE](https://blueprintue.com/blueprint/ci1fhm2p/)
