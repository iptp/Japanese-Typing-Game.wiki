# Increasing Game Experience

<h2 align="center">Introduction</h2>

In the version 2 of our game, we will try to enhance the user experience when playing our game by improving it. Some of the things we will work on are as following:
- Implement the backspace key to delete letters
- Add a score counter
- Make the words fall more rapidly when the score goes up
- Make the words appear randomly
- Add more lives to give the player more chances in our game
- Possibility of choosing between Hiragana and/or Katakana

<h2 align="center">Backspace key</h2>

We will add the functionality of clicking the backspace key so that the user can delete already typed letters. To do so, we need to check for the "backspace" key in the part of the code where we handle the user input, and erase one letter from the `typing` string. We also need to check wether the `typing` string has any character, otherwise we will get an error when trying to delete a letter.

```java
public void act() {
    showText(typing, WIDTH/2, HEIGHT-2);

    String key = Greenfoot.getKey();
    if(key != null) {
        if(key == "space") {
            typing = "";
        }
        else if(typing.length() > 0 && key == "backspace") {
            typing = typing.substring(0, typing.length()-1);
        }
        else if(key.length() == 1 && checkRange(key.charAt(0))){
            typing += key.toLowerCase();
        }

        //Check correct answer...
    }
}
```

With this we can now type wrong letters and erase them without the need to erase the whole word by using the 'space' key.

<h2 align="center">Score</h2>

The score in our game can be implemented by giving the `Word` class a score parameter that is equal to the length of the word.
