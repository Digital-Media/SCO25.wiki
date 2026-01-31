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