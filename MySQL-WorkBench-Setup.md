This guide is based on:  
- MySQL 5.7.28
- MySQL Workbench 8.0 CE 
- WAMP 3.2

## Check requirements for WAMP & use MySQL in WAMP:
1. Download the [tool](https://wampserver.aviatechno.net/files/tools/check_vcredist.exe) for checking if you have all the versions of **Microsoft Visual C++ Redistributable** installed
    - If not, go to [this page](https://wampserver.aviatechno.net/?lang=en&prerequis=afficher) to find the permalinks for them.
2. After installing all the required *vcredist*, download and install **WAMP**, and run for the first time.
3. After **WAMP** is installed and running, right-click on it in the task bar, and mouse-over **Wamp Settings**  
![image](https://user-images.githubusercontent.com/25145447/188288360-f74d6485-a0fc-4379-b866-c7dbb94c4b0f.png)  
4. Uncheck **Allow MariaDB**
5. Right-click on it in the task bar, and mouse-over **Tools** (optional)  
![image](https://user-images.githubusercontent.com/25145447/188288325-229b6eb1-2e22-4ebb-8963-3e2fd14019a2.png)  
6. Mouse-over **Delete unused versions** and select **Delete mariadb** (optional)  
![image](https://user-images.githubusercontent.com/25145447/188288403-db9da53a-593d-45db-8eb4-d7bba504fa6b.png)


## Setting up the database with MySQL Workbench & WAMP:
1. Install all the above mentioned software, and make sure **WAMP** is running (icon is green the the tray)  
![](https://i.imgur.com/jn53oly.png)
2. Turn off strict mode for **MySQL Workbench**  
    - See how [here](https://github.com/Bratah123/ElectronMS/wiki/MySQL-Strict-Mode)
3. Open **MySQL Workbench**, and add a new connection  
![](https://i.imgur.com/A2CaKul.png)
4. Give a connection a name you like  
![](https://i.imgur.com/mYKLc9K.png)
    - You may or may not need to set SSL option to 'No"  
![](https://i.imgur.com/nswn8SJ.png)
5. In the ribbon on top, select the option to run a SQL script  
![](https://i.imgur.com/KZOzG0U.png)  
6. Run *AzureSQLWithData*  
![](https://i.imgur.com/1t7Rxmg.png)  
Note: You may also use the [ElectronMS script](https://github.com/Bratah123/ElectronMS/blob/main/ElectronDB.sql) to start with a clean slate.  

You may now turn strict mode back on, if you'd like.