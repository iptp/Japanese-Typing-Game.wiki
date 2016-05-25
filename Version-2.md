# Increasing Game Experience

<h2 align="center">Introduction</h2>

In the version 2 of our game, we will try to enhance the user experience when playing our game by improving it. Some of the things we will work on are as following:
- Implement the backspace key to delete letters
- Add a score counter
- Make the words fall more rapidly when the score goes up
- Make the words appear randomly
- Add more lives to give the player more chances in our game
- Possibility of choosing between Hiragana and/or Katakana

The code for version 2 is available in the [version2 branch](https://github.com/iptp/Japanese-Typing-Game/tree/version2)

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

The score in our game can be implemented by giving the `Word` class a score parameter that is equal to the length of the word. We also need a method to get the score.

```java
public class Word extends Actor {
    private String front, back;
    private int drawInterval;
    private int delay;
    private int score;

    public Word(String front, String back) {
        this.front = front;
        this.back = back;
        this.drawInterval = 0;
        this.delay = 70;
        this.score = this.front.length();

        GreenfootImage bg = new GreenfootImage(front, 32, Color.BLACK, null);
        setImage(bg);
    }

    public act() {
        //act code
    }

    public int getScore() {
        return this.score;
    }
}
```

After that, we can create a parameter for the World class to hold the score and display it on screen in the act method, as well as updating it after the user has typed a word correctly.

```java
public class JapaneseTyping extends World {
    //previous variable declarations

    private int score;

    public JapaneseTyping() {    
        //previous constructor code
        score = 0;
    }

    public void started() {
        //previous code
    }

    public void act() {
        showText("Score: " + score, WIDTH-3, 0);
        showText(typing, WIDTH/2, HEIGHT - 2);

        //previous key handling code

        if(checkCorrectAnswer(typing)) {
            score += list_of_words.get(wordIndex).getScore();
            removeObject(list_of_words.get(wordIndex));
            wordIndex++;
            checkWin();
            addWordToScreen(wordIndex);
            typing = "";
        }
    }
}
```

<h2 align="center">Speed</h2>

To make the words fall in different speeds we just need to play with the delay parameter of every word. We can, for example, make the delay relatively to the score of the game, by using the formula `delay = score + default_delay - (score*2)`

First, let's make the score parameter from the World class a public and static parameter so that we can access it from the word class.

```java
public class JapaneseTyping extends World {
    //previous variable declarations

    public static int score;
}
```

Then, in constructor of the word class:

```java
public class Word extends Actor {
    private String front, back;
    private int drawInterval;
    private int delay;
    private int score;

    public Word(String front, String back) {
        this.front = front;
        this.back = back;
        this.drawInterval = 0;

        int gameScore = JapaneseTyping.score;
        this.delay = gameScore + 70 - (gameScore*2);

        this.score = this.front.length();

        GreenfootImage bg = new GreenfootImage(front, 32, Color.BLACK, null);
        setImage(bg);
    }

    //previous methods
}
```

Now we have the speed of the words increasing with the game score.

<h2 align="center">Randomness</h2>
