Welcome to the PurpleByte_CharacterCreation wiki!


***

you can buy it from here: https://purplebyte.tebex.io/

this wiki will explain how to install and use the PurpleByte character creation.


***

This project is focused on the user experience. the player can preview the options before actually choosing them.

#photo2

***

### how it works:

The script is composed around three concepts:

1. The main UI where you actually create your character. resource name (PurpleByte_CharacterCreation). this is called by an event.
2. The photo mode, where you can take new photos of added content (hair, faces, skin textures etc) and the script will auto create these new options in the main UI.
3. The manager. a seperate resource that manages on what to do with the character data (send the newly created character to the DB, applying the character to the player, etc). this manager will be diferent depending on the framework used. for example standalone, esx, qbcore etc.

***

the UI.

#multiple photos showing the ui


