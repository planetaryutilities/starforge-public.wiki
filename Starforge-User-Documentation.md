# Jupyterlab Environment
* Starforge works in a Jupyterlab Environment
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

# AI Chat
* Open the AI chat in the upper left
* If the Chat icon is not visible, refresh the page
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* A new chat interaction is opened
* You can create a new chats
* Inspect your chat history
* Add additional instructions that add to the preconfigured system prompt
* At the bottom you’ll find the input for your prompts
* Select your agent
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

# SysML v2 authoring and evaluation
* Create a new folder for your project
* Create your SysML v2 files with extension .sysml
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Create a SysML v2 project
1. Select “Create Local Flexo Project” from SysMLv2 menu
2. Pick your project name
3. Confirm the creation
4. Check the status bar on the bottom left

_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Validation
`.sysml` files within the same package are validated together, when one of those files is open in a tab that is the currently active tab.
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Commit Model
* Commit SysML model to OpenMBEE Flexo repository
* Status bar shows “Committing”
* Confirmation dialog appears when completed
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Visualization
* Commit the model
* Open the SysML view on the right side
* Enter project name and fully qualified model element name
* Select View and Style
* Hit 'render`
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Visual Diffing
* Right-click into your sysml file and select “Set Diff Baseline”
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* Open a model from Flexo or make a manual or AI-assisted change in the textual model
* Right click into into your file and select “Toggle Diff View” to see what changed
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Model evaluation
* Expressions in the SysML model can be evaluated
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._
* The evaluation results are stored in a file
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

# Collaborative Modeling
* Starforge supports git-flow like operations
* You clone projects from a remote Flexo server
* You work locally and commit locally
* You push your model to the remote Flexo server
* You can pull newer version from the remote Flexo server, after cloning
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._


# AI Agents
## Adding new instructions
* Select the an agent in the chat

_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* Add a new instruction for our agent
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

# Starkit AI-assisted Spacecraft Design
* Select Starkit agent
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* Open the engineering design view
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* Create your spacecraft in the AI chat
* Example prompts
`Create Nexus`
`Add Power module`
`Add Thermal unit`
`What's the total mass?`
`What's the total power?`
`Deploy the radiator halfway`

_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Commit model and inspect SysML v2 model
* Prompt `Commit model`
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* Inspect the model in the graphical SysMML view
* Open the textual model for
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

* A new .sysml file is created ion your current folder
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._


# Starkit API access
Run ```starkit.ipynb```
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

# SysML v2 python client
Copy the Flexo URL from Settings
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

Run ```sysmlv2_python_client.ipynb```
Replace placerholder Flexo URL
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._


# SCXML Co-simulation
## Simulation in Notebook only
Run ```scxml_co_sim.ipynb```
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

## Simulation with graphical visualization
Open SCXML visualization panel
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

Run ```scxml_co_sim_viz.ipynb```
_Screenshot unavailable in the public wiki. The original pasted GitHub attachment is no longer publicly retrievable and needs to be recaptured._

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
