# CW1 Assessment: Testing by Student Name

## Introduction
This wiki page contains my testing evidence for the first assignment in CO452 can be copied and used as a template for the testing evidence required for the first CO452 Assessment 2022.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Apple Music AND Spotify. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

## Testing
Below are screenshots of each menu feature being tested and shown that it works as intended.

### Main Menu
![MainMenu.png](https://github.com/JohnHeatley/CO452_Java-John/blob/main/images/MainMenu.png)

### Main Menu Print All Songs
![MainMenuPrintAllSongs.png](https://github.com/JohnHeatley/CO452_Java-John/blob/main/images/MainMenuPrintAllSongs.png)

### Add Song
![MainMenuAddingSong.png](https://github.com/JohnHeatley/CO452_Java-John/blob/main/images/MainMenuAddingSong.png)

### Delete Song
![MainMenuRemoveSong.png](https://github.com/JohnHeatley/CO452_Java-John/blob/main/images/MainMenuRemoveSong.png)

### Print Top Songs
![MainMenuPrintTopSongs.png](https://github.com/JohnHeatley/CO452_Java-John/blob/main/images/MainMenuPrintTopSongs.png)

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | ok |
| Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok |
| Menu Choice | choice = 5 | Quit App | Quit App | ok |
| Menu Choice | choice = 0 | Error Message | Error Message | and try again |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Error Message | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=99999 | Song added | Song added | ok |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | song name = "Paradise City" | Song "Paradise City" removed | Correct song removed | ok |
| Remove Song | id = 33 | Error Message | Error Message | ok |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed | 10 Songs Printed | ok |
| Print Top Songs | plays = 100,000,000 | 7 Songs Printed | 7 Songs Printed | ok |
| Print Top Songs | plays = 0 | 10 Songs Printed | 10 Songs Printed | ok |
| Print Top Songs | plays = 1,000,000,000 | 1 Song Printed | 1 Song Printed | ok |

## Evaluation
Below are some useful extentions or additions to the program that could be added in the future to aid with different methods as well as add addition features.

1. The ability to save the list and be able to come back and update it as and when rather than having to manually fill the list each time
2. Being able to give each song added an identifier to make them easier to locate in the list
3. Having individual lists via genre to display only certain types of songs
