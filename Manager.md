The main script, PurpleByte_CharacterCreation, has a few events that can be called.
These events are used in the standalone manager and will also be used in the ESX and QBcore managers, if you want to make your own, this page will show you how.

## client events:
### we can call these events on a client
"PurpleByte_CharacterCreation:OpenCharacterCreator"                -> opens the character creator  
"PurpleByte_CharacterCreation:OpenCharacterCreatorEdit"            -> opens the character editor. needs a "mp_f_freemode_01" or "mp_m_freemode_01" model  
"PurpleByte_CharacterCreation:ApplyCharacterData"                  -> needs to be sent a table with the ped data and applies to the player  
"PurpleByte_CharacterCreation:ApplyCharacterDataToPlayerPed"       -> needs to be sent a table with the ped data and applies to the player ped

### the script does not fire any client side events

## server events:
### there are no server events to be called
### the script will fire a few server events:
"PurpleByte_CharacterCreation:SaveCharacter" -> will also send a ped data table  
"PurpleByte_CharacterCreation:UpdateCharacter" -> will also send a ped data table  

## the ped table:

```
pedData = {  
    bodytype = 1 or 0,  
    parent1 = int,  
    parent2 = int,  
    shapeMix = float,  
    skin1 = int,  
    skin2 = int,  
    skinMix = float,  
    hair = int,  
    hairColor = int,  
    hairHighlightColor = int,  
    eyeColor = int,  
    NOSE_WIDTH = int,  
    NOSE_HEIGHT = int,  
    NOSE_POINT_WIDTH = int,  
    NOSE_BONE_HEIGHT = int,  
    NOSE_POINT_HEIGHT = int,  
    NOSE_BONE_TWIST = int,  
    EYEBROW_HEIGHT = int,  
    EYEBROW_FORWARD = int,  
    CHEEK_HEIGHT = int,  
    CHEEK_WIDTH = int,  
    CHEEK_BONE_WIDTH = int,  
    EYE_CLOSE = int,  
    LIPS = int,  
    JAW_WIDTH = int,  
    JAW_HEIGHT = int,  
    CHIN_HEIGHT = int,  
    CHIN_FORWARD = int,  
    CHIN_WIDTH = int,  
    CHIN_HOLE = int,  
    NECK = int,  
    BLEMISHES = {index = int, opacity = float, color = int},  
    FACIAL_HAIR = {index = int, opacity = float, color = int},  
    EYEBROWS = {index = int, opacity = float, color = int},  
    AGEING = {index = int, opacity = float, color = int},  
    MAKEUP = {index = int, opacity = float, color = int},  
    BLUSH = {index = int, opacity = float, color = int},  
    COMPLEXION = {index = int, opacity = float, color = int},  
    SUN_DAMAGE = {index = int, opacity = float, color = int},  
    LIPSTICK = {index = int, opacity = float, color = int},  
    FRECKLES = {index = int, opacity = float, color = int},  
    CHEST_HAIR = 1{index = int, opacity = float, color = int},  
    BODY_BLEMISHES = 1{index = int, opacity = float, color = int},  
}
```