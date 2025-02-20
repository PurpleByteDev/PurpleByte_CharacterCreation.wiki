after buying you can download your assets here: https://portal.cfx.re/assets/granted-assets

screenshot-basic: https://github.com/citizenfx/screenshot-basic

**In order to use photoMode you need to add screenshot-basic before PurpleByte_CharacterCreation in the server.cfg, like the image below:**
![image](https://github.com/user-attachments/assets/9573657a-87df-4507-a9f5-6cf394bafd7d)

When you access the portal link download this file:
![image](https://github.com/user-attachments/assets/062b74fb-3a49-4a9f-9f12-33c133e9e164)

then you need a manager of your choice ( standalone, qbcore or esx )
![image](https://github.com/user-attachments/assets/b8ea5619-76a2-4139-8d1c-d02d23225650)
![image](https://github.com/user-attachments/assets/902923a2-3628-48c6-85e0-c049aacb4fbc)

after this unzip both folders inside your resource folder.

![image](https://github.com/user-attachments/assets/2b39b6fb-fce1-4466-9cdf-a631479caccf)

after this make sure to write these two lines, the resources names, inside the server.cfg (YOU MUST CHOOSE THE FRAMEWORK YOU ARE USING): 


* ensure PurpleByte_CharacterCreation 
* ensure PurpleByte_CharacterCreation_STANDALONE  |  PurpleByte_CharacterCreation_QBcore  |  PurpleByte_CharacterCreation_ESX

![image](https://github.com/user-attachments/assets/3005330a-9052-419a-bcb0-c289437ec96a)


now depending on the framework some more steps are needed.

**Standalone**:
you are done.

**qbcore**:
you need to comment out an event at "resources\\[qb]\qb-clothing\client\main.lua"

you can find the event by pressing CTRL + F inside the main.lua file and search by "qb-clothes:client:CreateFirstCharacter"

![image](https://github.com/user-attachments/assets/e8fe8919-e166-4ec6-9a94-27e30d89c0d7)

in qb-clothing config.lua delete shop type barber:

![image](https://github.com/user-attachments/assets/6c151e63-911f-4659-a472-eed33429ce80)




video tutorial:
https://www.youtube.com/watch?v=h_ashKIRfos
