# Unity Puzzle Maze

A first-person puzzle maze built in Unity and C#. Explore a grid-based maze, interact with puzzle walls, and use portals to move between areas. Movement, hazards, and puzzle outcomes affect the final score.

## Run in Unity

1. Open the repository as a project in Unity Hub using Unity **6000.0.43f1**.
2. Open [`Assets/Scenes/SampleScene.unity`](Assets/Scenes/SampleScene.unity) and press **Play**.
3. Move with **WASD**, look with the **mouse**, and press **E** while facing a puzzle wall to interact.

The repository history records that some font files and an imported model folder were omitted. You may see missing asset references in the editor.

## Source overview

| Area | Source |
| --- | --- |
| First-person movement and raycast interaction | [PlayerMovement](Assets/Scripts/PlayerMovement.cs), [PlayerInteract](Assets/Scripts/PlayerInteract.cs) |
| Maze grid, portals, and fog zones | [GridGenerator](Assets/Scripts/GridGenerator.cs), [GridLogic](Assets/Scripts/GridLogic.cs), [Portal](Assets/Scripts/Portal.cs), [FogZone](Assets/Scripts/FogZone.cs) |
| Puzzle flow, word search, and object selection | [PuzzleManager](Assets/Scripts/PuzzleManager.cs), [WordSearchGame](Assets/Scripts/WordSearchGame.cs), [UnboxingPuzzle](Assets/Scripts/Puzzles/UnboxingPuzzle.cs) |
| Movement costs, puzzle bonuses, and final ranking | [ScoreManager](Assets/Scripts/ScoreManager.cs) |
