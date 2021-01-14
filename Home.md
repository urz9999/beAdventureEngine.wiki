<span class="c8 c30"></span>

<span class="c30 c8"></span>

<span class="c30 c8"></span>

<span class="c30 c8">beAdventurous Engine 1.0</span>

<span class="c2">User manual</span>

<span class="c2"></span>

<span class="c2"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 297.33px;">![](images/image27.png)</span>

<span class="c2"></span>

<span class="c2">A vanilla javascript HTML5 engine for making Point & Click adventures with JSON files</span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2">Developed by Alessandro Gaggia - copyright 2020/2021</span>

# <span class="c26 c8">Index</span>

<span class="c2">Introduction to the engine</span>

<span class="c2">Point & Click adventures</span>

<span class="c2">Convention over configuration</span>

*   <span class="c2">Where to put sprite, sounds, map and font in the project folder</span>

<span class="c2">Engine structure</span>

*   <span class="c2">Main Engine</span>
*   <span class="c2">Settings</span>
*   <span class="c2">SpriteEngine</span>
*   <span class="c2">SoundSystem</span>
*   <span class="c2">MapEngine</span>
*   <span class="c2">InteractableManager</span>
*   <span class="c2">MouseManager</span>
*   <span class="c2">FontManager</span>

<span class="c2">Interactables</span>

*   <span class="c2">Look interactable</span>
*   <span class="c2">Dialog interactable</span>
*   <span class="c2">Object interactable</span>
*   <span class="c2">Interact interactable</span>
*   <span class="c2">Combine interactable</span>
*   <span class="c2">Question interactable</span>
*   <span class="c2">Minigame interactable</span>
*   <span class="c2">Teleport interactable</span>
*   <span class="c2">Exit interactable</span>
*   <span class="c2">Open Url interactable</span>

<span class="c2">Map JSON file</span>

*   <span class="c2">Main properties</span>
*   <span class="c2">Static texts</span>
*   <span class="c2">Objects</span>
*   <span class="c2">Characters</span>
*   <span class="c2">Interactables</span>

<span class="c2">Minigames</span>

*   <span class="c2">The minigames plugin interface and registration</span>

*   <span class="c2">Fallout Mini Game example</span>

*   <span class="c2">How to integrate a minigame</span>

<span class="c2">Tutorial</span>

*   <span class="c2">Simple step by step guide to create a map</span>

<span class="c2">Demo</span>

<span class="c2">Helpful resources</span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2"></span>

# <span class="c26 c8">Introduction to the engine</span>

<span class="c2">The aim of beAdventure Engine is to give users a simple yet powerful way to develop simple Point & Click adventures a la Monkey Island and be able to play them directly from a browser. The engine is written completely in vanilla javascript, no external library needed. Also there is no server access whatsoever so the complete game can be put on modern Cloud storages to gain instant HA and durability with almost 0 costs to maintain the game online.</span>

<span class="c2"></span>

<span>The main structures are represented by JSON files which describe</span> <span class="c11">maps</span><span>and</span> <span class="c11">interactions</span><span class="c2"> between objects and characters in the map. This led to an incredible flexibility both to creating the story and extending the engine itself.</span>

<span class="c2"></span>

# <span class="c26 c8">Point & Click Adventures</span>

<span class="c2">As many know Point & Click adventures are a type of game where the user interacts with a mouse over different objects and characters in the scene to unlock puzzles and mysteries and usually combines different kinds of actions to exploit the situation and progress with the main story.</span>

<span class="c2"></span>

<span class="c2">Exemples come from history, mainly from LucasArt with titles like Secret of Monkey Island, Maniac Mansion, Days of the Tentacle or Indiana Jones and the Fate of Atlantis.</span>

<span class="c2"></span>

<span class="c2">Point & Click Adventures can be played by anyone as they are not fast paced, and can be really enjoyed at any moment.</span>

<span class="c2"></span>

<span>What brought me to define an engine is doing something similar to Cable Detective presented by AWS at the 2020 Re:invent. I saw the potential to</span> <span class="c11">engage people not only when they are at a stand but anytime during a convention by bringing them to play a branded game.</span>

<span class="c2"></span>

<span class="c2">Also, even if this idea was born for work purposes, its nature let you use it for every kind of project, as the possibilities are limitless.</span>

# <span class="c26 c8">Convention over configuration</span>

<span>The project is developed so the user doesn’t need to configure anything in code apart from the JSON files. To do so the Engine</span> <span class="c11">requires the user to follow some convention when creating and saving files</span><span class="c2"> for the game.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Font files</span>

<span>Fonts can be in .otf, .ttf or other</span> <span class="c11">css compatible formats</span><span>and must be included in the</span> <span class="c11">font directory</span><span>inside the</span> <span class="c11">assets</span> <span class="c2">folder. In order to be recognised by the Engine the user must do 2 things:</span>

1.  <span>Add the following line at the top of the</span> <span class="c11">style.css</span> <span>file inside the</span> <span class="c11">css</span><span> folder of the project:  
    </span><span class="c15">@font-face</span> <span class="c1">{</span> <span class="c23">font-family</span><span class="c1">:</span> <span class="c15"><name></span><span class="c1">;  </span><span class="c23">src</span><span class="c1">:</span> <span class="c15">url</span><span class="c1">(</span><span class="c3">'../assets/fonts/<name>.ttf'</span><span class="c1">); }  
    </span><span><name> is very important as it will be referenced by the Engine.</span>
2.  <span>Register the font and style inside the engine by doing so:  
    </span><span class="c15">this</span><span class="c1">.</span><span class="c0">fontManager</span><span class="c1">.</span><span class="c5">addFont</span><span class="c1">(</span><span class="c3">'<name>'</span><span class="c1">, {</span> <span class="c0">color</span><span class="c1">:</span> <span class="c3">'white'</span><span class="c1">,</span> <span class="c0">size</span><span class="c1">:</span> <span class="c7">18</span> <span class="c1 c8">});</span>

<span>This is done in</span> <span class="c11">engine.js</span><span>in the</span> <span class="c11">start(number)</span><span class="c2"> method line 80\. Check the default one as an example.</span>

<span class="c2"></span>

<span>After doing that, the font can be used in any dialog or interface or static text in the game.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Map files</span>

<span>Map files must be named</span> <span class="c11">map<NUMBER>.json</span><span>and must be placed inside the outer</span> <span class="c11">map</span><span>folder in the</span> <span class="c11">assets</span><span class="c2"> directory.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Image Files</span>

<span>Image files are in</span> <span class="c11">png format</span><span class="c2"> and one of the core of the game and can cover different roles:  
</span>

*   <span class="c11">Backgrounds</span><span>: place them inside</span> <span class="c11">assets/images/maps/map<number>/</span><span>calling them as</span> <span class="c11">map<number>_R.png</span><span>,</span> <span class="c11">map<number>_M</span><span>.png,</span> <span class="c11">map<number>_F.png</span><span>, where R is Rear, M is Medium and F is Front. That is because the engine manages 3 backgrounds in 3 different positions to add complexity and flexibility to the scene. Note that these can also be blank 1x1 sprites if you need to do some particular scenes like the intro in the demo.</span>
*   <span class="c11">Cursors:</span><span>cursors are already predefined inside</span> <span class="c11">assets/images/ui/menu/cursors</span><span>, they are in .cur format and can be replaced keeping the same name and created in seconds from this site:</span> <span class="c29">[https://www.cursor.cc/](https://www.google.com/url?q=https://www.cursor.cc/&sa=D&ust=1610619882292000&usg=AOvVaw3xvWVNu_Y32CiDAtuojF6K)</span>
*   <span class="c11">Interface:</span><span class="c2"> every object in the interface has, for now, a predefined dimension and “hotspot”; if you want to modify the interface just replace the files keeping the name and respecting the proportion of useful areas like dialogs spaces, name spaces or object spaces in the inventory.</span>
*   <span class="c11">Objects:</span><span>are the static elements in the scene that can have 1 or 2 states depending if the object has the</span> <span class="c11">trigger property</span><span>in the JSON configuration or not. Simple objects can be placed in</span> <span class="c11">assets/images/ui/objects</span><span>and can be named in any way you want, but keep the name simple and recognizable, possibly in a snake or camel case if needed, as it will be referenced in the JSON file to access the object itself. If the object has 2 states, for example a lever, create 2 files, one for each state, and call them</span> <span class="c11"><name>.png</span><span>and</span> <span class="c11"><name>ON.png</span><span class="c2">. The Engine will automatically use the correct image for the trigger status.</span>
*   <span class="c11">Characters:</span><span>are the animated element in the screen and can be used cleverly to do more than represent a simple PG on the screen, for example the intro screen is composed by a character that acts as an animation. They can be</span> <span class="c11">named as you want</span><span>but some rules must be respected in order to make them work as expected.  
    1) Every character .png is a</span> <span class="c11">spritesheet</span><span>; the main character spritesheet is defined, for now, as a default spritesheet named</span> <span class="c11">main and has the following structure.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 417.36px; height: 430.71px;">![](images/image24.png)</span>

<span>Please respect the frame count for every animation or alter the</span> <span class="c11">spriteManager.js</span><span class="c2"> related method to reflect your number of frames for each animation. Note, in future i’ll hope to parametrize, these values externally to make it easy to configure them.</span>

<span class="c2"></span>

<span>2)</span> <span class="c11">Other characters can have any number of frames</span><span class="c2"> but must have only one animation in horizontal like the example.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 456.00px; height: 84.00px;">![](images/image2.png)</span>

<span class="c2"></span>

<span class="c2">3) Files must be named simply for convenience as they will be referenced in JSON files.</span>

<span class="c2"></span>

<span>4) Files must be placed in</span> <span class="c11"> assets/images/ui/pgs</span><span class="c2">.</span>

<span class="c2"></span>

<span class="c11">Pro tip:</span><span>For heavy animations you can save the file in</span> <span class="c11">.gif</span><span> or .</span><span class="c11">jpeg</span><span>format, just keep the extension as</span> <span class="c11">.png</span><span class="c2">, just remember the style of game you are creating, Gifs and Jpegs reduce image quality!</span>

<span class="c2"></span>

<span class="c11">Faces:</span> <span>faces are related to animated characters, they must be</span> <span class="c11">124x124</span><span> in .</span><span class="c11">png</span><span>format and have the following structure</span> <span class="c11"><name>Face.png.</span> <span>They are saved inside the character folder:</span> <span class="c11">assets/images/ui/pgs/</span><span class="c2">.  

Example:</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 456.00px; height: 84.00px;">![](images/image2.png)</span>

<span class="c11">eri</span><span class="c2">.png</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 147.51px; height: 147.51px;">![](images/image13.png)</span>

<span class="c11">eri</span><span class="c2">Face.png</span>

<span class="c2"></span>

<span class="c13 c8 c11"></span>

<span class="c13 c8 c11">Music files</span>

<span>Music files are in .</span><span class="c11">mp3</span> <span>format and must be placed in</span> <span class="c11">assets/musics</span><span class="c2">. Remember as always to use simple names as they will be referenced in JSON files.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Sound files</span>

<span>Sound files are in .</span><span class="c11">wav</span> <span>format and must be placed in</span> <span class="c11">assets/sounds</span><span class="c2">. Remember as always to use simple names as they will be referenced in JSON files.</span>

<span class="c13 c8 c11"></span>

<span class="c13 c8 c11">Minigames</span>

<span class="c2">Minigames lives on their own but must respect 4 important rules:</span>

1.  <span>The minigame interface must be copied from</span> <span class="c11">minigame.js</span><span class="c2"> and used as a guide to define the entry and exit point of the minigame</span>
2.  <span>The minigame must be placed in its own directory inside</span> <span class="c11">assets/minigames</span><span class="c2">. Inside that folder you can put your own sounds, musics, images, etc.</span>
3.  <span>The minigame style in css, if needed must be placed at the bottom of the</span> <span class="c11">style.css</span><span class="c2"> main file.</span>
4.  <span>The minigame js dependencies must be registered after the engine dependencies and the minigame must be registered with a unique name in the engine. Example below:  
    </span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 550.32px; height: 395.10px;">![](images/image11.png)</span>

<span class="c2">Once a minigame is registered in the Engine, it can be called using its name inside a proper interactable.</span>

# <span class="c8 c26">Engine Structure</span>

<span class="c2">The Engine is currently composed of 9 Javascript files each one in charge of managing a specific aspect of a Point & Click game. The purpose of this chapter is to analyse them to give a hint to the developer on how to extend the current version.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Engine.js</span>

<span class="c2">This is the main file and calls all other classes to make the game loop cycle work as expected. In this class there are some methods and variables to be aware of.</span>

<span class="c2"></span>

<span class="c0">gameCanvas</span><span class="c1 c8">;</span>

<span class="c21 c27">This is used to access the game canvas registered in the constructor, with this in all the drawing operations you can access the game context with</span> <span class="c0 c8">.getContext(“2d”);</span>

<span class="c17 c8"></span>

<span class="c0">gameWidth</span><span class="c1">;</span>

<span class="c0">gameHeight</span><span class="c1 c8">;</span>

<span class="c17 c8">These are used to always get the actual viewport dimensions despite pixel ratio correction</span>

<span class="c17 c8"></span>

<span class="c0">settings</span><span class="c1 c8">;</span>

<span class="c0">soundSystem</span><span class="c1 c8">;</span>

<span class="c0">spriteManager</span><span class="c1 c8">;</span>

<span class="c0">fontManager</span><span class="c1 c8">;</span>

<span class="c0">mapManager</span><span class="c1 c8">;</span>

<span class="c0">mouseManager</span><span class="c1 c8">;</span>

<span class="c0">interactableManager</span><span class="c1 c8">;</span>

<span class="c17 c8">These are all the other classes included in the main one</span>

<span class="c1 c8"></span>

<span class="c0">gameStatus</span><span class="c1 c8">;</span>

<span class="c0">gameVariables</span><span class="c1 c8">;</span>

<span class="c17 c8">These two variables are very important to maintain the status and the global variable coherent across all the engine systems. You can always use them to get access to the most current state of the game and all of its elements obtained from the JSON configuration files.</span>

<span class="c1 c8"></span>

<span class="c5">constructor</span><span class="c1 c8">(canvasId) {}</span>

<span class="c17 c8">Pass the Game Canvas you’ve created as an Id to the Engine, that will link the canvas to the engine.</span>

<span class="c1 c8"></span>

<span class="c5">start</span><span class="c1 c8">(number) {}</span>

<span class="c17 c8">This will be used to start the game passing the first map to use: just set the number e.g: 0 or 1.</span>

<span class="c1 c8"></span>

<span class="c5">registerMiniGame</span><span class="c1 c8">(name, miniGame) {}</span>

<span class="c17 c8">This will register a minigame to the engine given a unique name to recall it.</span>

<span class="c1 c8"></span>

<span class="c5">gameLoop</span><span class="c1 c8">(time) {}</span>

<span class="c21 c27">This is the actual game loop and it takes the time given by the</span> <span class="c0">requestAnimationFrame()</span><span class="c2 c27">method. Inside the method there are 4 important areas:</span>

1.  <span class="c2 c27">Define the game tick by resolving the internal clock with the cpu time.</span>
2.  <span class="c2 c27">Manage the game logic, altering all the variables in place.</span>
3.  <span class="c2 c27">Animate all the game elements, providing updates to the game graphics.</span>
4.  <span class="c2 c27">Draw the graphics.</span>

<span class="c1 c8"></span>

<span class="c5">fixDpi</span><span class="c1 c8">() {}</span>

<span class="c17 c8">This method is used to correct aspect ratio on modern screens and scale the canvas context accordingly.</span>

<span class="c1 c8"></span>

<span class="c5">drawLoader</span><span class="c1 c8">() {}</span>

<span class="c5">drawMap</span><span class="c1 c8">() {}</span>

<span class="c21 c27">All the draws operations can be controlled by the</span> <span class="c0">gamestatus.levelStatus</span><span class="c17 c8"> variable allowing to separate different draws operations per different game screens. At the moment we have: loader, map and minigame status. Other statuses can be defined as simple numbers and the relative logic and drawing can be put here.</span>

<span class="c1 c8"></span>

<span class="c5">animateLoader</span><span class="c1 c8">() {}</span>

<span class="c5">animateMap</span><span class="c1 c8">() {}</span>

<span class="c17 c8">Same as per the drawing operations the animate operations depend on the levelStatus variable.</span>

<span class="c1 c8"></span>

<span class="c5">lerp</span> <span class="c1 c8">(start, end, amt){}</span>

<span class="c17 c8">This is a simple Lerp function to help during movement and animation transitions.</span>

<span class="c8 c17"></span>

<span class="c8 c21 c11 c27 c32">Settings.js</span>

<span class="c17 c8">Just put some configuration variables here, can be easily extended by adding a new variable as you need it.</span>

<span class="c17 c8"></span>

<span class="c13 c8 c11">FontManager.js</span>

<span class="c2">Font Manager is class devoted to register and draw texts on the canvas this is a list of methods that you can find inside:</span>

<span class="c2"></span>

<span class="c0">fontList</span><span class="c1 c8">;</span>

<span>Used to hold all the fonts registered for the engine. By default</span> <span class="c29">[starmap](https://www.google.com/url?q=https://www.fontpalace.com/font-details/00-starmap-truetype/&sa=D&ust=1610619882309000&usg=AOvVaw2LpzEKIyR6ItW43eRSVQTp)</span><span> is already loaded.</span>

<span class="c0">gameVariables</span><span class="c1 c8">;</span>

<span class="c0">settings</span><span class="c1 c8">;</span>

<span>These two are references for the gameVariables from engine.js and settings Class from settings.js</span>

<span class="c1 c8"></span>

<span class="c5">constructor</span><span class="c1 c8">(gameVariables, settings) {}</span>

<span class="c1 c8"></span>

<span class="c5">addFont</span><span class="c1 c8">(name, style) {}</span>

<span class="c2">This is used to register a font in the engine with this format:</span>

<span class="c15">this</span><span class="c1">.</span><span class="c0">fontManager</span><span class="c1">.</span><span class="c5">addFont</span><span class="c1">(</span><span class="c3">'starmap'</span><span class="c1">, {</span> <span class="c0">color</span><span class="c1">:</span> <span class="c3">'white'</span><span class="c1">,</span> <span class="c0">size</span><span class="c1">:</span> <span class="c7">18</span> <span class="c1">});</span>

<span class="c1 c8"></span>

<span class="c5">drawText</span><span class="c1 c8">(canvas, maxWidth, text, x, y, fontName, color, stroke) {}</span>

<span class="c2">Draw text on the canvas with some caveats:</span>

1.  <span>Given</span> <span class="c11">maxWidth</span> <span class="c2">you can define how much the text must spread horizontally before breaking to next line</span>
2.  <span class="c11">text</span> <span>can contain metacharacter to allow for styled text using §r, §b, §i or §0-9 to go from regular to bold to italic and to change from</span> <span class="c11">color</span><span class="c2"> to some predefined one defined in settings.js</span>
3.  <span class="c11">stroke</span><span class="c2"> can be omitted as by default its value is false</span>

<span>An example of using</span> <span class="c11">drawText</span><span class="c2"> is the following:</span>

<span class="c15">this</span><span class="c1">.</span><span class="c0">fontManager</span><span class="c1">.</span><span class="c5">drawText</span><span class="c1">(</span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameCanvas</span><span class="c1">,</span> <span class="c7">200</span><span class="c1">,</span> <span class="c27 c39">name</span><span class="c1">,</span> <span class="c7">310</span><span class="c1">,</span> <span class="c7">180</span><span class="c1">,</span> <span class="c3">'starmap'</span><span class="c1">,</span> <span class="c3">'white'</span><span class="c1 c8">);</span>

<span class="c2"></span>

<span>Following are some private methods included in drawText.</span>

<span class="c1 c8"></span>

<span class="c5">drawOrStroke</span><span class="c1 c8">(ctx, text, x, y, fill) {}</span>

<span class="c1 c8"></span>

<span class="c5">drawStyledText</span><span class="c1 c8">(ctx, text, x, y, fontName, size, fill) {}</span>

<span class="c1 c8"></span>

<span class="c5">transformVariables</span><span class="c1 c8">(text) {}</span>

<span class="c1 c8"></span>

<span class="c5">getTriggerValue</span><span class="c1 c8">(match) {}</span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c2">…</span>

<span class="c2"></span>

# <span class="c26 c8">Interactables</span>

<span class="c2">Interactables are the core of the game engine as they define how elements interact to the player and to each other in order to unlock new pieces of the scenes and help the player complete the story. All of the interactables can be created inside the JSON maps. Here is a list of all the interactable already created, at the end will see how it is possible to define a new interactable.</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Look interactable</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 35.00px; height: 23.00px;">![](images/image8.png)</span>

<span class="c2">This is the interactable that can be used to describe something in the scene. Is one of the most simple. This is the structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"look"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8">  ]</span>

<span class="c1 c8">}</span>

<span>Messages can be 1 or n. This</span> <span class="c11">interactable</span><span>as</span> <span class="c11">no effect</span><span> apart defining a dialog.</span>

<span class="c13 c8 c11"></span>

<span class="c13 c8 c11"></span>

<span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11">Dialog interactable</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 37.50px; height: 25.00px;">![](images/image1.png)</span>

<span class="c2">This interactable is similar to the look interactable apart from the fact that it is explicit to the player that it is a dialog between the main character and an NPC. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"dialog"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8">  ]</span>

<span class="c1 c8">}</span>

#### <span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11">Object interactable</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 36.00px; height: 32.00px;">![](images/image21.png)</span>

<span class="c2">This is used to define an object that can be taken by the user by clicking over it. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"object"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"description"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"sound"</span><span class="c1">:  </span><span class="c3">"(optional) filename.extension"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ]</span>

<span class="c1 c8">}</span>

<span class="c1 c8"></span>

<span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11">Interact interactable</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 36.00px; height: 32.00px;">![](images/image21.png)</span>

<span class="c2">Interact is used to describe elements which change state or trigger changes in the scene or are useful for later combining actions. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"interact"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"trigger"</span><span class="c1">:</span> <span class="c3">"toggle/0/1"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"sound"</span><span class="c1">:  </span><span class="c3">"(optional) filename.extension"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ]</span>

<span class="c1">}</span>

<span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11">Combine interactable</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 28.00px; height: 25.00px;">![](images/image3.png)</span>

<span class="c2">Combine allows to verify if the user possesses some objects or activated some triggers to get a specific result. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"combine"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"conditions"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"object"</span><span class="c1">: {</span> <span class="c0">"name"</span> <span class="c1">:</span> <span class="c3">"<object_name>"</span><span class="c1">,</span> <span class="c0">"value"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">} },</span>

<span class="c1">{</span> <span class="c0">"trigger"</span><span class="c1">: {</span> <span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"eri"</span><span class="c1">,</span> <span class="c0">"value"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">} },</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"result"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"trigger"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">},</span>

<span class="c1">{</span> <span class="c0">"object"</span><span class="c1">: {</span> <span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"<object_name>"</span><span class="c1">,</span> <span class="c0">"description"</span><span class="c1">:</span> <span class="c3">"String"</span> <span class="c1 c8">} },</span>

<span class="c1">{</span> <span class="c0">"sound"</span><span class="c1">:  </span><span class="c3">"filename.extension"</span> <span class="c1 c8">}</span>

<span class="c1">{</span> <span class="c0">"wingame"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"notMetMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8">],</span>

<span class="c1"> </span><span class="c0">"completedMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ]</span>

<span class="c1">}</span>

<span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11">Question interactable</span>

#### <span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 38.00px; height: 25.00px;">![](images/image1.png)</span>

<span class="c2">Used to define a question with several answers (max 4) and a reward along with different messages for the different results. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"question"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"question"</span><span class="c1 c8">: {</span>

<span class="c1">   </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">   </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">   </span><span class="c0">"answers"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1">,</span> <span class="c0">"valid"</span><span class="c1">:  </span><span class="c7">0/1</span> <span class="c1 c8">},</span>

<span class="c1 c8">     ...</span>

<span class="c1 c8">   ],</span>

<span class="c1">   </span><span class="c0">"result"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"trigger"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">},</span>

<span class="c1">{</span> <span class="c0">"object"</span><span class="c1">: {</span> <span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"<object_name>"</span><span class="c1">,</span> <span class="c0">"description"</span><span class="c1">:</span> <span class="c3">"String"</span> <span class="c1 c8">} },</span>

<span class="c1">{</span> <span class="c0">"sound"</span><span class="c1">:  </span><span class="c3">"filename.extension"</span> <span class="c1 c8">}</span>

<span class="c1">{</span> <span class="c0">"wingame"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">}</span>

<span class="c1 c8">     ...</span>

<span class="c1 c8">   ]</span>

<span class="c1 c8"> },</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"goodAnswerMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"wrongAnswerMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"completedMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ]</span>

<span class="c1 c8">}</span>

<span class="c1 c8"></span>

#### <span class="c13 c8 c11">Minigame interactable</span>

#### <span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 28.00px; height: 25.00px;">![](images/image3.png)</span>

<span class="c2">This is used to launch a minigame. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"minigame"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"game"</span><span class="c1">:</span> <span class="c3">"<minigame_id>"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"conditions"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"object"</span><span class="c1">: {</span> <span class="c0">"name"</span> <span class="c1">:</span> <span class="c3">"<object_name>"</span><span class="c1">,</span> <span class="c0">"value"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">} },</span>

<span class="c1">{</span> <span class="c0">"trigger"</span><span class="c1">: {</span> <span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"eri"</span><span class="c1">,</span> <span class="c0">"value"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">} },</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"result"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"trigger"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">},</span>

<span class="c1">{</span> <span class="c0">"object"</span><span class="c1">: {</span> <span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"<object_name>"</span><span class="c1">,</span> <span class="c0">"description"</span><span class="c1">:</span> <span class="c3">"String"</span> <span class="c1 c8">} },</span>

<span class="c1">{</span> <span class="c0">"sound"</span><span class="c1">:  </span><span class="c3">"filename.extension"</span> <span class="c1 c8">}</span>

<span class="c1">{</span> <span class="c0">"wingame"</span><span class="c1">:</span> <span class="c7">1</span> <span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"notMetMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"completedMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"retryMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ]</span>

<span class="c1">}</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Teleport interactable</span>

#### <span class="c2">This interactable is used to go from one scene to another directly. Is perfect for cutscenes. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"teleport"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"goTo"</span><span class="c1">:</span> <span class="c23"><</span><span class="c7">mapNumber></span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"spawn"</span><span class="c1">: [</span><span class="c23"><numberX></span><span class="c1">,</span> <span class="c23"><</span><span class="c7">numberY></span><span class="c1 c8">]</span>

<span class="c1 c8">}</span>

<span class="c1 c8"></span>

#### <span class="c13 c8 c11">Exit interactable</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 31.00px; height: 29.00px;">![](images/image9.png)</span>

<span class="c2">Same as the teleport interactable, the exit interactable is used for transition between game maps and some conditions can be applied to prevent teleporting before they are met. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"exit"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"door"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"goTo"</span><span class="c1">:</span> <span class="c23"><</span><span class="c7">mapNumber></span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"spawn"</span><span class="c1">: [</span><span class="c23"><numberX></span><span class="c1">,</span> <span class="c23"><</span><span class="c7">numberY></span><span class="c1 c8">],</span>

<span class="c1"> </span><span class="c0">"conditions"</span><span class="c1 c8">: [</span>

<span class="c1">{</span> <span class="c0">"object"</span><span class="c1">: {</span> <span class="c0">"name"</span> <span class="c1">:</span> <span class="c3">"<object_name>"</span><span class="c1">,</span> <span class="c0">"value"</span><span class="c1">:</span> <span class="c15">1</span><span class="c7"> </span><span class="c1 c8">} },</span>

<span class="c1">{</span> <span class="c0">"trigger"</span><span class="c1">: {</span> <span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"<trigger_name>"</span><span class="c1">,</span> <span class="c0">"value"</span><span class="c1">:</span> <span class="c23"><0/1></span><span class="c7"> </span><span class="c1 c8">} }</span>

<span class="c1 c8"> ],</span>

<span class="c1"> </span><span class="c0">"notMetMessages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self/other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"<main/object_name/character_name>"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8">   ...</span>

<span class="c1 c8"> ]</span>

<span class="c1 c8">}</span>

#### <span class="c13 c8 c11"></span>

#### <span class="c8 c11 c13">Open Url interactable</span>

<span class="c2">Open url allows to open a different url, Beware this is a destructive action so can be called just once. The idea is to use it for going to a crm form. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"openurl"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"<object_name/character_name>"</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"url"</span><span class="c1">:</span> <span class="c3">"https://www.google.it"</span>

<span class="c1 c8">}</span>

# <span class="c26 c8">Map JSON file</span>

<span class="c2">Following is the structure of a game Map file. The file is written in JSON format. Here you can basically define your entire game. Structure:</span>

<span class="c2"></span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"interactables"</span><span class="c1 c8">: [...],</span>

<span class="c1"> </span><span class="c0">"characters"</span><span class="c1 c8">: [...],</span>

<span class="c1"> </span><span class="c0">"objects"</span><span class="c1 c8">: [...],</span>

<span class="c1"> </span><span class="c0">"staticTexts"</span><span class="c1 c8">: [...],</span>

<span class="c1"> </span><span class="c0">"bg_R_offset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"bg_M_offset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"bg_F_offset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"startingPoint"</span><span class="c1">: [</span><span class="c7">number</span><span class="c1">,</span> <span class="c23">number</span><span class="c1 c8">],</span>

<span class="c1"> </span><span class="c0">"startingMusic"</span><span class="c1">:</span> <span class="c3">"filename.mp3"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"walkableOffset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c1 c8">}</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Main properties</span>

<span class="c2">These properties must always be there:</span>

<span class="c0">"bg_R_offset"</span><span class="c1">:</span> <span class="c7">number (y offset of bg)</span><span class="c1 c8">,</span>

<span class="c0">"bg_M_offset"</span><span class="c1">:</span> <span class="c7">number (y offset of bg)</span><span class="c1 c8">,</span>

<span class="c0">"bg_F_offset"</span><span class="c1">:</span> <span class="c7">number (y offset of bg)</span><span class="c1 c8">,</span>

<span class="c0">"startingPoint"</span><span class="c1">: [</span><span class="c7">number</span><span class="c1">,</span> <span class="c7">number</span><span class="c1 c8">],</span>

<span class="c0">"startingMusic"</span><span class="c1">:</span> <span class="c3">"filename.mp3"</span><span class="c1 c8">,</span>

<span class="c0">"walkableOffset"</span><span class="c1">:</span> <span class="c7">number (y offset of player)</span><span class="c1 c8">,</span>

<span class="c0">"noplayer"</span><span class="c1">:</span> <span class="c15 c8">true (optional: for cutscenes),</span>

<span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String"</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Static texts</span>

<span class="c2">(OPTIONALS) Some texts displayed over the screen</span>

<span class="c1 c8">{</span>

<span class="c0">  "name"</span><span class="c1">:</span> <span class="c3">"String (unique id)"</span><span class="c1 c8">,</span>

<span class="c0">  "width"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c0">  "text"</span><span class="c1">:</span> <span class="c3">"String"</span><span class="c1 c8">,</span>

<span class="c0">  "color"</span><span class="c1">:</span> <span class="c3">"html5 valid color, eg: white, black, #445566, rgba(1,1,1,0.3)"</span><span class="c1 c8">,</span>

<span class="c0">  "font"</span><span class="c1">:</span> <span class="c3">"String (any registered font name)"</span><span class="c1 c8">,</span>

<span class="c0">  "x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1"></span> <span class="c0">"y"</span><span class="c1">:</span> <span class="c7 c8">number</span>

<span class="c1">}</span>

<span class="c2"></span>

<span class="c2"></span>

#### <span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11"></span>

#### <span class="c13 c8 c11">Objects</span>

<span class="c2">Static elements on the screen. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String (unique id)"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7 c8">number</span>

<span class="c1">}</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Characters</span>

<span class="c2">Defines all the animated sprites here, this area can also be cleverly used for screen animations, using “big sprites”. Structure:</span>

<span class="c1 c8">{</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"String (unique id)"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"sWidth"</span><span class="c1">:</span> <span class="c7">number (the single frame width)</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"frames"</span><span class="c1">:</span> <span class="c7">number (frames)</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">number</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7 c8">number</span>

<span class="c1 c8">}</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Interactables</span>

<span class="c2">All the bounding boxes with special interaction available on the map, please refer to the previous chapter for detailed information.</span>

# <span class="c26 c8">Minigames</span>

<span class="c2">Minigames are real javascript games that lives on their own, but, in order to be called inside the main game loop they must adhere to some interfaces and conventions.</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">The minigames plugin interface and registration</span>

<span class="c2">First thing first: in order to create a minigame you must create a javascript file that adhere to this interface. In case you need external libraries invoke them in the index.html file before adding the main js file (follow the example at the beginning of this manual).</span>

<span class="c2"></span>

<span class="c2">The structure for the main file is the following:</span>

<span class="c5">constructor</span><span class="c1 c8">(</span>

<span class="c1 c8">    gameCanvas,</span>

<span class="c1 c8">    gameWidth,</span>

<span class="c1 c8">    gameHeight,</span>

<span class="c1 c8">    settings,</span>

<span class="c1 c8">    soundSystem,</span>

<span class="c1 c8">    spriteManager,</span>

<span class="c1 c8">    fontManager,</span>

<span class="c1 c8">    mapManager,</span>

<span class="c1 c8">    mouseManager,</span>

<span class="c1 c8">    interactableManager,</span>

<span class="c1 c8">    gameStatus,</span>

<span class="c1 c8">    gameVariables) {}</span>

<span class="c1 c8"></span>

<span class="c5">start</span><span class="c1 c8">() {}</span>

<span class="c1 c8"></span>

<span class="c5">animate</span><span class="c1 c8">(time) {}</span>

<span class="c1 c8"></span>

<span class="c5">draw</span><span class="c1 c8">(time) {}</span>

<span class="c1 c8"></span>

<span class="c5">processMovement</span><span class="c1 c8">(canvasX, canvasY) {}</span>

<span class="c1 c8"></span>

<span class="c5">processClicks</span><span class="c1 c8">(canvasX, canvasY) {}</span>

<span class="c1 c8"></span>

<span class="c21 c27">Everything is passed to the minigame in order to access all the functions and statuses of the main game. It is NOT fundamental to use all of these methods as they are mainly here to manage games done in canvas mode, BUT</span> <span class="c0">start()</span><span class="c20"> </span><span class="c17 c8">is mandatory in order to make the game start, we’ll see how.</span>

<span class="c17 c8"></span>

<span class="c5">animate</span><span class="c1 c8">(time) {}</span>

<span class="c17 c8">Animate here is used when you need to define an animation cycle just like in the main game, you also have access to timer and the game tick is already taken care of; this method is called already at the right speed.</span>

<span class="c17 c8"></span>

<span class="c5">draw</span><span class="c1 c8">(time) {}</span>

<span class="c17 c8">Used if you need to draw anything on the main canvas. Dpi and clear buffer are already taken care of. You can also have access to every spriteManager and fontManager’s method you need to help you out.</span>

<span class="c1 c8"></span>

<span class="c5">processMovement</span><span class="c1 c8">(canvasX, canvasY) {}</span>

<span class="c5">processClicks</span><span class="c1 c8">(canvasX, canvasY) {}</span>

<span class="c17 c8">Here you can manage click and mouse’s movements on the canvas. Please note that as said before, this is not necessary as you can develop a minigame by other means and use it inside the main game, the FalloutMinigame is an example of this.</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">How to integrate a minigame</span>

<span>To integrate a minigame you need to</span> <span class="c11">put all of your code, images, sound and music inside a folder</span><span>and put that folder in</span> <span class="c11">assets/minigames</span><span>. If you need CSS please add it</span> <span class="c11">after engine css in style.css</span><span class="c2">.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 186.68px; height: 114.50px;">![](images/image14.png)</span>

<span>If you manage to do so, please consider</span> <span class="c11">packing your game in a single js file</span><span class="c2">.</span>

<span>Then here you can see how to add custom CSS rules; just put them in</span> <span class="c11">src/css/style.css</span><span class="c2">:</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 447.03px; height: 288.71px;">![](images/image12.png)</span>

<span class="c2"></span>

<span>Then you need to</span> <span class="c11">add dependencies to the index.html</span><span class="c2">:</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 477.50px; height: 98.71px;">![](images/image30.png)</span>

<span class="c2">And register the minigame before launching the engine. Just use a unique name to identify it:</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 387.50px; height: 88.80px;">![](images/image16.png)</span>

<span class="c2">Two thing are mandatory and must taken care of in your code: Starting and Finishing conditions.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Starting a minigame</span>

<span>For an example this is the content of the fallout minigame which uses standard html to define the game screen. So in order to make it work with the current system a couple of commands must be issued, which in part are mandatory in every minigame. These are issued in</span> <span class="c24">start()</span><span class="c8 c25 c21">.</span>

<span class="c33 c35 c27"></span>

<span class="c33 c35 c27">// Hide current canvas and stop current music</span>

<span class="c15">this</span><span class="c1">.</span><span class="c0">currentMusic</span> <span class="c1">=</span> <span class="c15">this</span><span class="c1">.</span><span class="c0">gameVariables</span><span class="c1">.</span><span class="c0">currentMusic</span><span class="c1 c8">;</span>

<span class="c15">this</span><span class="c1">.</span><span class="c0">soundSystem</span><span class="c1">.</span><span class="c5">stopBackgroundMusic</span><span class="c1 c8">();</span>

<span class="c15">this</span><span class="c1">.</span><span class="c0">gameCanvas</span><span class="c1">.</span><span class="c0">parentElement</span><span class="c1">.</span><span class="c0">style</span><span class="c1">.</span><span class="c0">display</span> <span class="c1">=</span> <span class="c3">"none"</span><span class="c1 c8">;</span>

<span class="c15">this</span><span class="c1">.</span><span class="c0">gameStatus</span><span class="c1">.</span><span class="c0">minigameWin</span> <span class="c1">=</span> <span class="c15">undefined</span><span class="c1 c8">;</span>

<span>As can be seen we remove and save current music from the main game, make the original game invisible (which also stops the rendering process from using CPU and GPU) and most importantly we</span> <span class="c11">set</span> <span class="c15">this</span><span class="c1">.</span><span class="c0">gameStatus</span><span class="c1">.</span><span class="c0">minigameWin</span> <span class="c21 c27">to</span> <span class="c15">undefined</span><span class="c21 c27">. This is mandatory as guarantee that the engine</span> <span class="c21 c11 c27">recognizes being in minigame mode</span><span class="c17 c8">. After tis you can proceed coding your game as you see fit.</span>

<span class="c17 c8"></span>

<span class="c8 c32 c21 c11 c27">Ending a minigame</span>

<span class="c17 c8">Minigames must have 2 outcomes: winning or losing, so in order to make everything work as expected in the example minigame two methods are created which are called when a player win or loses the minigame inside the game’s loop.</span>

<span class="c17 c35 c37"></span>

<span class="c5">Success</span><span class="c1 c8">() {</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c5">UpdateOutput</span><span class="c1">(</span><span class="c3">"Access granted."</span><span class="c1 c8">);</span>

<span class="c1">   </span><span class="c33 c35 c27">// Do success here</span>

<span class="c27 c33">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameStatus</span><span class="c1">.</span><span class="c0">minigameWin</span> <span class="c1">=</span> <span class="c15">true</span><span class="c1 c8">;</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameVariables</span><span class="c1">.</span><span class="c0">currentMusic</span> <span class="c1">=</span> <span class="c15">this</span><span class="c1">.</span><span class="c0">currentMusic</span><span class="c1 c8">;</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">soundSystem</span><span class="c1">.</span><span class="c5">playBackgroundMusic</span><span class="c1">(</span><span class="c15">this</span><span class="c1">.</span><span class="c0">currentMusic</span><span class="c1 c8">);</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameCanvas</span><span class="c1">.</span><span class="c0">parentElement</span><span class="c1">.</span><span class="c0">style</span><span class="c1">.</span><span class="c0">display</span> <span class="c1">=</span> <span class="c3">"block"</span><span class="c1 c8">;</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c5">destroyGame</span><span class="c1 c8">();</span>

<span class="c1 c8">}</span>

<span class="c17 c8">When the player wins, we set some important variables:</span>

*   <span class="c15">this</span><span class="c1">.</span><span class="c0">gameStatus</span><span class="c1">.</span><span class="c0">minigameWin</span> <span class="c1">=</span> <span class="c15">true</span><span class="c17 c8"> to ensure we return to the main game in winning mode. This will lead to winning messages and results defined in the map’s interactable.</span>
*   <span class="c15">this</span><span class="c1">.</span><span class="c0">gameCanvas</span><span class="c1">.</span><span class="c0">parentElement</span><span class="c1">.</span><span class="c0">style</span><span class="c1">.</span><span class="c0">display</span> <span class="c1">=</span> <span class="c3">"block"</span><span class="c17 c8"> we show the main canvas again.</span>
*   <span class="c21 c27">We remove all the created html for the minigame from index.html. Please note that only the</span> <span class="c21 c11 c27">gameStatus</span><span class="c17 c8"> variable is mandatory, the rest is done to accommodate the nature of this particular game which draws in a different way from the main game.</span>

<span class="c17 c8"></span>

<span class="c1 c8"></span>

<span class="c5">Failure</span><span class="c1 c8">() {</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c5">UpdateOutput</span><span class="c1">(</span><span class="c3">"Access denied."</span><span class="c1 c8">);</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c5">UpdateOutput</span><span class="c1">(</span><span class="c3">"Lockout in"</span><span class="c1 c8">);</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c5">UpdateOutput</span><span class="c1">(</span><span class="c3">"progress."</span><span class="c1 c8">);</span>

<span class="c1">   </span><span class="c33 c27 c35">// Do failure here</span>

<span class="c33 c27">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameStatus</span><span class="c1">.</span><span class="c0">minigameWin</span> <span class="c1">=</span> <span class="c15">false</span><span class="c1 c8">;</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameVariables</span><span class="c1">.</span><span class="c0">currentMusic</span> <span class="c1">=</span> <span class="c15">this</span><span class="c1">.</span><span class="c0">currentMusic</span><span class="c1 c8">;</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">soundSystem</span><span class="c1">.</span><span class="c5">playBackgroundMusic</span><span class="c1">(</span><span class="c15">this</span><span class="c1">.</span><span class="c0">currentMusic</span><span class="c1 c8">);</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c0">gameCanvas</span><span class="c1">.</span><span class="c0">parentElement</span><span class="c1">.</span><span class="c0">style</span><span class="c1">.</span><span class="c0">display</span> <span class="c1">=</span> <span class="c3">"block"</span><span class="c1 c8">;</span>

<span class="c1">   </span><span class="c15">this</span><span class="c1">.</span><span class="c5">destroyGame</span><span class="c1 c8">();</span>

<span class="c1 c8">}</span>

<span class="c21 c27">The failure condition is similar but we set</span> <span class="c15">this</span><span class="c1">.</span><span class="c0">gameStatus</span><span class="c1">.</span><span class="c0">minigameWin</span> <span class="c1">=</span> <span class="c15">false</span><span class="c17 c8">, this way we enter in losing mode the main loop and the failure messages will be parsed from the map.</span>

<span class="c2"></span>

#### <span class="c13 c8 c11">Fallout Mini Game example</span>

<span class="c2">Included in the source code there is also the fallout hacking minigame, modified to be used inside the engine. The code is very small (500 lines) and can be used as an interesting example of how a minigame can be done diverging from the original engine system. What is important is to always show one thing: the minigame or the main game.</span>

# <span class="c26 c8">Tutorial</span>

<span class="c2">Simple step by step guide to create a map.</span>

<span class="c2"></span>

<span>Start by downloading the source code from the repo:</span> <span class="c29">[https://github.com/urz9999/beAdventureEngine/](https://www.google.com/url?q=https://github.com/urz9999/beAdventureEngine/&sa=D&ust=1610619882551000&usg=AOvVaw2i4uErg1QE9gb5uX4VzX7j)</span><span class="c2"> </span>

<span class="c2"></span>

<span class="c2">The source code can be placed anywhere on your computer. Then go to the src folder.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Prepare the project</span>

<span class="c2"></span>

<span>You can keep or remove all images in</span> <span class="c11">assets/images/ui/maps</span> <span>and in</span> <span class="c11">assets/images/ui/objects</span> <span>and</span> <span class="c11">assets/images/ui/pgs</span><span>. Keep the images in the</span> <span class="c11">menu</span><span class="c2"> as they can be replaced but give exact dimension templates. You can also keep the original graphics for the tutorial.</span>

<span class="c2"></span>

<span class="c2">Clear the minigame directory if you don’t plan to add the default minigame to your demo.</span>

<span class="c2"></span>

<span>Go to</span> <span class="c11">index.html</span><span class="c2"> and if you have removed the minigame, remove the .js relative to the minigame. Now you have a cleaned project to start creating your own map to test.</span>

<span class="c2"></span>

<span class="c13 c8 c11">Create a new map</span>

<span>To create a map take the default code in the</span> <span class="c11">Main properties</span><span>, and be sure to create 3 backgrounds and name them accordingly. Place them inside</span> <span class="c11">assets/images/maps/map1/</span><span>calling them as</span> <span class="c11">map1_R.png</span><span>,</span> <span class="c11">map1_M</span><span>.png,</span> <span class="c11">map1_F.png</span><span>, where R is Rear, M is Medium and F is Front. You can use these 3 for the example if you want:</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 93.33px;">![](images/image19.png)</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 117.33px;">![](images/image26.png)</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 205.33px;">![](images/image25.png)</span>

<span class="c2"></span>

<span>Create</span> <span class="c11">map1.json</span><span>inside</span> <span class="c11">assets/map</span> <span class="c2">and copy the following structure:</span>

<span class="c2"></span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"interactables"</span><span class="c1 c8">: [],</span>

<span class="c1"> </span><span class="c0">"characters"</span><span class="c1 c8">: [],</span>

<span class="c1"> </span><span class="c0">"objects"</span><span class="c1 c8">: [],</span>

<span class="c1"> </span><span class="c0">"staticTexts"</span><span class="c1 c8">: [],</span>

<span class="c1"> </span><span class="c0">"bg_R_offset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"bg_M_offset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"bg_F_offset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"startingPoint"</span><span class="c1">: [</span><span class="c7">200</span><span class="c1">,</span> <span class="c23">200</span><span class="c1 c8">],</span>

<span class="c1"> </span><span class="c0">"startingMusic"</span><span class="c1">:</span> <span class="c3">"demo.mp3"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"walkableOffset"</span><span class="c1">:</span> <span class="c7">0</span><span class="c1">,</span>

<span class="c1"> </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"My fist map"</span>

<span class="c1 c8">}</span>

<span class="c2"></span>

<span>Prepare a music you like, copy it and name the file</span> <span class="c11">demo.mp3</span><span>, put it in</span> <span class="c11">assets/music</span><span class="c2">.</span>

<span class="c2"></span>

<span>We also need the main character as this is a map with the player in. Please go to the</span> <span class="c11">assets/images/ui/pgs</span><span>and add</span> <span class="c11">main.png</span><span>and</span> <span class="c11">mainFace.png</span><span class="c2">; you can always use these default images:</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 371.00px; height: 378.00px;">![](images/image23.png)</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 200.00px; height: 200.00px;">![](images/image22.png)</span>

<span class="c2"></span>

<span>Go to</span> <span class="c11">index.html</span> <span>and modify the command</span> <span class="c37">game.start</span><span>to</span> <span class="c24">game.start(1);</span> <span class="c8 c25 c21">in the script portion of the file (line 37).</span>

<span class="c8 c25 c21"></span>

<span class="c21">As you are debugging your first game it’s better for now to toggle</span> <span class="c21 c11">fullscreen</span><span class="c21">off at the beginning of the game to help you out with</span> <span class="c21 c11">x,y</span><span class="c21">coordinate management. Go to</span> <span class="c11 c21">settings.js</span><span class="c21">and turn the</span> <span class="c21 c11">fullscreen variable</span> <span class="c21">to</span> <span class="c21 c11">false</span> <span class="c21">if you want the</span> <span class="c21 c11">debug</span><span class="c21">to</span> <span class="c21 c11">true</span><span class="c8 c21 c25">.</span>

<span class="c8 c25 c21"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 411.50px; height: 121.34px;">![](images/image5.png)</span>

<span class="c8 c25 c21"></span>

<span class="c21">Go to your</span> <span class="c21 c11">terminal</span><span class="c21">and navigate to the</span> <span class="c21 c11">src folder</span><span class="c21">of the project then type this command to open a</span> <span class="c21 c11">Python web server on port 8080</span><span class="c8 c25 c21"> (be sure to have Python installed):</span>

<span class="c8 c25 c21"></span>

<span class="c24 c8">python3 -m http.server --cgi 8080</span>

<span class="c24 c8"></span>

<span>Now go to your browser of choice (preferred ones are still Chrome and Firefox though) and hit</span> <span class="c11">localhost:8080</span><span class="c2">, press enter and see if the map is showing. As you’ll see the map is quite messy but we can set it correctly.</span>

<span class="c2"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 300.00px;">![](images/image10.png)</span>

<span class="c2"></span>

<span class="c2">To correct the position of all elements simply change the Y offset of the backgrounds and the player like this:</span>

<span class="c2"></span>

<span class="c0">"bg_R_offset"</span><span class="c1">:</span> <span class="c7">-250</span><span class="c1 c8">,</span>

<span class="c0">"bg_M_offset"</span><span class="c1">:</span> <span class="c7">70</span><span class="c1 c8">,</span>

<span class="c0">"bg_F_offset"</span><span class="c1">:</span> <span class="c7">200</span><span class="c1 c8">,</span>

<span class="c0">"startingPoint"</span><span class="c1">: [</span><span class="c7">200</span><span class="c1">,</span> <span class="c7">350</span><span class="c1 c8">],</span>

<span class="c1 c8"></span>

<span>Basically we are requesting to shift the elements until we see them fitting the screen. Normally you’ll do this by taking references from a drawing software like Paint, Gimp or Photoshop opening a new file and making the dimension of the canvas like the dimension of the game when not in</span> <span class="c11">fullscreen</span><span>(the default value is</span> <span class="c11">1000x450</span><span>, but you can change these values from the</span> <span class="c11">style.css</span><span class="c2"> file). Another solution is simply hitting F5/Cmd+R on the browser and going the trial-and-error way. This is the result:</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 301.33px;">![](images/image4.png)</span>

<span class="c2"></span>

<span class="c2"></span>

<span class="c13 c8 c11">Add sprites to interact with</span>

<span>Much better! Now let’s add a static and a dynamic sprite on the map to interact with. Download and put this sprite in the</span> <span class="c11">assets/images/ui/objects</span> <span>folder, naming it</span> <span class="c11">money.png</span><span class="c2">:</span>

<span class="c2"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 27.00px; height: 24.00px;">![](images/image6.png)</span>

<span class="c2"></span>

<span>And these 2 in the</span> <span class="c11">pgs</span><span>folder, naming them</span> <span class="c11">eri.png</span><span>and</span> <span class="c11">eriFace.png</span><span class="c2">:</span>

<span class="c2"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 456.00px; height: 84.00px;">![](images/image2.png)</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 200.00px; height: 200.00px;">![](images/image13.png)</span>

<span class="c2"></span>

<span>Remember that every time you create an animated sprite you can always generate a face for the dialogs by creating a</span> <span class="c11">128x128</span><span class="c2"> portrait with the same name and the Face suffix.</span>

<span class="c2"></span>

<span>Let’s add these two elements in the map. Add this code to the</span> <span class="c11">object</span><span>array in</span> <span class="c11">map1.json</span><span class="c2">:</span>

<span class="c2"></span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"money"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">400</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7 c8">405</span>

<span class="c1 c8">}</span>

<span class="c1 c8"></span>

<span class="c37">Note that</span> <span class="c11 c37">money</span><span class="c37">is the same name as</span> <span class="c37 c11">money.png</span><span class="c13 c18">, this is fundamental to make the engine able to retrieve the correct sprite, remember?</span>

<span class="c18 c13"></span>

<span>Now for the</span> <span class="c11">character</span><span class="c2"> array add this one:</span>

<span class="c2"></span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"eri"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"sWidth"</span><span class="c1">:</span> <span class="c7">76</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"frames"</span><span class="c1">:</span> <span class="c7">6</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">890</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7 c8">353</span>

<span class="c1 c8">}</span>

<span class="c1 c8"></span>

<span class="c2">A couple of things to note here:</span>

<span class="c2"></span>

<span class="c0">"sWidth"</span><span class="c1">:</span> <span class="c7">76</span> <span class="c21 c27">here is used to describe the width of a</span> <span class="c21 c11 c27">single frame</span><span class="c21 c27">of</span> <span class="c21 c11 c27">eri.png</span><span class="c17 c8">, you can get this information from any paint tool.</span>

<span class="c17 c8"></span>

<span class="c0">"frames"</span><span class="c1">:</span> <span class="c7">6</span> <span class="c17 c8">Is the total number of frames in the image.</span>

<span class="c17 c8"></span>

<span class="c17 c8">The rest is similar to the object code. Let’s see the result.</span>

<span class="c17 c8"></span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 132.00px;">![](images/image20.png)</span>

<span class="c17 c8"></span>

<span class="c21 c27">The objects are on the scene, now we can make them interactive by adding 2 interactables, for example we can pick up the money with an</span> <span class="c21 c11 c27">object interactable</span><span class="c21 c27">and we can talk with the character with a</span> <span class="c21 c11 c27">dialog interactable</span><span class="c17 c8">. Let’s add them.</span>

<span class="c17 c8"></span>

#### <span class="c13 c8 c11">Add interactable to the scene</span>

<span>To add a simple object interactable copy this code in the</span> <span class="c11">interactable</span><span>array in the</span> <span class="c11">map1.json</span><span class="c2"> file.</span>

<span class="c2"></span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"object"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"description"</span><span class="c1">:</span> <span class="c3">"a little pile of money laying on the ground"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"money"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">400</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">405</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">27</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">24</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"Fiona"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"main"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"Money! Let’s take it!"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8"> ]</span>

<span class="c1 c8">}</span>

<span class="c1 c8"></span>

<span>In this case we can refer to the</span> <span class="c11">interactable section of this manual</span><span class="c2"> for more infor but a couple of notes:</span>

<span class="c2"></span>

<span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"money"</span><span class="c1"> </span><span class="c17 c8">this refers to the name of the image/object, is always the same.</span>

<span class="c17 c8"></span>

<span class="c0">"x"</span><span class="c1">:</span> <span class="c7">400</span><span class="c1 c8">,</span>

<span class="c0">"y"</span><span class="c1">:</span> <span class="c7">405</span><span class="c1 c8">,</span>

<span class="c0">"width"</span><span class="c1">:</span> <span class="c7">27</span><span class="c1 c8">,</span>

<span class="c0">"height"</span><span class="c1">:</span> <span class="c7">24</span><span class="c1 c8">,</span>

<span>These values are retrieved both from the object’s code (x and y) and by going to the image property for example using mouse dx button and check in</span> <span class="c11">properties (Windows)</span><span>or</span> <span class="c11">Get Info (MACOS)</span><span class="c2">. Look for the width and height of the image.</span>

<span class="c2"></span>

<span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"Fiona"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"main"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"Money! Let’s take it!"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8"> ]</span>

<span>If this array is not empty a simple pickup message can be created. The structure is described both in</span> <span class="c11">dialog interactable</span><span>and in</span> <span class="c11">object interactable</span><span class="c2"> itself, always in this manual.</span>

<span class="c2"></span>

<span>Let’s see if the object can be picked up now. Also if you have selected</span><span class="c11"> debug = true</span><span class="c2"> in the setting.js file, you’ll see a bounding box around the money sprite.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 270.13px; height: 141.71px;">![](images/image18.png)</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 383.94px; height: 229.50px;">![](images/image29.png)</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 316.90px; height: 323.50px;">![](images/image28.png)</span>

<span class="c2"></span>

<span>As you can see the bounding box is there, you can click on the image and a dialog will appear, the object disappears and now you have it in the inventory. Great! Creating and picking up objects is very important to unlock complex scenes with the</span> <span class="c11">combine interactable</span><span class="c2">.</span>

<span class="c2"></span>

<span class="c2">Now for the character:</span>

<span class="c2"></span>

<span class="c1 c8">{</span>

<span class="c1"> </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"dialog"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"linked"</span><span class="c1">:</span> <span class="c3">"eri"</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"x"</span><span class="c1">:</span> <span class="c7">890</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"y"</span><span class="c1">:</span> <span class="c7">353</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"width"</span><span class="c1">:</span> <span class="c7">76</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"height"</span><span class="c1">:</span> <span class="c7">80</span><span class="c1 c8">,</span>

<span class="c1"> </span><span class="c0">"messages"</span><span class="c1 c8">: [</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"Fiona"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"main"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"Good morning!"</span>

<span class="c3">   </span><span class="c1 c8">},</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"other"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"Eri Kasamoto"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"eri"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"Hello! how are you?"</span>

<span class="c3">   </span><span class="c1 c8">},</span>

<span class="c1 c8">   {</span>

<span class="c1">     </span><span class="c0">"type"</span><span class="c1">:</span> <span class="c3">"self"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"name"</span><span class="c1">:</span> <span class="c3">"Fiona"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"portrait"</span><span class="c1">:</span> <span class="c3">"main"</span><span class="c1 c8">,</span>

<span class="c1">     </span><span class="c0">"text"</span><span class="c1">:</span> <span class="c3 c8">"Fine thanks! See you around!"</span>

<span class="c3">   </span><span class="c1 c8">}</span>

<span class="c1 c8"> ]</span>

<span class="c1 c8">}</span>

<span class="c2"></span>

<span>The code is straightforward and must be pasted after the object interactable following JSON standard, the properties are similar and the messages part also, just a bit longer. Note that we use</span> <span class="c11">self/other</span> <span>to describe who is talking and</span> <span class="c11">main/<name></span><span class="c2"> to define which portrait we need to use.</span>

<span class="c2"></span>

<span class="c2">Here is the dialog in action. Note that if you click on the character, your main sprite will move towards the interactable and the engine will take care of bigger than canvas scenes, movement, collision, and activating the dialog.</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 268.76px; height: 158.50px;">![](images/image15.png)</span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 269.88px; height: 157.86px;">![](images/image7.png)</span>

<span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 265.79px; height: 161.86px;">![](images/image17.png)</span>

<span class="c2"></span>

<span>This of course is a simple procedure to add things to the map. If you image to iterate these processes on more than one map and by making clever use of all interactable you can create simple or complex games with ease. Please also refer to the demo included to have a glance of all types of interactables available to you.</span>

# <span class="c26 c8">Demo</span>

<span>To play the demo just download the provided source and play it on a local server. If you have python an easy way is to go to the</span><span class="c11"> src folder and type this command</span><span class="c2"> in the terminal (on MACOS and Linux/Ubuntu this can be done by default):</span>

<span class="c2"></span>

<span class="c24 c8">python3 -m http.server --cgi 8080</span>

<span class="c24 c8"></span>

# <span class="c26 c8">Helpful resources</span>

<span class="c29">[https://ezgif.com/gif-to-sprite](https://www.google.com/url?q=https://ezgif.com/gif-to-sprite&sa=D&ust=1610619882591000&usg=AOvVaw0cLeB7xRjfLYiPUL3lLPSL)</span><span class="c2"> to convert gif into sprite sheets compatible with the engine</span>

<span class="c29">[https://www.cursor.cc](https://www.google.com/url?q=https://www.cursor.cc&sa=D&ust=1610619882591000&usg=AOvVaw14k8oT5R4ww9pmW0gBmkDZ)</span><span> to convert images to cursors compatible with the game</span>

<span class="c29">[https://www.online-convert.com/](https://www.google.com/url?q=https://www.online-convert.com/result%23j%3Dae96c06c-9738-4806-8b07-bc151ca6e595&sa=D&ust=1610619882592000&usg=AOvVaw38cAB5jksDq0VQh9YOifXs)</span><span class="c2"> to convert ogg to wav or mp3 format</span>

<span class="c29">[https://opengameart.org](https://www.google.com/url?q=https://opengameart.org&sa=D&ust=1610619882592000&usg=AOvVaw0vQ0jOHt89fRYXW9mCa66K)</span><span class="c2"> to get many valuable assets for free</span>

<span class="c29">[https://www.spriters-resource.com/](https://www.google.com/url?q=https://www.spriters-resource.com/&sa=D&ust=1610619882593000&usg=AOvVaw2_bp9zYYUeMI8On4WXuggk)</span><span> to get tons of RIPS, but beware that on these copyright may still exists</span>