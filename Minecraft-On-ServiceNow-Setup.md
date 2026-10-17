## ServiceNow Setup
1. As an admin, navigate to **Update Sets -> Retrieved Update Sets**  
2. Select the Related Link **Import Update Set from XML**  
![image](https://user-images.githubusercontent.com/4681995/183294606-60fb1907-c3b1-4d08-802c-9600cb193b77.png)
3. Select the **ServiceNow\\MCOnSnow_UpdateSet.xml** file and click Upload  
![image](https://user-images.githubusercontent.com/4681995/183294513-a53bd927-c903-450f-9e09-08a70fa58b12.png)
4. Click on the newly created Update Set **MinecraftOnSnow**  
5. Click on Preview Update Set  
![image](https://user-images.githubusercontent.com/4681995/183294698-22aa451c-3cc6-414c-be2d-b78021b34282.png)
6. Correct any Update Set errors if there are any  
7. Click on Commit Update Set  
![image](https://user-images.githubusercontent.com/4681995/183296716-974a8550-9d7f-4271-91f2-91a78e6dc708.png)
8. Create a user for the integration account - this user account needs a password and the role **x_176932_minecra_0.integrationUser**  
![image](https://user-images.githubusercontent.com/4681995/183297603-6e49f12e-76f0-4b33-b908-52c127d3c8c6.png)
9. (Optional) The Minecraft Items table is used for catalog requests, I have a few sample items you can import in the XML file  **SerivceNow\\x_176932_minecra_0_minecraft_item.xml**  
You can do this by navigating to the XML Import at https://YOURINSTANCE.service-now.com/now/nav/ui/classic/params/target/upload.do%3Fsysparm_referring_url%3Dx_176932_minecra_0_minecraft_item_list.do%26sysparm_target%3Dx_176932_minecra_0_minecraft_item  
![image](https://user-images.githubusercontent.com/4681995/183297726-c5457541-a241-47ce-967e-21a2cfdc2a80.png)
10. (Optional) Add the "Minecraft" channel to incidents. This is used to categorize the incidents created by the integration.
You can do this by navigating to any XML Import and uploading the "sys_choice_incident-Minecraft.xml" file

## Minecraft Server Setup
- Obtaining Spigot Server Jar
    - The server will need to have Java 25+, You can use OpenJDK if you prefer. You will need to setup proper environmental variables.
    - Download Spigot BuildTools (https://hub.spigotmc.org/jenkins/job/BuildTools/) Using the latest stable build should be fine, this has been tested with BuildTools 201 for Minecraft 26.3
    - Following instructions at https://www.spigotmc.org/wiki/spigot-installation/ setup the Spigot server as normal.
    - Copy the final **spigot-1.XX.X.jar** file generated from the previous step to the **Server\\** folder. We no longer need the other files created with the BuildTools
![image](https://github.com/rchiarelly/mconsnow/assets/4681995/9aa04970-7e89-4b94-bbda-0f6e0d580041)

- Building Server Directory
    - After acquiring the spigot jar file and moving it to the **Server\\** folder. If you used a version different than 1.18.2 you will need to edit the **Server\runserver.bat** file to reference your version of the spigot jar.
- Generating and Editing Config Files
    - Run the server by executing the runserver.bat file, it will load for a few seconds then likely close. We now need to accept the eula from Microsoft.    
    - Open the auto generated **Server\eula.txt** and accept the eula after reviewing the terms
![image](https://github.com/rchiarelly/mconsnow/assets/4681995/262ef484-fc40-496f-a6ca-4cba9648294a)
    - Run the server again and let it load fully, this will generate the configuration files for the MCOnSNOW Plugin
    - Once it is fully loaded stop the server (execute the **'stop'** command in the server console)
    - In the **Server\plugins\MCOnSNOW** directory there will be a **config.yml** file, you will need to update the instance and username/password used for the Minecraft API account
![image](https://github.com/rchiarelly/mconsnow/assets/4681995/19c43cfc-3d0b-4ed7-9d04-76f354283b7a)
    - Restart the server and after it comes online you should see debug messages of the REST heartbeat checking the ServiceNow instance for queued commands
![image](https://github.com/rchiarelly/mconsnow/assets/4681995/5f872822-1bd0-43ac-bfee-ec12ea4042a8)



## Notes
The way the integration works is the Minecraft server heartbeats to ServiceNow on a regular interval. To disable heartbeating to ServiceNow for picking up catalog requests set the configuration option commandHeartbeatSeconds to 0. This will not disable the integration that writes incidents and CMDB data back to ServiceNow
