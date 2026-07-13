# Jupyterlab Environment
* Starforge works in a Jupyterlab Environment
![Jupyterlab Environment](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF01.png)

# AI Chat
* Open the AI chat in the upper left
* If the Chat icon is not visible, refresh the page
![Chat](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF02.png)

* A new chat interaction is opened
* You can create a new chats
* Inspect your chat history
* Add additional instructions that add to the preconfigured system prompt
* At the bottom you’ll find the input for your prompts
* Select your agent
![Agent](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF03.png)

# SysML v2 authoring and evaluation
* Create a new folder for your project
* Create your SysML v2 files with extension .sysml
![Agent](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF04.png)

## Create a SysML v2 project
1. Select “Create Local Flexo Project” from SysMLv2 menu
2. Pick your project name
3. Confirm the creation
4. Check the status bar on the bottom left
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF05.png)

## Validation
`.sysml` files within the same folder are validated together, when one of those files is open in a tab that is the currently active tab.

## Commit Model
* Commit SysML model to OpenMBEE Flexo repository
* Status bar shows “Committing”
* Confirmation dialog appears when completed
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF06.png)

## Visualization
* Commit the model
* Open the SysML view on the right side
* Enter project name and fully qualified model element name
* Select View and Style
* Hit 'render`
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF07.png)

## Visual Diffing
* Right-click into your sysml file and select “Set Diff Baseline”
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF08.png)

* Open a model from Flexo or make a manual or AI-assisted change in the textual model
* Right click into into your file and select “Toggle Diff View” to see what changed
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF09.png)

## Model evaluation
* Expressions in the SysML model can be evaluated
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF10.png)
* The evaluation results are stored in a file
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF11.png)

# Collaborative Modeling
* Starforge supports git-flow like operations
* You clone projects from a remote Flexo server
* You work locally and commit locally
* You push your model to the remote Flexo server
* You can pull newer version from the remote Flexo server, after cloning
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF12.png)


# AI Agents
## Adding new instructions
* Select the an agent in the chat
* Add a new instruction for our agent
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF13.png)

# Starkit AI-assisted Spacecraft Design
* Select Starkit agent
* Open the engineering design view
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF14.png)

* Create your spacecraft in the AI chat
* Example prompts
`Create Nexus`
`Add Power module`
`Add Thermal unit`
`What's the total mass?`
`What's the total power?`
`Deploy the radiator halfway`
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF15.png)

## Commit model and inspect SysML v2 model
* Prompt `Commit model`
* Inspect the model in the graphical SysMML view
* Open the textual model for
* A new .sysml file is created ion your current folder
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF16.png)


# Starkit API access
Run ```starkit.ipynb```
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF17.png)

# SysML v2 python client
Copy the Flexo URL from Settings
Run ```sysmlv2_python_client.ipynb```
Replace placerholder Flexo URL
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF18.png)


# SCXML Co-simulation
## Simulation in Notebook only
Run ```scxml_co_sim.ipynb```

## Simulation with graphical visualization
Open SCXML visualization panel
Run ```scxml_co_sim_viz.ipynb```
![Create Project](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/SF19.png)

# Sedaro Satellite integration
Starforge integrates with [Sedaro](https://www.sedaro.com/), using SysML v2 as a backend technology.
Starforge generates Sedaro models so they are consistent with CAD models (e.g. OnShape)
or 3D virtual environments (e.g. NVIDIA's Omniverse)
![Sedaro integration](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/sedaro-integration.png)

# Omnivere Integration
Starforge integrates with [NVIDIA Omniverse](https://www.nvidia.com/en-us/omniverse/?ncid=pa-srch-goog-661188&_bt=799737181142&_bk=nvidia%20omniverse&_bm=p&_bn=g&_bg=195532292073&gad_source=1&gad_campaignid=23643218875&gbraid=0AAAAAD4XAoEOS9BhNRlFxpoW3olhTJULo&gclid=Cj0KCQjwv-LOBhCdARIsAM5hdKch0r-lOSvhhSWGbNJedXyBavgNu5QMTGYQug2nZ-bzbLfEYydN8AAaAhYpEALw_wcB)
Starforge generates Omniverse models so they are consistent with CAD models (e.g. OnShape)
or other co-simulation environments (e.g. Sedaro)
![Omniverse integration](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/omniverse-integration.png)

# Onshape Integration
Starforge integrates with [Onshape](https://www.onshape.com/en/)
Starforge generates Onsapemodels so they are consistent with 3D virtual environments (e.g. NVIDIA's Omniverse)
or other co-simulation environments (e.g. Sedaro)
![Onshape integration](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/onshape-integration.png)


# Settings
## Starforge Settings
![Starforge settings](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/starforge-settings.png)

## SysML v2 Settings
![SysML v2 settings](https://raw.githubusercontent.com/planetaryutilities/starforge-public/main/images/wiki/sysmlv2-settings.png)
