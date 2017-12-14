# Plans for 12/13/2017
***
1. Change the up/down indicators in `MazeView` so that it looks nice. To do that go to the `setArguments()` method in `MazeView` and change the ids to the drawables.
***
2. Change the icons on the left of the `NavigationView`. Currently it is still the default ones so it looks ugly.
***
3. Fix the popup menu in `HighScoreTabFragment` so that "Select Action" does not show. There is only one option possible.
***
4. Fix the bug where `BinaryGame` crashes in `PracticeFragment` when the game is completed.
***
5. Fix the bug where the grid lines in `MazeView` do not show up for no reason. The reason is probably due to the layout size. Have to check how long the lines were drawn as well as how the layout looks like. Remember to use "Show Layout Bounds" in developer options.
***
6. Change the app icon to something else, and change the green thing to something more appealing. We should also list our github names so that people know who the creators of this app are.
***
7. If possible find the minimum amount of steps to complete the maze so that calculating the score would be much more accurate.
***
8. Finish database integration with the Backendless server.
***
9. Finish `ColorGame`.