## Content

* Software Overview
* File and Folder Structure Organization
* Program Flowchart Process
* Coding Language and Convention
* Feature Description and Details
* Function Input and Output
* Example on Program Output
* Testing Strategy


## Software Overview

### Existing and Proposed solution 

UNO Express is a fun and interesting game, traditionally played by a group of 2 to 4 people with a deck of printed cards. We are proposing to develop this interactive game online in C programming language which supports a single player competing against a computer opponent. Playing games online with computers could speed up our responses and develop logic skills. And during the COVID-19 pandemic, we can use this game to keep ourselves entertained while maintaining our social circle. What’s more, this game will keep you engaged and help reduce stress. This time you neither need to fret over saying UNO before you drop your penultimate card nor wait until the deck is shuffled. By this project, we intend to develop a UNO game engine that can make choices while adhering to the rules of the game.

## File and Folder Structure Organization:

1. bin: This folder has executable and data files for the game 'Group_G_UNO-Card-Game'.
   
   Group_G_UNO-Card-Game.exe

2. doc: It contains all the documents for the project.


3. obj: This folder has all the object files generated using a make file.

   cards_management.o 

   game.o

   human_player_module.o

   menu_display.o

5. include: It contains all the header files included in the project.

   cards_management.h

   game.h

   human_player_module.h

   return_types.h

6. lib: This folder contains library files used in the project. In our project, we are not using any library file.

7. src: It has the following .c files as follows:

   cards_management.c

   game.c

   human_player_module.c

   menu_display.c

8. test: It has a file used to test the project along with the file generated after testing:

### Release Schedule

The software was developed and released in two versions. The first version focused on implementing the core features and the second version focused on flexible configuration and formatted outputs.

## Program Flowchart Process

The following chart depicts the flow of the program.

///Krithiga add the flowchart here

## Coding Language and Convention

This program was developed using C, designed to be compiled using a relatively straight-forward compiler to provide low-level access to memory and minimal runtime support.

The coding conventions used in this project were specified by Prof Cristina Ruiz Martin of the course SYSC5709 at Carleton University as part of the project requirements.

Coding conventions are as follows:

1. Variables and function names:
   
   i. All variable and function names shall use snake style (i.e. lower-case letters, numbers, and underscores).

   ii. Names should be self-explanatory.

   iii. Example: int size_array.

2. Constants:

3. All constant names shall use capital letters with the "_" separator.

4. Indentation shall use 4 spaces and not tabs.

5. If statements:
 
   i. Always use curly brackets, even if there is only 1 statement.

   ii. Start curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column where the if begins. 

`Example:`
`if (value == 1) {`

    `value = 2;`

`}`

6. Place constants on the right-hand side (RHS) in equality/or inequality checks. 

`Example: value == 1`

7. Order of function parameters shall be Inputs, Inputs & Outputs, Outputs.

8. Lines should be less than 80 characters (approx. and indentation does not count towards the 80 characters)

9. File names:

   i. Use the .h extension for header files.

   ii. Use the .c for source files.

   iii. The names of files shall be lowercase without spaces to avoid OS conflicts.

9. Avoid using global variables.

10. Looping

    i. Use the simplest and more readable form.

    ii. Always use curly brackets, even if there's only 1 statement.

    iii. Start curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column as the first letter of the starting curly bracket.

11. Nesting: following the same criteria as open and close brackets for if statements and loops.

12. Soft-Coding preferred over Hard-Coding.

13. All files shall have header guards

`#ifndef __MY_HEADER__`

`#define __MY_HEADER__`

`...`

`#endif // __ MY_HEADER__`

14. Every file shall include all required headers.

15. Use 0 for integers, 0.0 f## or reals, NULL for pointers, and '\0' for chars.

16. Doxygen comments shall start with /**

## Feature Description and Details

The software is structured into 3 main modules, which are further divided into sub-modules by functionalities.

### 1. Game Main Menu

    ● display_main_menu() - Displays the main menu of the opening screen of the game, 4 selectable options to operate the game. 

    ● start_new_game()- Executes and start the main program 

    ● display_game_rules () - Displays the rules of UNO express 

    ● exit_game () - Exit the program and return to the main menu 

    ● display_player_turn ()- Displays whose turn it is to play the game 

    ● display_player_deck () - Displays the cards owned by the player.

2. Warning Screen 

   ● timeout_warning()- Warns the player about the time remaining to make the next choice. 

   ● invalidCard_warning() - Warns the player if the player drops an invalid card.

3. Notification Screen 

   ● display_winner ()- Displays the winner of the current game 
   
   ● confirm_selection () - Confirms user selection for request card and exit game operation

### 2. Management Module

1. Game Management (#Release 1) 

   ● get_player_name ()- Returns player's name 

   ● initialize_game () - Assigns 5 cards and Discard pile to each player to start the game 

   ● game_timer ()- Timer for each turn of the player 

   ● end_turn () - Ends turn of human/computer player

2. Cards Management – Normal Cards (#Release 1) 
   
   ● set_status ()- Set the card’s current status 

   ● set_card_description ()- Set the description for each card 

   ● get_status () - Gives status of cards in discard pile/with Human player/Computer

   ● get_card_description ()- Gives description of each card 
   
   ● get_card_from_stack() - This function returns the topmost card from the stack. Can be called by both human as well as computer

3. Cards Management – Action Cards (#Release 2) 

   ● skip_card()- The next player has to skip their turn, the current player will continue to play the next turn. 
  
   ● wild_card()- This card represents all four colors, and can be placed on any card. The player needs to choose the color to continue the game. 

   ● draw_one() - The next player will have to pick up one card and forfeit his/her turn 

### 3. Player Module (#Release 1)

1. Human Player 

   ● request_card()- Requests specific numbers of cards from the top of the deck (in case of draw_one/draw_two) 
   
   ● action_color() - Player will choose which color to play for the next round (in case the player draws wild card) 

   ● quit_game()- End the program if executed
2. Computer Player 

   ● get_card()- Fetch the latest card on the table, retrieve the information 

   ● check_valid() - Check if holding a valid card with regard to the latest card on the table 

   ● choose_card_V1()- choose any valid card, but action cards have higher priority 

   ● choose_card_V2()- algorithm for the computer player that will choose the best card for purpose of winning the game, with respect to the cards on the table and owned cards (#Release 2) 

   ● draw_card- draw the available card and update the user's current card list

## Testing Strategy

All testing is black-box testing. All tests can be run from a single executable. Testing of common functions is assumed through other test cases. If the common functions are incorrect it will appear as failed test cases elsewhere.

### Read Config File

/// Krithiga, Here I am not sure what to add