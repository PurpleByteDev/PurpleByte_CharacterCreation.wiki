If you have the know how you can also use this resource in your own framework.
the way this script works is the following:
the main script communicates with events. one to start, and one with the result.

The manager will request for a player to enter into the character creation.
if the player creates a character the resource will anwser back with a character table.

the table is the following:

data = {  
    bodytype,  
    parent1,  
    parent2,  
    shapeMix,  
    skin1,  
    skin2,  
    skinMix,  
    hair,  
    hairColor,  
    hairHighlightColor,  
    eyeColor,  
    NOSE_WIDTH,  
    NOSE_HEIGHT,  
    NOSE_POINT_WIDTH,  
    NOSE_BONE_HEIGHT,  
    NOSE_POINT_HEIGHT,  
    NOSE_BONE_TWIST,  
    EYEBROW_HEIGHT,  
    EYEBROW_FORWARD,  
    CHEEK_HEIGHT,  
    CHEEK_WIDTH,  
    CHEEK_BONE_WIDTH,  
    EYE_CLOSE,  
    LIPS,  
    JAW_WIDTH,  
    JAW_HEIGHT,  
    CHIN_HEIGHT,  
    CHIN_FORWARD,  
    CHIN_WIDTH,  
    CHIN_HOLE,  
    NECK,  
    BLEMISHES{index,type,color1,color2,opacity},  
    FACIAL_HAIR{index,type,color1,color2,opacity},  
    EYEBROWS{index,type,color1,color2,opacity},  
    AGEING{index,type,color1,color2,opacity},  
    MAKEUP{index,type,color1,color2,opacity},  
    BLUSH{index,type,color1,color2,opacity},  
    COMPLEXION{index,type,color1,color2,opacity},  
    SUN_DAMAGE{index,type,color1,color2,opacity},  
    LIPSTICK{index,type,color1,color2,opacity},  
    FRECKLES{index,type,color1,color2,opacity},  
    CHEST_HAIR{index,type,color1,color2,opacity},  
    BODY_BLEMISHES{index,type,color1,color2,opacity},  
}