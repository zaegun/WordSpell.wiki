# Command List

| Command | Description |
| ------------- | ------------- |
| Global.wordList  | Gets the **whole list of words.** Returns <_ArrayList_>.  |
| Global.getScore(<_String_>)  | Gets score according to the reference <_String_>.  |
| Global.setScore(<_String_>, <_Int_>, <_Context_>)  | Sets the score for the reference <_String_>. The _Int_ is the new score that needs to be applied to the reference <_String_>. For <_Context_>, simply input _this_ for the parameter. It is used for saving the score to the database. |
| Global.workingList | Gets the **small list of working words**. Returns <_ArrayList_>.  |
| Global.setWorkingList(<_String_>) | Adds the word <_String_> to the working list.  |
| Global.resetWorkingList()  | Resets the working list to a blank array.  |
| Global.getTrackNum() | Gets the tracking number. This is the number of words the user wants to go spell.  |
| Global.setTrackNum(<_Int_>)  | Sets the tracking number. This is the number of words the user wants to go through.  |
| Global.resetTrackNum()  | Resets the tracking number to 0.  |
| Global.getResultsData(_List_<_String_>) | Returns a list of Word Data objects based off the supplied list of Strings. Unlike the working list that only has the word names in the list, this contains Word Data objects that contain score and other information associated with the word. |
| Global.getTestList()  | FOR TESTING ONLY. Returns a MutableList<_String_> of ["apple", "truck", "school"]. It also randomly assigns each of those words a score. Tracking number is set to 3. Scores and tracking number can be setget using the normal methods listed above.   |