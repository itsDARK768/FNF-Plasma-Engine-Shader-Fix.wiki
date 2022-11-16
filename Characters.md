# Where are characters stored?
These are stored in assets/yourmod/characters

They have their own folder as well, better known for the structure in the template-mod folder that comes with Plasma Engine.


***
# Character directory
when you import a character spritesheet into your character folder, make sure to name the png and xml to spritesheet.png and spritesheet.xml.

for the actual script itself, name it script.hxs.

for icons, either place them in yourmod/images/icons/iconName or yourmod/characters/youcharacter/iconName

for the custom config json, place a character json into your characters/yourcharacter folder and rename it to config.json


***
# Character Vars
curCharacter: As a string type var, it shows what the name of the character is (it can be uppercase and lowercase)

deathCharacter: As a string type var, it tells the game what death character to use when you die as the character (case sensitive)

healthIcon: As a string type var, I highly suggest assigning this character.curCharacter to apply the character icon but if it uses the same icon as another character, then place the name of that character into the field (case sensitive)

isLikeGF: As a bool, it tells the game if this character should act like gf (use danceLeft and danceRight instead of idle for the dance function)

canDance: As a bool, it tells the game if this character should dance to the beat, set to true by default.

isPlayer: As a bool, it tells the game if this character is a player or not, set to false by default.

singDuration: As an int or float, it tells the game how long the character stays in its singing anim before returning to its idle, set to 4 by default.

animTimer: Just don't mess with this, there is no point.

specialAnim: As a bool, it tells the game if its an anim with a singDuration or not.

cameraPosition: As an array of ints or floats, it tells the game where to offset the camera for the character.

positionOffset: As an array of ints or floats, it tells the game where to offset the character for well, general character offset.

healthBarColor: As a color, it tells the game what color that character side of the healthbar is, can be hex, rgb and more.

trail: As an FlxTrail, it will make a trail for the character, the same one as in thorns.


***
# Character functions
create(): the normal create function for a character, comes with the character var. Use the vars above as in character.trail, keep it as a character and don't change it.

createPost(): after everything in the normal create function has been done, idk why this is useful for characters at the moment

loadPsychJSON(): loads a psych engine character json file, make sure to name it config.json in the characters/yourcharacter folder in your mod

loadYoshiJSON(): loads a yoshicrafter engine character json file, make sure to name it config.json in the characters/yourcharacter folder in your mod

loadLeatherJSON(): loads a leather engine character json file, make sure to name it config.json in the characters/yourcharacter folder in your mod

getCamPos(): gets the character camera position, this will return an array.

goToPosition(): a function to make a character go to a location, x is x and y is y.

playAnim(): makes the character play an anim, syntax is the animName, forced, reversed, and startingFrame (starting at 0)

dance(): makes the character play the idle by the beat depending where you put it.