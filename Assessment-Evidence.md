# 2020 Programming Assessment

To start with I had to come up with an idea for a game. Seeing as it is to be designed for seven year old children, I thought it would be cool to have a rhyme in the title to get them interested in the game. I also thought it would be good to have the game based on animals. So the idea of Dog versus frog was born.

## Inputs: 
Player's name, number of lives, click to stop and start game, pressing up, down, left and right arrows to move dog up, down, left and right, click button to shoot at enemies

## Outputs:
Display score, number of lives remaining, players name, enemies moving left to right, players objects getting shot at enemies, top 10 scores, and dog moving up, down, left and right.

## Variables:
Lives as integer, score as an integer, area as rectangle, dog as bitmap

## Processing:
The program needs to move the enemies across the panel from left to right. The program needs to check for collisions between the dog and the enemies, and whether the enemies have passed the player and hit the right edge of the screen; then update the score and lives appropriately. If the players character shoots an enemy, then reset the enemy to the left. If a certain score is reached, the enemies speeds increase. Another timer will be used to animate the enemies, and another to animate the dog. The program also needs to check for a keydown event to see whether the up, down, left or right arrow key was pressed, to move the dog. There will also be a key up event to allow for smooth movement. Then also display the top 10 scores along with the players score when game is over.

## Pseudocode:

Display the initial screen (or title screen if have time).

Declare the variables to be used.

Display instructions

get a valid player name

get a valid number of lives (1-5)

once both are entered, grey them out disabling later changes and unlock start button.

When the user clicks ‘Start’, enable timers to start the game.

Repeat

Move enemies across the screen.

Move the player’s character left, right, up or down in response to the arrow keys.

Shoot objects in response to key pressed by player.

If an enemy reaches the right of the screen then
* Place enemy back on the left of the screen
* Increase score by 1.
* Display the score.

If an enemy hits the player’s character then
* Decrease lives by 1.
* Display the lives.

If an enemy is hit by the players projectile then
* Place enemy back on left of screen.
* Increase score by 1.

If lives reach 0 then display game over screen with top ten scores and players score.

Until user clicks the ‘Quit’ button or game is over.

## Initial Game Design:

![dog vs frog](https://user-images.githubusercontent.com/51724738/88490894-db823400-cff2-11ea-9284-d21a24558f31.PNG)

## Documenting:

The documenting of the creation of my game can be found at the link below.
https://docs.google.com/document/d/1QRvwNNNL1gJ5JDsJed5LYU8rxFYnADEPh_zoLtU9BP0/edit?usp=sharing 