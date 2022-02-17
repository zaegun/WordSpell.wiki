# Welcome to the WordSpell wiki!

This is the area where I put developer references and instructions.

## Global Data Functions

| Command | Description |
| ------------- | ------------- |
| Global.wordList  | Gets the whole list of words. Returns _ArrayList_.  |
| Global.setScore(_String_, _Int_)  | Sets the score for the reference _String_. The _Int_ is the new score that needs to be applied to the reference _String_.  |
| Global.getScore(_String_)  | Gets score according to the reference _String_.  |
| Global.setWorkingList(_String_) | Adds the word _String_ to the working list.  |
| Global.workingList | Gets the list of working list words. Returns _ArrayList_.  |
| Global.resetWorkingList()  | Resets the working list to a blank array.  |
| Global.setNumOfWords(_Int_)  | Sets the number of words the user wants to go through.  |
| Global.getNumOfWords() | Gets the number of words the user wants to go through.  |
| Global.resetNumOfWords()  | Resets the number of words counter to 0.  |