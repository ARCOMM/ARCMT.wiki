## Getting Started
The first step to creating your mission is to download the ARCMF. I recommend you download it every time you make a mission just to make sure you have the latest version. If you're comfortable using Git then by all means use Git. You can download ARCMF by going to https://github.com/ARCOMM/ARCMF and clicking `Download Zip`.

Extract the Zip file somewhere and inside the folder you should see a folder called `ARCMF-master`. Inside that there's the mission folder. Copy the folder `ARCMF.VR` to your Arma 3 Mission directory, for me it's `C:\Users\James\Documents\Arma 3 - Other Profiles\Kingsley\Missions`

![Mission Folder](http://i.imgur.com/LXtZCqA.png)

Now load up Arma 3 Sync and go to the `Launcher Options` tab. Make sure `Show Script Errors` is checked. This will help you debug your mission as it will highlight any errors in your scripts. I recommend un-checking this option when not mission making however.

Once in-game, load up the editor, pick your desired map and then continue to the `Mission Details` stage.

***

## Mission Details
This stage is where you'll setup your mission name, briefing, general outline of the mission and sort out some files. First off you need to rename the folder you copied in step 1. Currently it's called `ARCMF.VR`. You need to rename it following the naming structure we have. So for this example I am creating a mission called `The Lost Patrol` and it's a COOP (vs AI). The name would be this: `ARC_COOP_TheLostPatrol_K.Utes`. Notice the underscores - these are very important; you don't want to have any %20's in there. Also notice the `.Utes` there. This is where you'll define which map your mission is on. If you're unsure on what the map is called, you can simply load the map in the editor and save a blank mission and then see what folder it created.

Now go inside the mission folder and open up the `description.ext` in [Notepad++](https://notepad-plus-plus.org/). At the top of the file you'll see `onLoadName`, `onLoadMission` and `author`. This is what is displayed in-game when loading the mission. So for my example I will do the following:
```cfg
onLoadName = "The Lost Patrol";
onLoadMission = "A lost fireteam make their way back to base.";
author = "Kingsley";
```

Now open up the mission in the editor. Click on the weather icon (at the top, it has a sun behind a cloud). You'll see the mission name and description. This is what's shown in the mission selection screen for the admin so you'll want to make this the same as the folder name eg. `ARC_COOP_TheLostPatrol_K` (you don't need to include the map). Also add in the same description as in the `description.ext` file. In this window you can also setup the mission time and weather settings. If you're making a night mission, make sure you have your gamma setup correctly so that you don't accidentally make the mission too dark (unless that's what you want).

Once you're done with those options, click `Ok` and then save the mission (floppy disk icon).

***

## Staging the Environment
In this stage you'll setup the environment of the mission. This is one of the best ways to make a dramatic mission or to convey a certain feeling in the player. Here I'll show you how to setup some subtle fog and also how to make the weather/time perfect.

For my mission example I want there to be a sun rise with some low fog around the ankles.

***

## Creating the Loadouts

***

## Configuring the radios

***

## Adding the AI

***

## Final Testing

***

## Submission