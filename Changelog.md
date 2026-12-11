# Version 3.0:
A lot changed again.
* New look modelled on AniList's dark theme: navy background, blue buttons
* New guided search: uses your AniList scores to guess where each show belongs, so it takes fewer comparisons (about 10 to 20% fewer on a 244-show list) while the final order is still exactly what you picked
* Comparisons-left estimate is much more accurate
* Added Group Prequels/Sequels: ranks a whole series (seasons, sequels, side stories and movies) as one entry, scored with the average of your scores
* Grouped series show every part's poster and name, sized as large as the card allows (one row or more)
* Undo button and Ctrl+Z, up to 200 picks back, kept with your saved progress
* Keyboard shortcuts: Left arrow or 1 picks the left one, Right arrow or 2 picks the right one, and they're shown on screen
* Final ranking can be copied or downloaded as .txt or .csv
* Edit Sorted List has a title search and "Move selected to #", and is much faster on big lists
* Settings fold into a card that closes once ranking starts
* Progress bar with "X of Y ranked" and about how many comparisons are left
* The start screen explains how to use the app
* Added a note that AniManga Ranker is not affiliated with AniList
* Fixed the placement search getting stuck in a loop for some shows, and some shows being placed one spot too low
* Continuing a saved session now keeps your Season/Year filter, and the Year list only shows years from the selected season
* Turning Include Images back on now restores the image layout
* Titles with special characters such as `<`, `&` or `"` now show correctly
* Clicking a choice before fetching or after finishing no longer causes an error
* Cleaned up a lot of code behind the scenes

# Version 2.1.1:
* Editing sorted list now properly updates debug info and GUI

# Version 2.1:
* Added checkboxes for format
![](https://i.ibb.co/LXQPxJYR/image.png)

# Version 2.0:
A lot changed.
* Switched to a web implementation hosted at https://joeytheduck1.github.io/AniManga-Ranker/
* Progress saves to browser cache and gives you option to load from a save or start a new session
* Added season and year filters
* Altered the algorithm so that the number of comparisons would be significantly lower
* Added finish list early button to print out current sorted list
* A bunch of stuff changed behind the scenes. You can check out the code in the docs folder in the main branch
![](https://i.ibb.co/8gm8RP6F/Screenshot-2025-04-26-231437.png)

# Version 1.1:
- Added checkboxes that let you select what lists the AniManga Ranker pulls from

![Screenshot 2025-04-19 170613](https://github.com/user-attachments/assets/5f5afdee-2f21-4adf-9f76-a84d43dc0aa0)

- Optimized storage of images to reduce RAM usage (Auto deletes images when no longer needed)