# Overview
Transform your living space into a battlefield with this mixed-reality tower defense game for Quest 3 and 3S. After manually placing your home base, you’ll have to strategically deploy towers to fend off incoming waves and earn coins for upgrades.
What sets this experience apart is the environmental awareness: the game assets don’t just sit on top of your view; they react to your room’s physical layout and feature full spatial occlusion, meaning enemies and towers realistically disappear behind your actual furniture.

# Meta Headset Setup
This part will guide you through setting up Meta Quest 3 for development with Unity.

## Meta Horizon Link App
1. Download the `Meta Quest Link App` over this link: https://www.meta.com/at/en/quest/setup/
2. Log in using your account.
3. Connect the head mounted display (HMD) to the PC via cable. A cable is needed to test the passthrough without building the project.

## Enable Developer Mode
1. Go to https://developer.oculus.com/ and create a developer account.
2. Accept the `developer agreement`.
3. **Verify** and setup `2FA` (e.g. use an authenticator app).
4. Install the `Meta Horizon mobile app` on your phone.
5. In the mobile app, go to `Menu > Devices > Meta Quest 3 > Headset settings > Developer Mode` and enable `developer mode`.

## Developer Settings
1. **Restart** your headset and the Meta Horizon app on your PC.
2. In the PC app, go to the `General` tab and make sure to set `Meta Horizon Link as active runtime`.
3. Enable `unknown sources`.
4. Go to the `Developer` tab and enable `Developer Runtime Features`, `Passthrough via Meta Horizon Link` and `Scene Data`.
5. When putting on your HMD and you are asked to allow **USB debugging**, choose `Always allow from this computer`.

# Quest 3 Room Scan

1. When wearing the headset go to `Settings > Environment Setup > Space Setup`
2. Create a new room and follow the instructions. While scanning the room make sure to scan it very thoroughly, you can keep scanning event after the Quest tells you the scan is finished. 
3. This process can be repeated after game has been created if you feel like the environment is too basic.


# Unity Project Setup
This section will guide you through setting up your Unity project

## Download Unity
1. Download the **Unity Hub** from https://unity.com/de/download
2. In the Hub go to `Installs` and download a new editor (e.g. `6000.3.4f1`)
3. Then go to `Projects` and create a new Unity project using the `Universal 3D template`. 

## Install Required SDKs
1. From Unity Asset Store install:
	- [Meta MR Utility Kit | Integration | Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/meta-mr-utility-kit-272450)
	- [Meta XR Interaction ​SDK | Integration | Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-265014)
2. Go to `Edit > Project Settings > XR Plug-in Management` and install it.
3. When installed, select either `OpenXR` as plug-In provider.
4. Enable the `Meta XR feature group`. 
5. Then go to `Edit > Project Settings > XR Plug-in Management > Project Validation` and fix at least the critical errors that appear there.

## Install Packages
1. Open `Window > Package Management > Package Manager`
2. Select the "+" icon at the top left and then `Install package from git URL`.
3. Install:
	- https://github.com/adammyhre/Unity-Utils.git
	- https://github.com/KyleBanks/scene-ref-attribute.git
4. Make sure the `AI Navigation` package from the `Unity Registry` is installed and up-to-date.

# Unity VR Scene Setup
Create a new scene for the mini game. Everything will be done in here!
Delete the `Main Camera` from the scene hierarchy.

Go to `Meta XR Tools > Building Blocks` and add the following Building Blocks:
- `Camera Rig`
- `Passthrough`
- `Real Hands`
- `Effect Mesh`
- `Occlusion`

## Passthrough Setup
1. Select the `Camera Rig` and go to the `OVRManager` in the Inspector.
2. Under `Quest Features > General`, select the option `Required` for `Passthrough Support`.
3. Under `Insight Passthrough & Guardian Boundary`, you should enable the option `Enable Passthrough`.
4. Select the Passthrough block and in Inspector, go to the `OVRPassthroughLayer` script.
5. Make sure that the option Placement is set to `Underlay`.

## Effect Mesh Setup

### Create Transparent Material
1. In the `Project` window, right click, press `Create > Material`.
2. Call it `FullyTransparent`.
3. Select it, go to the inspector and at the top, at the shader dropdown select `Universal Render Pipeline > Unlit`
4. Set `Surface Type` to `Transparent`
5. For the color of the `Base Map` turn the `Alpha` to `0`

### Setup Effect Mesh
1. Select `Effect Mesh` in your scene.
2. In the inspector go to `Effect Mesh`, assign the `FullyTransparent` material to `Mesh Material`
3. Enable  `Colliders`
4. Disable `Cast Shadows`
5. Under `Labels` select `Everthing`

## Scene


Create transparent material for room mesh:
1. Right click into project window: `Create` > `Material`
2. Select the material and in the inspector window change the shader: `Universal Render Pipeline` > `Unlit`
3. Set the `Suface Type` to `Transparent`
4. Change the `Base Map` alpha to `0`
5. On the `Effect Mesh` script: assign the new material to `Mesh Material`