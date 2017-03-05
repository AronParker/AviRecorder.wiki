# How to use AviRecorder!

First, launch the program, then you should see this:

![](https://github.com/AronParker/AviRecorder/blob/master/images/main.png)

## Game settings

Then proceed to press "Change" on the right side of "game settings". Then you should get to this:

![](https://github.com/AronParker/AviRecorder/blob/master/images/game-settings.png)

select Team fortress 2 or Counter-Strike Global offensive. After you have chosen what game you want to record you can do launch options for the game, for an example -novid (removes the intro in both games) -Console (Starts the game with the developer console) -windowed (puts the game in windowed and not fullscreen) -noborder (removes the borders around the window) -w 1920 -h 1080 (makes the game 1080p, w stands for with and h stands for height) -dxlevel 98 (chooses what DirectX level to use).

After that you can choose Custom options from your custom folder (in csgo folders or tf2 folders), then you should add the following commands:
* For tf2: engine_no_focus_sleep 0; r_cleardecals; snd_soundmixer Default_Mix; demo_resume; gameui_hide
* For cs-go: engine_no_focus_sleep 0; cl_draw_only_deathnotices 1; r_cleardecals; demo_resume; gameui_hide
* I recomend doing separate users for both games.

After that, you can add commands to be run after you stop recording, for an example quit (quits the game).

### Configure recording settings

Now you are done with the Game settings, proceed to press okay and then press the second "change" button under the last one. Then you should see this:

![](https://github.com/AronParker/AviRecorder/blob/master/images/recording-settings.png)

Now choose where you store all the tga files by pressing the "browse" button to the right of the text area to the right of "TGA folder:". After you have chosen your tga directory find a suitable place in your folders to save the AVI files that the program will generate from the tga files.

When you are doing with the directories you can choose what video codec to use (if you don't have any special ones leave it at default, but we recommend lagariath's lossless codec)

When you are done with choosing codecs you can choose what framerate you want to record with, you can also choose 
[Frame blending](http://help.adobe.com/en_US/AfterEffects/9.0/WS3878526689cb91655866c1103906c6dea-7d43a.html)

Now you are ready to use the program, press the "OK" button and then press "start recording" to make the program process all the tga files you have generated. If you want to generate tga files when in game press f9 (when launched with AviRecorder)

#### To use with [Lawena Recording Tool](http://lawena.github.io/)

First, you need to go to "Recording Settings". 
should look like this: ![](https://github.com/AronParker/AviRecorder/blob/master/images/recording-settings.png)
Then go navigate the tga folder to the exact same folder that Lawena will write to. Then press the "ok" button and then uncheck the "Start game and create recording configs" button and start the program, then start lawena and let the program do it's magic and then you should have AVI files from the Lawena recordings!

