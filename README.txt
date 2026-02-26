=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=
CIS 120 Game Project README  
PennKey: Utham Kumar Mohanlal  
=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=:=

===================
=: Core Concepts :=
===================

1. Appropriately modeling state using 2D arrays:  
   My game board is represented as a `char[][]`, where each character is one of: `A`, `S`, `X`, `Y`, `B`, or `G`.  
   - `A` draws the avatar  
   - `S` draws a normal tile  
   - `X` draws a block that is on a goal tile  
   - `Y` draws the avatar on a goal tile (the goal is drawn first, then the avatar)  
   - `B` draws a block  
   - `G` draws a goal tile  

   To handle movement, my move functions swap the relevant characters in the `char[][]` and then repaint the board.

2. Appropriately modeling state using collections:  
   I used an `ArrayList` to manage the high scores and a `Map` to associate a `String` representing the level with each `Level` object.

3. File I/O: using I/O to parse a file:  
   I load levels from a text file (see `resources/Simple.txt`), convert the contents into easier-to-use characters, and then render the game board. I also implemented a save feature that writes the current board to `gameData.txt` and a load feature that reads the saved game from this file. These functions correctly save (write) and load (read) the data, but I am experiencing issues with repainting the saved game state after loading. I included print statements in both `save()` and `load()`.

4. Using JUnit on a testable component:  
   I wrote JUnit tests for the high-scores component and also attempted to test the `Model` and `GameBoard` classes. Testing these latter two, especially `GameBoard.java`, was more challenging because many methods are tightly interconnected. This showed me that I could have separated the responsibilities of these classes more effectively. Some of the methods I tested include `getScore()`, `addScore()`, `sort()`, and `replaceTile()`.


=========================
=: My Implementation :=
=========================

**GameBoard.java**  
This class holds most of the game’s functionality and state, with features including:  
1. An instructions window that appears before the game starts.  
2. Loading graphics from the `graphics` folder.  
3. Handling key presses and moving the avatar/blocks by updating the `char[][]` and repainting.  
4. Checking when a level is complete and, if so, notifying the player and prompting for a name to save the score. A `JOptionPane` then shows the top 5 high scores.  
5. A `reset()` method for the reset button.  
6. Save and load game features (currently a bit buggy).  
7. `paintComponent()` and `draw()` methods to render the game graphics.  
8. `moveUp()`, `moveDown()`, `moveRight()`, and `moveLeft()` for movement.  
9. `isComplete()` to determine whether the level is finished (all blocks on goal tiles).

**GameMain.java**  
This class sets up the Java Swing UI, including frames, panels, and buttons. It constructs the main game window, which contains:
- A status panel  
- The game board  
- An info panel with the reset, save game, load game, and new game buttons, plus a label showing the number of moves taken  

The status panel displays “running...” while the game is in progress and “Level complete!” once the level is cleared.

**HighScores.java**  
Defines the `HighScores` object, which stores a score (number of moves) and a name.

**Level.java**  
Defines a level used in the game. Its fields include the level name, width, height, and the level’s data.

**Levels.java**  
Manages all levels using a `Map<String, Level>`, where the `String` is the level number. It provides methods to:
- Load levels from a text file  
- Access private fields  
- Replace characters in the text file with simplified symbols for easier processing

**Model.java**  
Represents the model built from a specified level. It stores the level as a `char[][]` array using the simplified symbols.

**ScoreComparator.java**  
Implements a comparator to help sort the list of high scores in `ScoreManager`.

**ScoreManager.java**  
Manages everything related to high scores, including:  
1. `getScores()` to return the `ArrayList` of high scores for a given level.  
2. `sort()` to order the high scores using the comparator.  
3. `addScore()` to add a new high score to the list.  
4. `loadScore()` to read from the high-score file for that level.  
5. `updateScore()` to write an updated score to the appropriate high-score file.  
6. `getHighscoreString()` to return a formatted list of the top 5 high scores for a level.  
7. `getHighscoreFile()` to determine which file to read from and write to (there are 18 files, one per level).

**UnitTests.java**  
Contains the JUnit tests for the game.


===========================
=: Significant Challenges :=
===========================

I initially had difficulty loading and drawing the images in the game. Converting the text file into a drawable representation of the game board was also challenging. I additionally struggled with the save/load functionality. While the save feature correctly writes the game board to `gameData.txt`, there are still technical issues with restoring and repainting the board after loading.


==============================
=: Design Evaluation / OOP :=
==============================

`GameBoard.java` has grown into a very large class, and there are clear opportunities to break its responsibilities into smaller, more focused classes. I experimented with creating separate objects for the avatar, blocks, and tiles, each with its own `paintComponent()`/`draw()` methods, but since I was also loading all graphics in one place, keeping the drawing in a single class felt simpler. If I were to refactor `GameBoard.java`, I would separate the movement logic for characters/blocks from the rest of the functionality to improve encapsulation and modularity.


========================
=: External Resources :=
========================

- Game art:  
  https://opengameart.org/content/sokoban-100-tiles  

- Level text file used for loading levels:  
  http://www.sourcecode.se/sokoban/levels
