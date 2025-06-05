**Preparation**
1. Install Git (https://git-scm.com/)
2. Install Python (https://www.python.org/downloads/) Version 3.13.3+ is recommended. 

***

**Installation**
1. Download or clone the repository to your local drive.

    `git clone https://github.com/yossy-441/ac6-overlaycontrol.git`

2. Open the cloned directory and run the following python script to install dependent python packages. 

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
   * "Reload Config" Button: 
   * "Suggest Match" Button: 
   * "Player 1" Selection:
   * "Player 1 Name" Form: 
   * "Player 2" Selection:
   * "Player 2 Name" Form: 
   * "Round" Selection: 
   * "Best Of" Selection: 

![image](https://github.com/user-attachments/assets/ef2adfa0-a8f6-45a0-90b8-2fb68e0b5b23)
