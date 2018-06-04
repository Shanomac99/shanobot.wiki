### Versioning 

r.m.n.a

r - Release Update

m - Major Update

n - Minor Update

a - Alpha Build/Small bug fix

### [Version 0.0.0.2](https://github.com/Shanomac99/shanobot/commit/b675b9fd8c7519594936d1d5b168b4467f6fa869)
**_6/4/18_** 
- App.js
     - Added message filtering and var setup
     - Added help command to command grab
- Added help.js to introduce help command 
- Added embed.js to give a layout for all bot embeds (Makes them uniform and easily modifiable)
- Modified log.js to prevent var conflicts with app.js

### [Version 0.0.0.1](https://github.com/Shanomac99/shanobot/commit/e87a286ba4ca2e7b5d8d942bb02741405bf1df36)
**_6/1/18_**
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