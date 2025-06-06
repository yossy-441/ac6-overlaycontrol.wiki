**Preparation**
1. Install Git (https://git-scm.com/)
2. Install Python (https://www.python.org/downloads/) Version 3.13.3+ is recommended. 

   Check the Check Box to "Add Python X.X to PATH".

 ![win_installer](https://github.com/user-attachments/assets/255ea967-1833-4fee-9c8b-d46aa3994881)


***

**Installation**
1. Download or clone the repository to your local drive.

    `cd <path to your working directory>`

    `git clone https://github.com/yossy-441/ac6-overlaycontrol.git`

2. Open the cloned directory and run the following python script to install dependent python packages. 

    `cd ac6-overlaycontrol`

    `python install_packages.py`

***


**Setup OBS scene**
1. Run main application by running the following script.

    `python main.py`

    ![app_window](https://github.com/user-attachments/assets/a3292c80-a494-4a2f-a1b3-48e619c823a2)


2. Click "Generate OBS Config" button on the application window. This creates a new OBS config file "my_obs_config.json".

    ![image](https://github.com/user-attachments/assets/a7a1a714-5320-46f0-adc0-cc2cb29f2b21)

3. Open OBS and import the generated config from "Scene Collection" > "Import".

![image](https://github.com/user-attachments/assets/5a812fb2-aa8b-4423-812f-73aa5f19a6b8)

4. On OBS screen, select imported config by "Scene Collection" > "Yossy Tournament v01". 

***

**Control OBS Overlay**
1. Go back to the main application. If it closed, rerun the following script. 

    `python main.py`

     ![app_window](https://github.com/user-attachments/assets/a3292c80-a494-4a2f-a1b3-48e619c823a2)

2. Click "Start" button to open the main control screen on your web browser. 
   * "Reload Config" Button: Reload player entry config & map pool from "main/entries.csv" and "main/map" folder.
   * "Suggest Match" Button: Automatically select Player 1 and Player 2 based on the matchup history from "main/matchlog.txt".
   * "Player 1" Selection: Select Player 1 (left side on the screen)
   * "Player 1 Name" Form: Player 1 Name input. Player 1 Selection value fills this form by default. 
   * "Player 2" Selection: Select Player 2 (right side on the screen)
   * "Player 2 Name" Form: Player 2 Name input. Player 2 Selection value fills this form by default. 
   * "Round" Selection: Select Round information.
   * "Best Of" Selection: Select from BO1 (Best Of 1), BO3 and BO5.
   * "Reset Score" Button: Reset Player 1 Score and Player 2 Score to 0.
   * "Player 1 Score" Number Input: Set Player 1 Score (# of games Player 1 won for the match)
   * "Player 2 Score" Number Input: Set Player 2 Score (# of games Player 2 won for the match)
   * "Random Selection" Button: Randomly select map(s) from the map pool.
   * "Update OBS View" Button: Update OBS overlays based on the current setting.
   * "Log Match" Button: Add current match information to the match log file "main/matchlog.txt"
   * "Load Match Log" Button: Load match log from the match log file "main/matchlog.txt".
   * "Reset Match Log" Button" Reset match log information in the match log file "main/matchlog.txt" and create a backup file to keep the previous log. 
   * "Parse Live Comments File": Currently not supported. 
   * "Match Log Table" Toggle: Show a matchup table based on the match log file "main/matchlog.txt".

![image](https://github.com/user-attachments/assets/ef2adfa0-a8f6-45a0-90b8-2fb68e0b5b23)

***


**Edit Player Entry**
1. Open "main/entries.csv" and edit player entry information. Only players with Check-In value "1" will be loaded. 

    ![entries](https://github.com/user-attachments/assets/bc2d9ed1-657f-489b-af40-31f0b832e07b)

2. Go to the main control screen on your browser and click "Reload Config" Button to load the updated player entry information. 

***


**Update AC images**
1. Name AC image files as the "Player Entry#" and place them in "main/AC" folder.
    Example: "01.png" for Player with Entry# "1", "02.png" for Player with Entry# "2", etc. 


***

**Update Map Pool**
1. Update map image files in the "main/maps" folder. To add more maps, all map image files can be found in "resources/allmaps" folder. 


***

**OBS Scenes**

   * Game (HotKey: Alt+G): Shows Game Screen with only Clock overlay
   * CardView (HotKey: Alt+M): Shows matchup information such as player names, AC images, player's comments and selected maps
   * Match (HotKey: Alt+M): Shows Game Screen with overlays to display player names, match info, AP gage and ACS gage
   * Browser (HotKey: Alt+B): Shows browser

Example of "CardView" Scene

![cardview](https://github.com/user-attachments/assets/f6e19c8f-4f07-4f1f-9cb3-afe7945b9c63)

Example of "Match" Scene

![matchview](https://github.com/user-attachments/assets/5cde2337-d5c9-4a7a-94b1-02e56212d719)
