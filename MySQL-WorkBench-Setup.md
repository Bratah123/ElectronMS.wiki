This guide is based on:  
- MySQL 5.7.28
- MySQL Workbench 8.0 CE 
- WAMP 3.2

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