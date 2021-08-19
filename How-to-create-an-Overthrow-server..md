Welcome to the Overthrow wiki!

I have not had the time to write a full guide, but here's a short version.

1. Install this https://github.com/Foxlider/FASTER

2. Force the below mission difficulty
```
class Missions
{
    class OverthrowMpTanoa{    //both this line and template below must match the mission name
        template = "OverthrowMpTanoa.Tanoa";    
        class Params {        //Mission Paramaters can be set here, to be used when the mission loads
            ace_medical_level = 1; //1 = Basic, 2 = Advanced
                        ace_medical_blood_enabledFor = 0; //0 = None, 1 = Players only, 2 = All
                        ot_start_autoload = 0; //0 = Don't autoload, 1 = Autoload (will start new if theres no save)
                        ot_start_difficulty = 0; //0 = Easy, 1 = Normal, 2 = Hard (Only when autoload = 1)
                        ot_start_fasttravel = 0; //0 = Free, 1 = Costs, 2 = Disabled (Only when autoload = 1)
                        ot_start_fasttravelrules= 1; //0 = Open, 1 = No Weapons, 2 = No Weapons or Offensive Vehicles (Only when autoload = 1)
                        ot_showplayermarkers = 1; //0 = Don't show player markers on HUD, 1 = show
                        ot_showenemygroup = 1;  //0 = Don't show enemy groups on map, 1 = show
        };
    };
};
forcedDifficulty = "Custom";//Forces the custom Difficulty in Profile.Arma3Profile
```


`forcedDifficulty = "Custom";//Forces the custom Difficulty in Profile.Arma3Profile`

3. Change Ace options in game while (#login) logged in as Admin to enable best basic ace medical.

4. Game may need a (#restart) to launch and you can start new game and it will force it to your difficulty.