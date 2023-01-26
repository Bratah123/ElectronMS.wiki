# Table of Contents:
**Catergory** | **Question**
:--- | :---
**General** | [Can I re-post the source code elsewhere without credit?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-can-i-re-post-the-source-code-elsewhere-without-credit)
| | [What's the difference between this and AzureMS v354.5?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-whats-the-difference-between-this-and-azurems-v3545)
| | [What's the difference between this and AzureV316?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-whats-the-difference-between-this-and-azurev316)
**Software Tools** | [Which Java JDK version should I use?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-which-java-jdk-version-should-i-use)
| | [Do I need to set the encoding?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-do-i-need-to-set-the-encoding)
| | [Can I use Netbeans instead of IntelliJ for IDE?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-can-i-use-netbeans-instead-of-intellij-for-ide)
| | [What's the difference between HeidiSQL and MySql Workbench? Which one should I use?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-whats-the-difference-between-heidisql-and-mysql-workbench-which-one-should-i-use)
**Set-up** | [Which SQL script should I use?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-which-sql-script-should-i-use)
| | [Where can I download a test client (with localhost) to use for testing?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-where-can-i-download-a-test-client-with-localhost-to-use-for-testing)
| | [Can I turn off the GUI Admin Tool?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-can-i-turn-off-the-gui-admin-tool)
**Testing** | [How do I run the test client?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-how-do-i-run-the-test-client)
| | [Are there any stock accounts provided?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-are-there-any-stock-accounts-provided)
| | [How do I add new accounts?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-how-do-i-add-new-accounts)
| | [Why do I get a pop-up telling me "This client can be executed only in Korean code-page", when I try to run the client?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-why-do-i-get-a-pop-up-telling-me-this-client-can-be-executed-only-in-korean-code-page-when-i-try-to-run-the-client)
**Miscellaneous** | [Are there open source projects for Azure-based Discord Bots as well?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-are-there-open-source-projects-for-azure-based-discord-bots-as-well)
| | [How can I allow other people to connect to the server, if I use this source?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-how-can-i-allow-other-people-to-connect-to-the-server-if-i-use-this-source)
| | [How can I add translations for players?](https://github.com/Bratah123/ElectronMS/wiki/FAQ#q-how-can-i-add-translations-for-players)


# Questions:

### Q: Can I re-post the source code elsewhere without credit?
**A:** No. Open source does not mean that it's in the public domain. We would appreciate if you could keep any forks as public repositories on GitHub. If you *must* VCS it elsewhere, then kindly credit the authors and maintainers.  
#### This is a reminder that reposting without credits, and/or claiming credit for this repository is intellectual property theft. You would be **STEALING**.

---
### Q: What's the difference between this and AzureMS v360?
**A:** This is an open source project maintained by Team SPIRIT for a community-driven development of a KMS v316-based server.  
The v360 version is an unaffiliated project, that is in closed-source development by **SoulGirlJP** (now known as **SoulyWK**).

---
### Q: What's the difference between this and [AzureV316](https://github.com/SoulGirlJP/AzureV316)?
**A:** The AzureV316 repository is based on an early build of AzureMS v316, which precedes many fixes and feature updates. This repository is based on a later build of AzureMS v316, and should be closer to the AzureMS v316 experience that most players remember or see on YouTube.

---
### Q: Which Java JDK version should I use?
**A:** Java 8. 

---
### Q: Do I need to set the encoding?
**A:** Yes! Azure v316 uses **Windows-949** (CP949) instead of Unicode or EUC-KR.  
*Note: CP949 does not support alphabetical sorting*

---
### Q: Can I use Netbeans instead of IntelliJ for IDE?
**A:** Yes - set the encoding to extended unix code `eucKR` (also stylised as `EUC-KR`) and you should be good to go.  
There some differences, but it would work for the most part.

---
### Q: What's the difference between HeidiSQL and MySql Workbench? Which one should I use?
**A:** It is entirely up to personal preference.  
There aren't many notable differences aside from the fact that you need to use WAMP/XAMP if you're going for the MySQL route, since MySQL Workbench doesn't host the DB, unlike HeidiSQL. The usage of either is split for the AzureMS staff of the time as well: for instance, [Dipi](https://github.com/Lior-Dahapour) preferring Heidi and [KOOKIIE](https://github.com/KOOKIIEStudios)/[Brandon](https://github.com/Bratah123)/[Desc](https://github.com/Descended) preferring MySQL.

---
### Q: Which SQL script should I use?
**A:** If you're a beginner, please use the [AzureSQLWithData.sql](https://github.com/SoulGirlJP/AzureV316/blob/master/sql/AzureSQLWithData.sql) script from the AzureV316 repository.  
More advanced users may simply use the [ElectronDB.sql](https://github.com/Bratah123/ElectronMS/blob/main/ElectronDB.sql) script from this repository to start the server with a clean slate. Do note that you will need to manually set the *Maple Admin* NPC (ID: `9062000`) in the spawn map (ID: `410000001`) for new characters, using the `spawn` table in the database if you choose to do so. Alternatively, make use of the `spawn` table insertions in [AzureSQLWithData.sql](https://github.com/SoulGirlJP/AzureV316/blob/master/sql/AzureSQLWithData.sql) script from the AzureV316 repository to grab all of Azure's default NPCs.

---
### Q: Can I turn off the GUI Admin Tool?
**A:** There is a flag in `src/constants/ServerConstants` (`ENABLE_ADMIN_TOOL`) that can be set to false.  
This will speed up compile and start up time, but has not been extensively tested. It's a crude circumvention by means of wrapping every reference in an if-else check.

---
### Q: Where can I download a test client (with localhost) to use for testing?
**A:** **SoulGirlJP**'s [AzureV316 client](https://drive.google.com/file/d/1ThHrFUrFfJnTdxKwE_2IRY866ijzt8gy/view?usp=sharing) will work for this.  
More advanced users may choose to use their own clean KMS v316 client, alongside [ElectronClient](https://github.com/Bratah123/ElectronClient). 
See the [announcement in the ElectronMS Discord](https://discord.com/channels/793738824547041296/793738943207833640/890471314542952458) for more details.
  
---
### Q: How do I run the test client?
**A:** If you're using **SoulGirlJP**'s AzureV316 client, run **TAIGA_redirector** and it should launch the client for you!
  
---
### Q: Are there any stock accounts provided?
**A:** If you set up the database using `AzureSQLWithData.sql` (as instructed earlier), there should be a stock account provided:  
![](https://i.imgur.com/tvpbNyX.png)  
Otherwise, no, you would have to set up your own admin accounts.

---
### Q: How do I add new accounts?
**A:** There are 2 main ways: 1) via SQL 2) Turn on auto-register (should already be on by default)  
  - Note: SQL route is only for those who know what they're doing - as such, detailed instructions have been omitted.  
  - To turn on auto-register, go to the constants file: `src/constants/ServerConstants.java`, then set `AUTO_REGISTER = true;`
  
---
### Q: Why do I get a pop-up telling me "This client can be executed only in Korean code-page", when I try to run the client?
**A:** Due to encoding issues, KMS clients require the system locale to be in Korean. See [here](https://docs.google.com/document/d/1dhwUnTOISAigCTkdrVaUUjHN-Q-rnec1wdjrJUQRn_U/edit?usp=sharing) for instructions. Do not worry, as your system and input languages will remain unchanged.

---
### Q: Are there open source projects for Azure-based Discord Bots as well?
**A:** As a matter of fact, yes!  
[KOOKIIE](https://github.com/KOOKIIEStudios) has made a (Python) API library, [Lazuli](https://github.com/TEAM-SPIRIT-Productions/Lazuli), for querying AzureV316-based databases.  
[Brandon](https://github.com/Bratah123) has made a plug-and-play (Python) bot, [Lapis](https://github.com/TEAM-SPIRIT-Productions/Lapis), that is based on Lazuli. You can check it out for a Discord bot that is very easy to set-up and use.

---
### Q: How can I allow other people to connect to the server, if I use this source?
**A:** This open source project is mainly focused on server development; custom launcher and re-directors are beyond the scope of this project. 
That said though, [ElectronClient](https://github.com/Bratah123/ElectronClient) is nonetheless available as an option. 
See the [announcement in the ElectronMS Discord](https://discord.com/channels/793738824547041296/793738943207833640/890471314542952458) for more details.

---
### Q: How can I add translations for players?
**A:** This open source project is mainly focused on server development. NPC dialogue (and most other server-sided text) should already be in English. English locale for the client side would probably require WZ and/or client edits, and are beyond the scope of this project.

There was supposed to be a [fork](https://github.com/ARealDuck/ElectronMS-Ducks-Azure-Resto-Project) focused on translating everything to English. However, the owner of that fork seems to have gotten busy with other projects instead and it hasn't been updated in a long time.

---
## AOB:
Kindly forward any unanswered queries to the [issues](https://github.com/Bratah123/ElectronMS/issues) page.  
If you'd like to chat with the developers, you may find us in the [ElectronMS Discord](https://discord.gg/FJ5aed3Rde)

#### Parallels with AzureV316 Wiki:
*Both wikis were written by the same person: [KOOKIIE](https://github.com/KOOKIIEStudios)*  
*That's why they're similar.*