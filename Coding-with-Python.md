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
Since commit [1185f09](https://github.com/J0J0HA/CoatiPython/commit/1185f0922e470fc880ac1f94459fcce59c113f10) with `import kara` instead of `import coati` you are able to use the original kara commands. Note that only the function-names change, not the design. Since commit [1870619](https://github.com/J0J0HA/CoatiPython/commit/18706196da70d3b643ab89671b171ffe956abcf8) it is also possible to select the kara-theme in the theme settings found in the burger menu.
### Code execution
The following is written for the execution UI implemented in [2dad194](https://github.com/J0J0HA/CoatiPython/commit/2dad19420f4e1331b3acc5e3cf230cbe3142be2a).  
Here you see the button in the UI and what it does.  
| Button | Function |
|--------|----------|
| ![run](https://user-images.githubusercontent.com/80523427/192116156-e8eb68b0-75c1-4faa-9930-0eb402e5c98a.png) | Execute the code |
| ![stop](https://user-images.githubusercontent.com/80523427/192116184-4bbdcb5b-b32e-4711-a303-80e951233205.png) | Stop the code execution at the current position. |
| ![skip](https://user-images.githubusercontent.com/80523427/192116217-5a57fe3a-f8d4-4a3d-9c2d-1d174b9ee6b2.png) | Skip the code execution to the end. (Notice [#15](https://github.com/J0J0HA/CoatiPython/issues/15)) |  
  
With the speed-slider you can change the interval the states being applied in.  
If you set it to immediately, All the states are being applied nearly at the same time. If you set it to 3, you'll need to wait 3 seconde after every move. I recommend to set it to 2.5.  