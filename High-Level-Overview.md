### Start Up Activity
* Start Up
   - Load Data.
   - Creates Global Object with data.

### Main Menu Activity
* Start up
   - Reset the working list and counter .
* Counter
   - Hitting the buttons increases (+) or decreases (-) the number.
   - Minimum of 1 and Maximum of 7.
* Navigation
   - Scores button 
      - Navigate to the Result Activity.
   - Start button
      - The number selected is added to the Singleton.
      - Using the number, randomly generate a list of words.
      - Add the list to the Singleton.
      - Go to the Word Spell Activity.

### Word Spell Activity
* Start up
   - Setup the tracking variable for iteration .
   - Take the first item from the generated list in the singleton.
   - Take the name and filler letters (total of 8) and jumble them up.
   - Apply the jumbled letters to the bottom buttons.
   - Based on the first item change the image and sound button.
   - Set score to maximum.
   - Show the interface.
* Spelling the Word
   - The current word and where the user is currently at needs to be tracked.
   - When a letter button is pressed, the value of that button needs to be cross checked with the word and where the user is currently at in terms of spelling that word.
   - After the button is pressed, it can no longer be pressed. The button is faded out or no longer visible.
   - Once the word is completely spelled.
   - Update score for that word.
   - Tick up the tracking variable and iterate through the rest of the list repeating the above process until finished.
   - Once all words have been spelled, automatically go to the results screen.

### Result Activity
*  Startup
   - Take the words from the working list and their associated scores and display it in a list
* Navigation
   - Pressing the button goes back to the Main Menu

### High Score Activity
* Startup
    - Take the whole word list and generate a list showing the word and the score.   
* Navigation
   - Pressing the button goes back to the Main Menu.
* Notes
   - This list will need to be scrollable.
