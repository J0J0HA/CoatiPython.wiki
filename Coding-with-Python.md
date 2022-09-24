This sheet shows you the function, what it does, and the parallels to pythonkara.
### Functions
| `coati`           | What it does                                       | `kara`             | What it does in kara                          |
|-------------------|----------------------------------------------------|--------------------|-----------------------------------------------|
| `.move()`         | Move 1 field in the direction you are looking.     | `.move()`          | Move 1 field in the direction you are looking |
| `.turn_left()`    | Turn left.                                         | `.turnLeft()`      | Turn left                                     |
| `.turn_right()`   | Turn right.                                        | `.turnRight()`     | Turn right                                    |
| `.put_worm()`     | Spawn a worm at your current position              | `.putLeaf()`       | Spawn a leaf at your current position         |
| `.remove_worm()`  | Removes a worm at your current position            | `.removeLeaf()`    | Removes a leaf at your current position       |
| `.on_worm()`      | Checks if there is a worm at your current position | `.onLeaf()`     | Checks if there is a leaf at your current position |
| `.ball_front()`   | Checks if there is a ball in front of you          | `.mushroomFront()` | Checks if there is a mushroom in front of you |
| `.stone_front()`  | Checks if there is a stone in front of you         | `.treeFront()`     | Checks if there is a tree in front of you     |
| `.stone_left()`   | Checks if there is a stone to your left            | `.treeLeft()`      | Checks if there is a tree to your left       |
| `.stone_right()`  | Checks if there is a stone to your right           | `.treeRight()`     | Checks if there is a tree to your right      |
### Kara like writing
Since commit [1185f09](https://github.com/J0J0HA/CoatiPython/commit/1185f0922e470fc880ac1f94459fcce59c113f10) with `import kara` instead of `import coati` you are able to use the original kara commands. Notice that only the function-names change, not the design. It is planned to add different themes, so you can choose the 'kara'-Theme then.