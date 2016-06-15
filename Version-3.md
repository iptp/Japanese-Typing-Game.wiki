# Version 3

<h2 align="center">Refining graphics and sound</h2>

In the version 3, we won't have a tutorial about the improvements but instead hints on how we might do it.

- Change Font and color
    - Take a look at the `setFont()` and `setColor()` methods inside the `GreenfootImage` class.
- Add some music
    - Read the documentation for the `GreenfootSound` class.
- More screens
    - In order to add more screens we could create more `World` classes and use the `setWorld(World w)`
    method inside the Greenfoot class to change between them.
- High score
    - To keep track of high scores, we need a new .txt file to store them. We will also need to create a new method inside the `ReadFile` class to handle the new file structure. Take a look [here](http://www.tutorialspoint.com/java/java_files_io.htm) for more details into Java I/O handling.
- Hiragana or Katakana
    - To add the player the option to choose between Hiragana and/or Katakana we will need new .txt files and new ways of handling them, as well as a menu where the player can choose.
