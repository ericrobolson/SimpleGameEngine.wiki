Make some sort of game, where players play vs each other. They also have the option to fight a 'Bot'
* This bot is a neural net
* Basically what happens, is the game records inputs/outputs and feeds that into a neural net. Basically figure out how to serialize game data, or just store controls + time, then the bot can utilize that
* The bot NN is downloaded to the player's machine, then they fight
* After the results of the match, the winner's inputs and outputs are sent to the server
* The server then feeds that into it's 'Base' neural net to train that
* The server saves a snapshot of the NN, to send out to other players
A* fter a period of time, a 'Season', the bot's NN is saved to a separate ladder, so that players can play against. It is not trained anymore
* A new 'Season' starts, with the bot being trained