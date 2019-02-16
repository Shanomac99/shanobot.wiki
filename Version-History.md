### Versioning 

r.m.n.a

r - Release Update

m - Major Update

n - Minor Update

a - Alpha Build/Small bug fix

### [0.0.0.15](https://github.com/Shanomac99/shanobot/commit/9f213b481face2228c1daa55a10e392c5b3a8b28)
**_02/16/19_**
- Added Multi-Guild Compatability (WIP)
     - App.js
          - Added grab guild object from guild spreadsheet
          - Added check for blocked channels (supports many channels)
     - Index.js Added guildcatch and channelblock
     - ChannelBlock.js Checks if message is in a blocked channel
     - GuildCatch.js grabs info (see file) from spreadsheet
- App.js Fixed a bug with admin check
- Help.js Added =ecogiver

### [0.0.0.14](https://github.com/Shanomac99/shanobot/commit/ce8c77a141bd170b3666704d6932b28464825e0c)
**_02/14/19_**
- Added index.js
- Reworked App.js
  - Reduces require calls and complication by moving to another file,
  - Makes naming convention easier

### [0.0.0.13](https://github.com/Shanomac99/shanobot/commit/54f386ea8df92a11abb876b994f810e18e8829ca)
**_07/02/18_**
- Added =gamble
- App.js
     - Added gamble
- Help.js
     - Added stats, statsof, gamble
- Added gamble.js
     - Added to allow users to gamble money

### [0.0.0.12](https://github.com/Shanomac99/shanobot/commit/f92e085c49f9fec55e368e995411980f740d36bf)
**_06/29/18_**
- Added =stats and =statsof
- App.js
     - Added stats and statsof
- Config.json
     - Changed some wording to make the text more 
- Give.js
     - Fixed error that wouldnt detect bot mentions correctly
- Added Stats.js
     - Added to show win/losses for future gambling
- Sscheck.js
     - Added error logging and another condition to add row
### [0.0.0.11](https://github.com/Shanomac99/shanobot/commit/c9d6e03c203151ffa40865d95abf67d907aef39e)
**_06/28/18_**
- Ecogive added
- App.js
     - Added =ecogive
- Give.js
     - Added =ecogive

### [0.0.0.10](https://github.com/Shanomac99/shanobot/commit/e11024cdd27b0518bd37307bd5962e482df82af9)
**_06/27/18_**
- Updated README.md to wiki landing page

### [0.0.0.9](https://github.com/Shanomac99/shanobot/commit/ff70b58e3223aa7d72410adb4c4b8c814ad76ad7)
**_06/27/18_**
- Give Added
- App.js
      - Added give
- Config.json
      - Added 2 entries related to give command
- Help.js
      - Added =baltop and =give
- bal.js
      - Removed unessary code
- Added give.js
      - Added to allow users to give money to eachother

### [0.0.0.8](https://github.com/Shanomac99/shanobot/commit/f40ab9e667035d3329e8e4d96799c0c910ede5dd)
**_06/26/18_**
- Top Bal Added
- App.js
     - Added Top bal and alias
- Added topbal.js
      - Added to show top 10 players and their balance
- memberchange.js
     - Fixed a file miscall

### [0.0.0.7](https://github.com/Shanomac99/shanobot/commit/48752861ac5e4cca9a4d2accf93462d94f84df28)
**_06/19/18_**
- Added bal
- Added balof
- Added currency gain for talking
- App.js
     - Added currency gain for talking
     - Added bal command
- Config.js
     - Added message for failure to mention a member
- Help.js
     - Added =bal
     - Added =balof
- Added bal.js
     - Added to check balance of the user and others
- Added ssaccess.js
     - Added to access the currency spreadsheet
- Added sscheck.js
     - Added to make sure the data is correct, and to fix it if its not
- Added talk.js
     - Added to take in the message and add money if needed

### [Version 0.0.0.6](https://github.com/Shanomac99/shanobot/commit/ade346991b8ea8fd0cd28d1161926bace238b9c9)
**_06/19/18_**

- Added Purge
- .gitignore
     - Added file (node)
- App.js
     - Added purge command
     - Added admincommands
- Config.json
     - Added new id
     - Added new "messages" to allow easy customization of messages
- Help.js
     - Added =info and =changelog
     - Added "admincommands"
- Added Admincommands.js
     - Added to organize admin commands
     - Added purge
- Added Admincheck.js
     - Added to check for bot perms (admin)
- Added Numcheck.js
     - Added to check numbers for certain criteria
          - Higher levels have higher criteria

### [Version 0.0.0.5](https://github.com/Shanomac99/shanobot/commit/e8799992c4ee08bc8bf5eea8a55fa811c779cce2)
**_06/19/18_**
- Critical Log Bug Fix

### [Version 0.0.0.4](https://github.com/Shanomac99/shanobot/commit/107f87892922b2351677e92e39cf5a2a4a9dcede) 
**_06/16/18_**
- Added "commands" folder
	- Added infocommands.js
		- Added "changelog" to link to the github wiki
		- Added "info" to give bot info
- App.js
     - Added "changelog" command
     - Added "info" command
- Added new Todo

### [Version 0.0.0.3](https://github.com/Shanomac99/shanobot/commit/91259e763f5873f5a267a30c051b600df0865ac4)
**_06/15/18_**
- App.js
     - Added "| Crippled" to signal the bot is not a full capacity
- Help.js
     - Added "Commands" to give link to github wiki
     - Removed debugging
- Memberchange.js
    - Fixed const calling

### [Version 0.0.0.2](https://github.com/Shanomac99/shanobot/commit/b675b9fd8c7519594936d1d5b168b4467f6fa869)
**_06/04/18_**
- App.js
     - Added message filtering and var setup
     - Added help command to command grab
- Added help.js to introduce help command 
- Added embed.js to give a layout for all bot embeds (Makes them uniform and easily modifiable)
- Modified log.js to prevent var conflicts with app.js

### [Version 0.0.0.1](https://github.com/Shanomac99/shanobot/commit/e87a286ba4ca2e7b5d8d942bb02741405bf1df36)
**_06/01/18_**
- Added .gitignore to ignore auth files and node API's
- Added app.js to allow the program to launch and obtain messages from the discord API
- Added config.js to allow easy change of specific settings
- Removed test.txt as it was no longer needed
- Added todo to track items in current code that need fixing/updating/adding
- Added memberchange.js to send a message to a given chat saying that a member has joined/left
- Added attachcheck.js to check for attachments and embeds in discord messages
- Added log.js to reference other files and act as a central code block
- Added ssaccess.js to add rows to a log spreadsheet
- Added sscheck.js to check if a Worksheet in a spreadsheet exists, and if it didn't create one for that channel
- Added sslengthcheck.js to check if a Worksheet has surpasses 2000 rows, and to decommission said sheet