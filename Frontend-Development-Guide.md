TODO by Ozzy

# Do NOT run the "create react app" command
Webpack has been manually configured for this project and is set up to translate and bundle JavaScript.

# Installing node packages
Run npm install to make sure you have all current node_modules

# Compiling frontend
Run ./bin/webpack-dev-server in your terminal. This will launch the dev-server and watch for any changes

# Launching Rails Server
**In Another Terminal** run _rails s_ to and visit localhost:3000 to see the page.

# The Instructions Below are still a WIP

# File structure
* Within the frontend directory you will the following folders
* * frontend/assets: Holds fonts, images, etc
* * frontend/pack: No need to make any edits in this folder. This is where the frontend application will be compiled.
* * frontend/src: This is where any additions and edits to the react app and styling will be made

When the app is compiled, the frontend app will be built by webpack and bundled into the pack directory.

# Making Changes
As mentioned before, any and all changes to the frontend will be made in the /frontend/src directory. 
## For example: 
* Adding new files
* Editing existing files
## File Structure
* /src/styles - where all styles files will be added and edited
* /src/components - where all react components will be added
* /src/index.js - more on this as React app gets built

# Compiling Changes
npm run dev

Once changes are finished, compile using "npm run dev" to see changes - we're still working on making live changes work...