## Contents
* Introduction
* Install
* Usage
* Testing
* Help

## Introduction

UNO Card Game is a fun and interesting game, traditionally played by a group of 2 to 4 people with a deck of printed cards. And during the COVID-19 pandemic, we can use this game to keep ourselves entertained while maintaining our social circle. What’s more, this game will keep you engaged and help reduce stress. This time you neither need to fret over saying UNO before you drop your penultimate card nor wait until the deck is shuffled.

## Install

Our project 'UNO Card Game' can be run on Cygwin compiler or any other IDE with GNU GCC compiler. 

Cygwin : [Download Link](https://sourceforge.net/projects/mingw-w64/)

To download the project game, following are the steps:

1. Install Git (The 'User' can use Git bash or any other software of choice to clone the project).

2. Create a new folder for the project.Right Click inside the folder and open a gitbash here. Right Click +” Git Bashhere”.

3. Type the following command in the git terminal: 

Git clone https://github.com/MiaYWei/Group_G_UNO-Card-Game 

OR 

Go to the link https://github.com/MiaYWei/Group_G_UNO-Card-Game and clickOn Clone or Download and download the zip folder of the software.

To Ensure that project(program) is compiled and running:

1. Compiling the project.

     a) Open the downloaded folder, open  ..\.

     b) Copy path.

     c) Open Cygwin64 Terminal, type cd (path) and enter.

     d) Type `make all` and enter. (After this command is entered, object files and executable files will be created. The user can run the project from the bin folder.)

2. Ensure to initialize the project using `make clean` to remove all build artifacts

4. Compile by using `make app` to build the application

5. Test the project using `make test` to build test application

Note: DEBUG can be enabled by appending DEBUG=1 to the make command (i.e. make DEBUG=1) //Krithiga, if this is needed keep it or else delete this.



