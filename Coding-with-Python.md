This sheet shows you the function, what it does, and the parallels to pythonkara.  
  
| `coati`          | What it does                                   | `kara`          | What it does in kara                    |
|------------------|------------------------------------------------|-----------------|-----------------------------------------|
| `.move()`        | Move 1 field in the direction you are looking. | ~               | ~                                       |
| `.turnLeft()`    | Turn left.                                     | ~               | ~                                       |
| `.turnRight()`   | Turn right.                                    | ~               | ~                                       |
| `.putWorm()`     | Spawn a worm at your current position          | `.putLeaf()`    | ~ (Worm -> Leaf)                        |
| `.removeWorm()`  | Removes a worm at your current position        | `.removeLeaf()` | ~ (Worm -> Leaf)                        |
| `.onWorm()`      | Checks if there is a worm at your current position | `.onLeaf()` | ~ (Worm -> Leaf)                        |
| `.ballFront()`   | Checks if there is a ball in front of you      | `.mushroomFront()` | ~ (Ball -> Mushroom)                 |
| `.stoneFront()`  | Checks if there is a stone in front of you     | `.treeFront()`  | ~ (Stone -> Tree)                       |
| `.stoneLeft()`   | Checks if there is a stone to your left        | `.treeLeft()`   | ~ (Stone -> Tree)                       |
| `.stoneRight()`  | Checks if there is a stone to your right       | `.treeRight()`  | ~ (Stone -> Tree)                       |
  
Since commit [1185f09](https://github.com/J0J0HA/CoatiPython/commit/1185f0922e470fc880ac1f94459fcce59c113f10) with `import kara` instead of `import coati` you are able to use the original kara commands. Notice that only the function-names change, not the design. It is planned to add different themes, so you can choose the 'kara'-Theme then.