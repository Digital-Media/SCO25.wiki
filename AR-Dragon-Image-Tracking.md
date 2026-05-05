

https://github.com/user-attachments/assets/05287f23-6b51-4c53-98d2-12ba2a796a40



## Project Overview

This cookbook documents the development of an Augmented Reality (AR) application that leverages image tracking technology. When the user scans a specific physical image (target), a 3D animated dragon spawns seamlessly in the real world. The application integrates a virtual on-screen joystick, allowing the user to fly the dragon around their physical environment in real-time.

Core Features:
* AR Image Tracking: Automatic detection and tracking of a specific 2D reference image using AR Foundation.
* Dynamic Spawning: Instantiates a 3D animated asset exactly at the physical location of the tracked image.
* Virtual UI Integration: Incorporates a fixed on-screen joystick via Unity UI Canvas.
* Physics-Based Movement: Utilizes rigidbodies and velocity calculations for smooth 3D movement.
* Math-Driven Rotation: Dynamic character rotation using Mathf.Atan2 to ensure the model always faces its movement direction.
________________________________________
### Phase 1: Prerequisites & Environment Setup
Before starting Unity, the development environment and hardware must be prepared.
1. Unity Hub & Editor
* Download and install Unity Hub.
* Install Unity Editor Version: 2021.3.45f2 (LTS). _Using this specific Long Term Support version prevents unexpected AR Foundation compilation errors. Of course, you can use any other LTS editor, even newer versions of unity (6000.3.above)._
2. Required Modules During installation, ensure the following modules are checked under Android Build Support:
* Android SDK & NDK Tools
* OpenJDK


### Phase 2: Unity Project Initialization & Packages
1. Project Creation
* Create a new Unity project using the 3D Core template.
* Name the project: AR Image Tracking.
2. Package Manager Setup Navigate to Window > Package Manager, select Unity Registry, and install:
* AR Foundation (Version 4.2.x)
* ARCore XR Plugin (Version 4.2.x)
 
<img width="810" height="562" alt="1" src="https://github.com/user-attachments/assets/2ddf872b-9cf0-40ee-b6ed-2b89e417c650" />

<img width="809" height="564" alt="2" src="https://github.com/user-attachments/assets/f5a513af-d08d-4e06-a23c-c104b240657b" />
 
3. Asset Import Download and import the required assets into the project window:
* Target Image: The 2D image you want to track (Check this [link](https://www.mindar.org/how-to-choose-a-good-target-image-for-tracking-in-ar-part-3/) to make sure your pictures meet the requirements).
This is the image I'll be using:
<img width="800" height="516" alt="10 (1)" src="https://github.com/user-attachments/assets/948078cb-af3b-4cbf-baf4-b6dd5524e6c3" />


* 3D Model: A Dragon asset with flying animations. ([Link](https://assetstore.unity.com/packages/3d/characters/creatures/dragon-for-boss-monster-hp-79398))
* Joystick Pack: A free UI joystick package from the Unity Asset Store. ([Link](https://assetstore.unity.com/packages/tools/input-management/joystick-pack-107631))
________________________________________
### Phase 3: Android & XR Configuration
Properly configuring the build settings is critical for ARCore to function on Android devices.
1. Build Settings
* Navigate to File > Build Settings.
* Select Android and click Switch Platform.
2. Player Settings Optimization Go to Edit > Project Settings > Player and configure the following under the Android tab:
Other Settings > Rendering:
* Uncheck Auto Graphics API.
* * Select Vulkan from the list and remove it (click the - button). ARCore requires OpenGLES3 and often crashes if Vulkan is present.
* * Uncheck Multithreaded Rendering.
* Other Settings > Identification:
* * Minimum API Level: Android 7.0 (API Level 24).
* Other Settings > Configuration:
* * Scripting Backend: Change from Mono to IL2CPP.
* * Target Architectures: Check ARM64 (required for 64-bit Android devices).
3. XR Plugin Management
* Navigate to Project Settings > XR Plugin Management.
* Under the Android tab, check the box for ARCore.
________________________________________
### Phase 4: Scene Setup & Image Reference
Setting up the AR scene to handle camera tracking and image recognition.
1. Base XR Components
* Delete the default Main Camera from the Hierarchy.
* Right-click in Hierarchy > XR > Add AR Session Origin.
* Right-click in Hierarchy > XR > Add AR Session.
2. Reference Image Library
* In the Project window, right-click > Create > XR > Reference Image Library.
* Click Add Image and assign your imported target image.
* Select the AR Session Origin in the Hierarchy, click Add Component, and add the AR Tracked Image Manager.
* Assign your newly created Reference Image Library to the Serialized Library slot in the component.
 
<img width="900" height="563" alt="3 (1) (1)" src="https://github.com/user-attachments/assets/db7ff395-5207-48ab-82a6-3a056195634e" />

<img width="307" height="295" alt="4" src="https://github.com/user-attachments/assets/28211440-e956-4c91-af83-68890b93909e" />


________________________________________



### Phase 5: Spawning Logic Implementation
Creating the logic to spawn the dragon when the camera detects the physical image.
1. PrefabCreator Script
* Create a new script named PrefabCreator.cs and attach it to the AR Session Origin.
* This script listens for the trackedImagesChanged event and instantiates the model.

using UnityEngine;
using UnityEngine.XR.ARFoundation;

public class PrefabCreator : MonoBehaviour
{
    [SerializeField] private GameObject dragonPrefab;
    [SerializeField] private Vector3 prefabOffset;

    private GameObject dragon;
    private ARTrackedImageManager arTrackedImageManager;

    private void OnEnable()
    {
        arTrackedImageManager = GetComponent<ARTrackedImageManager>();
        arTrackedImageManager.trackedImagesChanged += OnImageChanged;
    }

    private void OnDisable()
    {
        arTrackedImageManager.trackedImagesChanged -= OnImageChanged;
    }

    private void OnImageChanged(ARTrackedImagesChangedEventArgs args)
    {
        foreach (ARTrackedImage image in args.added)
        {
            // Spawn the dragon as a child of the tracked image
            dragon = Instantiate(dragonPrefab, image.transform);
            // Apply physical offset if the pivot of the 3D model is not centered
            dragon.transform.position += prefabOffset;
        }
    }



________________________________________
### Phase 6: Dragon Prefab & Animation Setup
Adjusting the 3D model to look correct in AR space.
1. Scale & Orientation
* Drag the Dragon model into the Hierarchy.
* Scale it down drastically (e.g., X: 0.015, Y: 0.015, Z: 0.015) so it fits reasonably in an AR environment (approx. 10-15 cm).
* Set the Y Rotation to 180 so the dragon faces the user when spawned.
2. Animator Cleanup
* Open the Dragon's Animator window.
* Delete unnecessary states. Keep only the "Take Off" and "Fly Forward" animations.
* Create a transition from "Take Off" to "Fly Forward".
3. Physics Setup
* Add a Rigidbody component to the Dragon.
* Crucial: Uncheck Use Gravity so the dragon doesn't fall through the floor when spawned.

<img width="900" height="563" alt="5 (1) (1)" src="https://github.com/user-attachments/assets/269565e8-533a-46ea-a74e-4b33270d876f" /> 
________________________________________



### Phase 7: UI Controller Setup
Adding a virtual joystick to the screen.
1. Canvas Configuration
* Right-click Hierarchy > UI > Canvas.
* In the Canvas Scaler component, change UI Scale Mode to Scale With Screen Size.
* Set the Reference Resolution to 2160 x 1080 (standard modern smartphone ratio).
2. Joystick Placement
* Navigate to your imported Joystick Pack folder.
* Drag the Fixed Joystick prefab as a child of the Canvas.
* Double-click the joystick in the Scene view, scale it to 2, and position it in the bottom-right corner of the screen.
 
<img width="900" height="563" alt="6 (1) (1)" src="https://github.com/user-attachments/assets/3239eaf5-db29-4076-ba02-74d0eceb183b" />

________________________________________



### Phase 8: Movement Controller Logic
Enabling the joystick to control the dragon in 3D space.
1. DragonController Script
* Create a new script named DragonController.cs and attach it to the Dragon model.
* Save the Dragon as a Prefab in your project folder, and delete it from the Hierarchy.
* Assign this Prefab to the dragonPrefab slot in the PrefabCreator script on the AR Session Origin (suggested offset: Y = 0.1).

using UnityEngine;

public class DragonController : MonoBehaviour
{
    [SerializeField] private float speed = 0.5f;
    
    private FixedJoystick fixedJoystick;
    private Rigidbody rigidBody;

    private void OnEnable()
    {
        // Dynamically find the joystick in the UI Canvas
        fixedJoystick = FindObjectOfType<FixedJoystick>();
        rigidBody = GetComponent<Rigidbody>();
    }

    private void FixedUpdate()
    {
        // 1. Get Input
        float xVal = fixedJoystick.Horizontal;
        float yVal = fixedJoystick.Vertical;

        // 2. Apply Movement (Mapping 2D UI to 3D X/Z plane)
        Vector3 movement = new Vector3(xVal, 0, yVal);
        rigidBody.velocity = movement * speed;

        // 3. Apply Rotation (Facing movement direction)
        if (xVal != 0 && yVal != 0)
        {
            transform.eulerAngles = new Vector3(
                transform.eulerAngles.x,
                Mathf.Atan2(xVal, yVal) * Mathf.Rad2Deg, // Calculates correct Y-axis rotation
                transform.eulerAngles.z
            );
        }
    }

________________________________________

### Phase 9: Build & Deployment
Compiling the project to run on a physical Android device.
1. Device Preparation
* Connect your Android phone to the PC via USB.
* Ensure Developer Options and USB Debugging are enabled on the phone. (If you use android, check this [link](https://developer.android.com/studio/debug/dev-options) to enable the developer option and if you use ios, check this [link](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)).
2. Compiling the APK
* Go to File > Build Settings.
* Click Add Open Scenes to include your AR scene.
* Click Build And Run.
* Create a new folder named Builds and name the file AR_Dragon.apk.
* Wait for compilation. Once finished, the app will automatically launch on your phone.
 
<img width="900" height="563" alt="7 (1) (1)" src="https://github.com/user-attachments/assets/0328c6f7-969b-472b-bd71-133c5881edfb" />

After opening the app on your phone, scan the image and you can enjoy playing with your dragon!
________________________________________


### Troubleshooting
* Build Fails (Graphics API Error): Ensure you completely removed "Vulkan" from the Graphics APIs in Player Settings. ARCore explicitly requires OpenGLES3.
* App crashes on Startup: Double-check that ARM64 is selected and IL2CPP is active. 32-bit (ARMv7) is not supported by recent ARCore updates.
* Dragon spawns but falls down: Ensure Use Gravity is unchecked on the Dragon's Rigidbody.
* Dragon faces the wrong way when moving: The Mathf.Atan2(xVal, yVal) parameters might need swapping depending on your camera's initial orientation, or ensure the base prefab Y-rotation is set to 180 degrees.
* Joystick does not respond: Ensure an EventSystem object exists in your Hierarchy (created automatically when you make a Canvas). Without it, UI touches are ignored.