Welcome to the PurpleByte_CharacterCreation wiki!


***

you can buy it from here: https://purplebyte.tebex.io/

this wiki will explain how to install and use the PurpleByte character creation.


***

This project is focused on the user experience. the player can preview the options before actually choosing them.

![image](https://github.com/user-attachments/assets/d18afd71-6b3d-472e-9025-eb2a9e4f2ac0)


***

### how it works:

The script is composed around three concepts:

1. The main UI where you actually create your character. resource name (PurpleByte_CharacterCreation). this is called by an event.
2. The photo mode, where you can take new photos of added content (hair, faces, skin textures etc) and the script will auto create these new options in the main UI.
3. The manager. a seperate resource that manages on what to do with the character data (send the newly created character to the DB, applying the character to the player, etc). this manager will be diferent depending on the framework used. for example standalone, esx, qbcore etc.

***

the UI.

![image](https://github.com/user-attachments/assets/b3b605f7-10bb-4057-9444-3255c569c6f3)
![image](https://github.com/user-attachments/assets/a36e57ca-4bb9-45e6-86a0-31101bbd4114)
![image](https://github.com/user-attachments/assets/39e68bb0-2906-4e61-9a35-7428f9bfd159)


PhotoMode for the admins.
![image](https://github.com/user-attachments/assets/fede41e9-9bc6-46cc-abec-ec848054bb3b)
![image](https://github.com/user-attachments/assets/2a3be10a-af5d-4cd3-bcb6-51e84a62888e)
![image](https://github.com/user-attachments/assets/27e4c6c9-d548-48d6-b00e-bbd4f00797d7)
