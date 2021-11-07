You realized how handy your movie program was, and decided, since you also love music AND books and have a HUGE collection of these (okay –you only have 72...but you get the idea), you would update your program to include these as well. 

You realized that many of these things have very similar implementations and think that creating a common ‘parent’ for these different things might be helpful.  

The parent information would include the following fields for all media: 
**Base Class:**
* char type;
* string title;
* int rating;
* string genre; 
* int yearReleased;

**Derived Classes:**
* Movies would also need:
* string director;
* int duration;
* vector<string> stars;

**Books would need:**
* string author;
* int pages;

**Songs would need:**
* string artist;
* int duration;

You will need to create the necessary functions for these classes (getters, setters, constructors).  You may implement copy constructors and destructors for these classes as well, but since there are no pointer references as part of these classes, you really do not need them.  It would be good practice though if you have time to add them. 

Ms. Gladbach realizes that YOU realize the very similar fields that could be placed in the parent and utilized differently in the child –but to practice implementing classes, this is how we are proceeding.

The main program (or a functions.cpp and functions.h file) will also need to act on these classes and need to include the following (some of these should have been implemented in the movies project done previously)


