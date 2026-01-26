With this AR application, users can construct structures using virtual blocks. Once a structure is built, gravity can be activated via a button to test its structural stability. After testing, the scene can be reseted, allowing users to refine their design by adjusting the size, rotation and placement of individual cubes or removing them entirely.

# Ingredients
## Hardware:
- a Android Phone 
- a Laptop able to run Unity

## Software:
- Unity (Version 2022.3.62f3)
- Unity module: Android Build Support
- Unity Packages: 
  * ARFoundation, 
  * TextMeshPro
  * [AR Magic Bar Lite](https://assetstore.unity.com/packages/tools/utilities/ar-magic-bar-lite-ar-foundation-lightship-3d-295650?aid=1100lumXw)
  * [Shadow Receiver URP (FREE AR Shadows)](https://assetstore.unity.com/packages/vfx/shaders/shadow-receiver-urp-free-ar-shadows-228074?aid=1100lumXw)
- Unity Template: Universal 3D

# Project Setup
0. Prepare the ingridients and have everything installed.
1. Create a new project with the template „**Universal 3D**“ and give it a suitable name.
2. Define the **Build Target** by navigating _File > Build Settings_ and select the platform you want to build it for, in this case I choose Android and clicked already on „**switch Platform**“.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/c4212324-1748-4c3f-a94e-a8cda2ba597b" width="400"/>
    </td>
  </tr>
</table>

3. Open the **package manager** _Window > Package Manager_ and select from the **Unity Registry** „**AR Foundation**“ and click install (then a window pops up, because of a new input system - click "**yes**" to restart)

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/c2aa3fa1-ca80-4905-8ac3-ac747f8ce04e" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/52174589-8156-4622-a6f8-8bbafcdf8a53" width="400"/>
    </td>
  </tr>
  <tr>
</table>

4. Then open the **Project Settings** _Edit > Project Settings_ :
   1. Select in the **XR Plug-in Management** the correct provider for the platform, in this case for **Android ARCore** and for **Desktop XR Simulation**.
   2. Then in project validation: go to **Android** and click on „**fix all**“


# Implementation
## Set up Scene
- In the **Sample Scene** delete the **mainCamera** and create from _XR_ the "**XR-Origin**" and a "**AR-Session**".
- From _UI_ add the **Event System** and click in the inspector „**replace with InputSystem…**“.
- **Activate XR Simulation** to can test it without needing the device all the time:
  - Go to _Window > XR > AR Foundations > XR Environment_
  - install sample Environment by clicking on „**DefaultSimulationEnvironment**“
  - then a window pops up (takes a little bit) and click on "**import**"

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/26d33ffd-d1df-48db-aa03-779577059859" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/67e29c6a-034d-4390-972e-985a40d4d10c" width="400"/>
    </td>
  </tr>
  <tr>
</table>

- To have not a black screen all the time go to the _Assets > Settings > URP-Balanced-Renderer_ and add a Renderer Feature -> **AR Background Renderer Feature** (do this for all renderers in the folder)

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/a799fea6-719a-48f2-851b-e18177c2d3d3" width="400"/>
    </td>
  </tr>
</table>

- Change the intensity of the **Directional Light** from 2 to 0.4.
- Now you can test out the scene, if everything is correct you can move around with "**WASD**" and look with holding the right mouse button.

### Adding Plane Detection
- Add to the **XR Origin** the new components „**AR Plane Manager**“ and „**AR Raycast Manager**“ in the inspector window.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/e83df2a3-2eec-4ac2-9348-aec47f3bf35c" width="400"/>
    </td>
 </tr>
</table>

- Create a **Plane Prefab** for the **AR Plane Manger** by creating a default plane (_XR > Default Plane_) and drag it into the **Assets Folder** to make it a prefab. Then delete it in the scene.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/46f690dd-5326-4657-a9f3-b586030e5e5c" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/71a817ca-f980-4fef-b758-fbc47a9ffb95" width="400"/>
    </td>
  </tr>
  <tr>
</table>


- Changing Material of the Prefab: 
  - Double click on Prefab, selecting in the **Mesh Renderer** the material
  - Select the **DebugPlane** material in the folder and go to _Edit > Rendering > Materials > Convert …_ and then click in the popup „**proceed**“.
- Then again in the **XR-Origin** we add the prefab to the **AR Plane Manager**.
- Now testing the scene there is **plane detection visible**.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/30171206-5cd8-44fc-9327-df0e309a6364" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/8ff32eda-a243-4285-a87a-35131005260d" width="400"/>
    </td>
  </tr>
  <tr>
</table>


### Importing AR Magic Bar Lite
- Go to the **package manager** and import  [AR Magic Bar Lite](https://assetstore.unity.com/packages/tools/utilities/ar-magic-bar-lite-ar-foundation-lightship-3d-295650?aid=1100lumXw).
- Then go to the **ARMagicBar** folder and drag the **AR Magic Bar Lite** into the scene.
- Then navigate _Window > AR Magic Bar > Prefab and Image Editor_, where there is already a **Testcube**. 
- When testing the scene you can move around and where a plane is created you can place the cube by first select the cube at the bottom of the screen and then click on the plane. 
- Cubes that were built can then be selected and modified with these options: **move, rotate, size and delete.**

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/6f9cc2e3-0ee8-4bfc-a551-5297f0b2b7cb" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/5336763f-e1b7-41c0-bb00-ae12ab702959" width="400"/>
    </td>
  </tr>
  <tr>
</table>

- To fix also here the material: 
  - select the cube in the prefab and **Image Editor Window**
  - make double click on the prefab and click on **Cube1** and proceed like before

### Creating Canvas for UI
- In the scene create a **Canvas** (_UI > Canvas_)
- In this create **two Buttons** (TextMeshPro) and name them "**StartButton**" and "**ResetButton**"
- Then add a **Horizontal Layout Group** to the canvas or style it like you wish.
- Make the buttons bigger as you would, because on the phone they will get really small

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/d48227af-80ae-487d-803a-4367e24c67bc" width="400"/>
    </td>
  </tr>
</table>


### Adding Shadow to the Cube
- Go to the **package manager** and import [Shadow Receiver URP (FREE AR Shadows)](https://assetstore.unity.com/packages/vfx/shaders/shadow-receiver-urp-free-ar-shadows-228074?aid=1100lumXw).
- Now make a double click on the **Prefab Plane** and **lock the inspector window** so it doesn’t switch. 
- Then go to the _**DevDunkStudio** Folder > ShadowRecieverURP > Samples > Materials_ and drag the **ShadowReciever Material** onto the Material List in **Mesh Renderer** of the **Plane** (so only this material is there).
- Now the cube casts some shadow on the plane!

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/46728233-ddfc-4133-9a56-62bc7278085c" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/4032d255-20ee-4e5c-b903-9de0e4d5f1d4" width="400"/>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/ffce135d-c502-4929-8c0d-938ba21f7256" width="400"/>
    </td>
  </tr>
</table>


## Coding
### UIButtonHandler
- Create a **Empty GameObject** in the Scene.
- Then create a **new Folder (Scripts)** and a **new C# Script** and name it „**UIButtonHandler**“. In this file the UI logic is written with the Buttons and their corresponding events.
- Add the following script to the **GameObject** and drag the **Buttons** into it.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/17deec2a-d6e0-4360-9f81-7cd4d8d41d34" width="400"/>
    </td>
  </tr>
</table>

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class UIButtonHandler : MonoBehaviour
{

    [SerializeField] private Button UIStartButton;
    [SerializeField] private Button UIShootButton;
    [SerializeField] private Button UIResetButton;

    public static event Action OnUiStartButtonPressed;
    public static event Action OnUiResetButtonPressed;
    public static event Action OnUiShootButtonPressed;

    // Start is called before the first frame update
    void Start()
    {
        UIStartButton.onClick.AddListener(OnStartButtonClicked);
        UIShootButton.onClick.AddListener(OnShootButtonClicked);
        UIResetButton.onClick.AddListener(OnResetButtonClicked);

        UIShootButton.gameObject.SetActive(false);
    }

    void OnStartButtonClicked()
    {
        OnUiStartButtonPressed?.Invoke();
        UIStartButton.gameObject.SetActive(false);
        UIShootButton.gameObject.SetActive(true);
    }

    void OnShootButtonClicked()
    {
        OnUiShootButtonPressed?.Invoke();
    }

    void OnResetButtonClicked()
    {
        OnUiResetButtonPressed?.Invoke();
        UIStartButton.gameObject.SetActive(true);
        UIShootButton.gameObject.SetActive(false);
    }
}
```

## EnablePhysics
- Add a **new C# Script** and name it „**EnablePhysics**“.
- This will be applied to the cube on an event.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/103ffa99-9028-48a3-9d21-776ac7c634e8" width="400"/>
    </td>
  </tr>
</table>

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class EnablePhysics : MonoBehaviour
{

    [SerializeField] private Rigidbody objectRigidbody;

    void Start()
    {
        UIButtonHandler.OnUiStartButtonPressed += StartPhysicsOnButtonPressed;

        objectRigidbody.isKinematic = true;
    }

    public void StartPhysicsOnButtonPressed()
    {
        objectRigidbody.isKinematic = false;
        objectRigidbody.useGravity = true;
    }

    private void OnDestroy()
    {
        UIButtonHandler.OnUiStartButtonPressed -= StartPhysicsOnButtonPressed;
    }
}
```

- So now navigate to the **cube** that is built through the „**Prefab and Image Editor**“ window and add a **Rigidbody** and the **EnablePhysics** script.

## ResetPositionCubes
- Add a **new C# Script** and name it „**ResetPositionCubes**“.
- This resets the Positions of the Cubes that were built and later then collapsed.

```
using System.Collections;
using System.Collections.Generic;
using System.Numerics;
using UnityEngine;
using Vector3 = UnityEngine.Vector3;
using Quaternion = UnityEngine.Quaternion;

public class ResetPositionCubes : MonoBehaviour
{

    [SerializeField] private Rigidbody cube;
    private Vector3 cubeInitialPosition;
    private Quaternion cubeInitialRotation;

    // Reset position of Cubes when Reset button is pressed
    void Start()
    {
        UIButtonHandler.OnUiResetButtonPressed += ResetCubePosition;

        cubeInitialPosition = cube.transform.localPosition;
        cubeInitialRotation = cube.transform.localRotation;
    }

    public void ResetCubePosition()
    {
        cube.isKinematic = true;

        cube.transform.localPosition = cubeInitialPosition;
        cube.transform.localRotation = cubeInitialRotation;

        cube.velocity = Vector3.zero;
        cube.angularVelocity = Vector3.zero;
    }

    private void OnDestroy()
    {
        UIButtonHandler.OnUiResetButtonPressed -= ResetCubePosition;
    }
}
```

- Add this script then again to the **Prefab Cube** and drag onto it the **Rigidbody**.
- **Don't forget to save the prefab.**

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/47ee6563-57b4-4799-bc80-a009bf719a42" width="400"/>
    </td>
  </tr>
</table>

- In the scene there is now the possibility to build a structure out of cubes and then with clicking on "**start**" the gravity gets activated and the structure is tested in its stability.
- When clicking on "**reset**" the positions of the cubes get reseted.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/9c223b95-9b71-4454-a97a-8fedd27d83b6" width="400"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/4e09ce7c-060b-48ad-9856-aa7d4759d01f" width="400"/>
    </td>
  </tr>
</table>


# Build App
- Go to _File > Build Settings_, have **Android** selected and click "**Build**".
- In _Edit > Project Settings > Player > Android Settings_ the **Active Input Handling** was set to **Both**, ignore the warnings and click "**yes**" after build.

[![ScreenRecording](https://github.com/user-attachments/assets/70420d5f-247c-40f3-967a-231f5258ac36)](https://github.com/user-attachments/assets/70420d5f-247c-40f3-967a-231f5258ac36)
