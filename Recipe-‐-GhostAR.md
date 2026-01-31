# Overview
This application is a mixed-reality ghost hunting experience for Meta Quest 3 that blends virtual gameplay with the user’s real environment through passthrough. The central mechanic focuses on locating a moving ghost by following scent-based trails, which provide spatial cues about its recent path and position. As proximity changes, the ghost’s visibility and behavior adapt, transitioning from a hidden presence to an active threat. After tracking the ghost through the environment, the interaction involves shooting the ghost with a handheld virtual weapon, integrating movement, perception, and olfactory feedback.

# Meta Headset Setup
This part will guide you through setting up Meta Quest 3 for development with Unity.

## Meta Horizon Link App
1. Download the **Meta Quest Link App** over this link: https://www.meta.com/at/en/quest/setup/
1. Log in using your account.
1. Connect the head mounted display (HMD) to the PC via Wi-Fi or cable. Cable is recommended as it is usually faster and allows for more frames per second. If you want to connect via Wi-Fi make sure the HMD and PC use the same one.

## Enable Developer Mode
1. Go to https://developer.oculus.com/ and create a developer account.
1. Accept the **developer agreement**.
1. **Verify** and setup **2FA** (e.g. use an authenticator app).
1. Install the **Meta Horizon mobile app** on your phone.
1. In the mobile app, go to **Menu > Devices > Meta Quest 3 > Headset settings > Developer Mode** and enable **developer mode**.

## Developer Settings
1. **Restart** your headset and the Meta Horizon app on your PC.
1. In the PC app, go to the **General** tab and make sure to set **Meta Horizon Link as active runtime**.
1. Enable **unknown sources**.
1. Go to the **Developer** tab and enable **Developer Runtime Features**, **Passthrough via Meta Horizon Link** and **Scene Data**.
1. When putting on your HMD and you are asked to allow **USB debugging**, choose **Always allow from this computer**.

<img width="719" alt="meta_horizon_app" src="https://github.com/user-attachments/assets/f8242047-7b03-40f6-89f1-60f42443f515" />

# Unity Setup
This section is about setting up the Unity Project.

## Download Unity
1. Download the **Unity Hub** from https://unity.com/de/download
1. In the Hub go to **Installs** and download a new editor (e.g. **6000.0.23f1**)
1. Then go to **Projects** and create a new Unity project using the **Universal 3D template**. 

## Install Required SDKs
1. From Unity Asset Store install **Meta XR All-in-One SDK** by going to the asset store page and click **Add to My Assets**: https://assetstore.unity.com/packages/tools/integration/meta-xr-all-in-one-sdk-269657

<img width="800" alt="metaallinone" src="https://github.com/user-attachments/assets/b051b02a-530e-4ed2-a3e8-256fdb04a1cb" />

1. Go to **Edit > Project Settings > XR Plug-in Management** and install it.
1. When installed, select either **OpenXR** or **Oculus** as plug-In provider. You will find OpenXR in many tutorials (even from Meta, e.g. https://developers.meta.com/horizon/documentation/unity/unity-passthrough-tutorial/), which is why I went with OpenXR. However, new features might take some time to get to OpenXR.
1. If you use OpenXR, enable the **Meta XR feature group**. 
1. Then go to **Edit > Project Settings > XR Plug-in Management > Project Validation** and fix the errors that appear there. It is important to fix at least the critical ones. Usually, it is as simple as pressing the **fix all** button.

<img width="800" alt="xrplugin" src="https://github.com/user-attachments/assets/57f5db42-5cc5-4348-a9f5-b3bd8f3ad453" />

# Unity VR Scene Setup
Create a new scene - this is where we will work from now on.

## Add the Camera Rig
1. Delete the camera from the scene.
1. Go to **Meta XR Tools > Building Blocks**, search for **Camera Rig** and add it by clicking **Add Block**. 

<img width="800" alt="building_blocks" src="https://github.com/user-attachments/assets/a27e817d-e383-4828-b957-56d76da70969" />

## Passthrough Setup
1. Select the Camera Rig and go to the **OVRManager** in the Inspector.
1. Set **Tracking Origin Type** to **Stage**. This prevents the user from recentering the view with the meta button by accident. 
1. Under **Quest Features > General**, you can choose the option **Supported** or **Required** for **Passthrough Support**.
1. Under **Insight Passthrough & Guardian Boundary**, you should enable the option **Enable Passthrough**.

<img width="438" alt="ovrmanager" src="https://github.com/user-attachments/assets/c5b98461-dacb-4ac3-8290-5f5bfa038470" />

1. Go to **Meta XR Tools > Building Blocks**, search for **Passthrough** and add it by clicking **Add Block**. 
1. Select the Passthrough block and in Inspector, go to the **OVRPassthroughLayer** script.
1. Make sure that the option Placement is set to Underlay. This renders virtual Objects from Unity on top of the camera feed showing the physical world. 
1. Go to the menu **Windows > Rendering > Lighting** and go to the tab **Environment** where you can set the **Skybox material** to **None**.

<img width="434" alt="passthroughlayer" src="https://github.com/user-attachments/assets/d0ffdcd8-9b10-4385-bb15-18c20bb981ae" />

## Floor Raycast
In order to place the ghost at floor level (so this can be played outside where the ground may be uneven), the ground needs to be detected. 
1. To achieve this, drag the **EnvironmentRayCastManager** Prefab into the scene. 
1. This might prompt an error under **Edit > Project Settings > Meta XR**. To solve this, install **Unity OpenXR Meta** with Version **2.2.0** or higher via **Add version x.x.x by name** from this side: https://docs.unity3d.com/Packages/com.unity.xr.meta-openxr@2.2/changelog/CHANGELOG.html
1. Create a script called **FloorManager** and drag it onto the EnvironmentRayCastManager game object. 
1. The script has three references:
* GhostNavMesh: This is the transform of nav mesh agent that will be created in a future step.
*  RaycastManager: This is the script is on the same game object.
*  GhostVis: This is the transform of the visual ghost object that will be created in a future step.
5. Paste this code into the script. 

This script continuously raycasts downward from a ghost NavMesh position to detect a surface beneath it. It updates a ghost visual’s position to the hit point, or places it at y = 0 if no surface is detected.

```csharp
using Meta.XR;
using UnityEngine;

public class FloorManager : MonoBehaviour
{
    [SerializeField] private Transform _ghostNavMesh;
    [SerializeField] private EnvironmentRaycastManager _raycastManager;
    [SerializeField] private Transform _ghostVis; 
    
    void Update()
    {
        // Check if a surface below the object is hit
        if (_raycastManager.Raycast(new Ray(new Vector3(_ghostNavMesh.position.x, _ghostNavMesh.position.y-1f, _ghostNavMesh.position.z), Vector3.down), out var hitInfo))
        {
            _ghostVis.position = hitInfo.point;
        }
        else
        {
            _ghostVis.position = new Vector3(_ghostNavMesh.position.x, 0, _ghostNavMesh.position.z);
        }
    }
}
```

## Visuals
1. Download this free **ghost model** and import the package in unity: https://www.cgtrader.com/free-3d-models/character/other/ghost-8f9d73bf-8f1f-463c-9850-5af532afd25a
2. Drag the prefab **Ghost** into the scene. This is the visual ghost the player will see when getting close. 
3. Make sure the ghost has an appropriate collider. 
4. In Inspector, create a new tag **Ghost** and assign it to the ghost.
3. Download and import this free **gun model** the same way we did with the Meta XR All-in-One SDK: https://assetstore.unity.com/packages/3d/props/guns/sci-fi-handgun-225160
4. Drag the prefab **ScifiHandGun_Baked_Maps** into the scene, parent it under **RightControllerAnchor** and resize it to a scale of 0.6

## Shooting
The goal of the game is to shoot the ghost. We already placed the gun and parented it to the right-hand controller. Now let's add some logic by creating a script **Gun**. This script is responsible for instantiating a bullet and adding a forward force. It has the following references:
* BulletPrefab: This is a prefab of the bullet. A small generic sphere with a **RigidBody** component is sufficient.
* FirePoint: Create an empty game object as a child of the gun and place it in front of the gun where a bullet usually spawns.

```csharp
using UnityEngine;
using UnityEngine.XR;

public class Gun : MonoBehaviour
{
    [Header("References")]
    [SerializeField] private GameObject _bulletPrefab;
    [SerializeField] private Transform _firePoint;

    [Header("Gun Settings")]
    [SerializeField] private float bulletSpeed = 30f;
    [SerializeField] private float bulletLifetime = 5f;
    [SerializeField] private float fireRate = 0.25f; // seconds between shots

    private InputDevice rightHand;
    private bool lastTriggerState = false;
    private float nextFireTime = 0f;

    void Start()
    {
        rightHand = InputDevices.GetDeviceAtXRNode(XRNode.RightHand);
    }

    void Update()
    {
        // Reacquire device if tracking was lost
        if (!rightHand.isValid)
            rightHand = InputDevices.GetDeviceAtXRNode(XRNode.RightHand);

        if (rightHand.TryGetFeatureValue(CommonUsages.triggerButton, out bool currentTriggerState))
        {
            bool triggerDownThisFrame = currentTriggerState && !lastTriggerState;

            // Only fire if:
            // 1. Button was pressed THIS frame
            // 2. Fire rate cooldown passed
            if (triggerDownThisFrame && Time.time >= nextFireTime)
            {
                nextFireTime = Time.time + fireRate;
                Shoot();
            }

            lastTriggerState = currentTriggerState;
        }
    }

    private void Shoot()
    {
        GameObject bullet = Instantiate(_bulletPrefab, _firePoint.position, _firePoint.rotation);
        Rigidbody rb = bullet.GetComponent<Rigidbody>();
        rb.linearVelocity = _firePoint.forward * bulletSpeed;
        Destroy(bullet, bulletLifetime);
    }
}
```

Next, we need to create a **Bullet** script that checks whether the bullet hits the ghost and loads scenes accordingly. Drag the script onto the Bullet prefab and make sure that on the collider component **Trigger** is checked.
```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class Bullet : MonoBehaviour
{

    private void OnTriggerEnter(Collider other)
    {
        if (other.tag == "Ghost")
        {
            if (SceneManager.GetActiveScene().buildIndex == 0 || SceneManager.GetActiveScene().buildIndex == 2)  // currently in menu
            {
                SceneManager.LoadScene(1);
            } 
            else if (SceneManager.GetActiveScene().buildIndex == 1) // hit ghost in main scene
            {
                PlayerPrefs.SetString("state", "Win");
                SceneManager.LoadScene(2);
            }
        }
    }
}

```

## Menu Scenes
In the beginning, the player will spawn in an introduction scene with text explaining the game. The player is prompted to shoot the ghost to start the game and become familiar with this mechanic. After shooting the ghost or being killed by it, the player will spawn another menu scene with a different text depending on the outcome. When creating the scenes, do not forget to add the scenes to scene management under **Edit > Build Profiles > Scene List > Add open Scenes**. 

<img width="788" alt="scenemanager" src="https://github.com/user-attachments/assets/6fe2206f-63aa-42d7-9417-437edee0816e" />

1. To create the menu scenes, add a canvas with rendermode **World Space** and a size of 0.002, with a panel as a child. 
1. Add text as a child of the panel and write the introduction to the game. 
1. If a prompt asks to import **TextMeshPro**, please do so. 
1. For the menu scene after playing the game (the player either won or lost), copy this scene. 
1. To modify the text depending on the current state, a script **MenuHandler** should be created and placed on the canvas of the menu scene text. By using **PlayerPrefs**, it is decided which text should be shown to the player. The PlayerPref **state** is set during the game depending on the outcome and survives scene changes.
```
using TMPro;
using UnityEngine;

public class MenuHandler : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI _text;  // text reference
    [TextArea] [SerializeField] private string _textWin;  // text that appears when winning
    [TextArea] [SerializeField] private string _textLoose;  // text that appears when loosing
    private string _currentState;
    
    private void Start()
    {
        _currentState = PlayerPrefs.GetString("state");
        
        switch (_currentState)
        {
            case "Win":
                _text.text = _textWin;
                break;
            case "Loose":
                _text.text = _textLoose;
                break;
        }
    }
}
```
<img width="827" alt="Screenshot 2026-01-26 212112" src="https://github.com/user-attachments/assets/e57f1373-ac70-40bb-90ae-d29bf85ebcd7" />

## NavMesh
The aim of the navmesh system is to create a random path for the ghost. It would also be sufficient to just calculate a random point and move the agent via code by changing the position values of the transform component. However, using a NavMeshAgent ensures that the ghost follows a valid, continuous path within the navigable area, producing smoother and more realistic movement, especially when following the player. It also allows the system to scale easily if obstacles or more complex environments are introduced later. With the current setup of the plane, it might be a bit overkill, but this allows the system to scale better for more complex scenarios.
1. Create a plane with a size of 20. Place it at a height of 10 so it does not interfere with the game objects at ground level. 
1. Add a **NavMeshSurface** component. Make sure that no collider intersects with the plane. Then hit the button **Bake**. In scene view, you should see the navmesh as a blue surface.

<img width="959" alt="navmeshsurface" src="https://github.com/user-attachments/assets/4bb06c11-0252-4ef8-b2e7-928163f8fc98" />

3. Create a capsule and place it above the plane. This will be our navmesh agent for generating a random path for the ghost. 
4. Add a **NavMeshAgent** component and adjust the speed. 

<img width="427" alt="navmeshagent" src="https://github.com/user-attachments/assets/1820e39f-9f48-4c6b-853c-b1d90cb9ce75" />

Now we need a script that creates a random path for the agent. This Unity script controls an AI character that moves using a NavMeshAgent and either wanders randomly or follows the player. When the game starts, it ensures the object is placed on the NavMesh and immediately selects a random nearby destination within a defined radius. While wandering, the agent continuously picks new destinations once it reaches its current one. If the player is set as the target, the agent instead moves directly toward the player’s position while keeping its own vertical height. Random destinations are chosen from valid NavMesh positions, favoring points in front of the agent to create more natural movement. The script also allows switching between wandering behavior and player-following behavior at runtime.

```csharp
using UnityEngine;
using UnityEngine.AI;

[RequireComponent(typeof(NavMeshAgent))]
public class NavMeshWander : MonoBehaviour
{
    [SerializeField] private Transform _ghost;
    [SerializeField] private Transform _player;
    [SerializeField] private float _wanderRadius = 20f;
    [SerializeField] private float _waitTime = 1.0f;

    private NavMeshAgent _agent;
    private float _timer;
    private bool _playerIsTarget;

    void Awake()
    {
        _agent = GetComponent<NavMeshAgent>();
        _timer = _waitTime;
    }

    void Start()
    {
        NavMeshHit hit;
        if (NavMesh.SamplePosition(transform.position, out hit, 2f, NavMesh.AllAreas))
        {
            transform.position = hit.position;
        }
        PickNewDestination();
    }

    void Update()
    {
        if (_agent.remainingDistance <= _agent.stoppingDistance)
        {
           if(!_playerIsTarget) PickNewDestination();
        }

        if (_playerIsTarget)
        {
            _agent.SetDestination(new Vector3(_player.position.x, _ghost.position.y, _player.position.z));
        }
    }

    void PickNewDestination()
    {
        Vector3 target;

        if (TryGetRandomNavMeshPoint(_ghost.position, _wanderRadius, out target))
        {
            _agent.SetDestination(target);
        }
    }

    bool TryGetRandomNavMeshPoint(Vector3 center, float radius, out Vector3 result)
    {
        for (int i = 0; i < 20; i++) // more retries since constraint reduces valid points
        {
            // Pick random point around player
            Vector2 random = Random.insideUnitCircle * radius;
            Vector3 pos = new Vector3(
                center.x + random.x,
                center.y,
                center.z + random.y
            );

            // Snap to NavMesh
            if (NavMesh.SamplePosition(pos, out NavMeshHit hit, 2f, NavMesh.AllAreas))
            {
                Vector3 candidateDir = (hit.position - transform.position).normalized;
            
                // Check forward hemisphere
                float angle = Vector3.Angle(transform.forward, candidateDir);
                if (angle <= 90f || i > 12) // within 180° in front
                {
                    // Optional: reject tiny moves
                    if (Vector3.Distance(transform.position, hit.position) > 0.25f)
                    {
                        result = hit.position;
                        return true;
                    }
                }
            }
        }

        result = Vector3.zero;
        return false;
    }

    public void SetPlayerAsTarget(bool value)
    {
        _playerIsTarget = value;
        if(!_playerIsTarget) PickNewDestination();
    }

}
```

## Odors
In order to find the ghost, the player has to follow a trail of scent. This Unity script manages odor feedback between a player, a ghost, and the ghost’s recent movement path. It continuously records the ghost’s position as 2D points when it moves beyond a minimum distance and keeps only the most recent ones. Each frame, it checks how close the player is to the ghost and triggers different behaviors when entering a detection radius or a closer danger/visibility radius. When the ghost is nearby, the script activates right-side diffusion effects and can make the ghost visible and aggressive by targeting the player. It also checks whether the player is close to any of the ghost’s recent path points and triggers left-side diffusion effects in response. The NebulaManager will be explained at a later step. For testing purposes, a small sphere was attached to the left wrist that changes color in addition to changing the odor. This enables users to also experience the game without the odor device. 

```csharp
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class OdorAreaManager : MonoBehaviour
{

    [SerializeField] private float _recordDistance = 0.8f;
    [SerializeField] private float _pathDetectRadius = 0.8f;
    [SerializeField] private float _ghostDetectRadius = 2f;
    [SerializeField] private float _ghostVisibleRadius = 1.5f;
    [SerializeField] private float _deathRadius = 0.3f;
    [SerializeField] private Transform _player;
    [SerializeField] private Transform _ghost;
    [SerializeField] private Transform _sphere;
    [SerializeField] private NavMeshWander _navMeshWander;

    private Vector2 lastPoint;
    private bool isDiffusingL;
    private bool isDiffusingR;
    private bool isGhostVisible;
    private List<Vector2> pathPoints = new List<Vector2>();
    private List<GameObject> spheres = new List<GameObject>();
    
    void Start()
    {
        lastPoint = new Vector2(_ghost.position.x, _ghost.position.z);
        pathPoints.Add(lastPoint);
        _ghost.GetChild(0).gameObject.SetActive(false);
        _ghost.GetChild(1).gameObject.SetActive(false);
    }

    void Update()
    {
        if (Vector2.Distance(new Vector2(_ghost.position.x, _ghost.position.z), lastPoint) > _recordDistance)
        {
            lastPoint = new Vector2(_ghost.position.x, _ghost.position.z);
            pathPoints.Add(lastPoint);

            // Only for visualization and debugging purposes - dont forget to delete later
            GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            sphere.transform.position = new Vector3(lastPoint.x, 0, lastPoint.y);
            sphere.transform.localScale = new Vector3(0.2f, 0.2f, 0.2f);
            spheres.Add(sphere);
            if (pathPoints.Count > 20)
            {
                pathPoints.RemoveAt(0);
                Destroy(spheres[0]);
                spheres.RemoveAt(0);
            }
                
        }

        // distance to ghost
        if (Vector2.Distance(new Vector2(_player.position.x, _player.position.z),
                new Vector2(_ghost.position.x, _ghost.position.z)) < _ghostDetectRadius)
        {
            // danger zone
            if (Vector2.Distance(new Vector2(_player.position.x, _player.position.z),
                    new Vector2(_ghost.position.x, _ghost.position.z)) < _ghostVisibleRadius)
            {
                if (Vector2.Distance(new Vector2(_player.position.x, _player.position.z),
                        new Vector2(_ghost.position.x, _ghost.position.z)) < _deathRadius)
                {
                    // game over
                    PlayerPrefs.SetString("state", "Loose");
                    SceneManager.LoadScene(2);
                }
                
                if(!isGhostVisible)
                    SetGhostDangerZone(true);
            }
            else
            {
                if(isGhostVisible)
                    SetGhostDangerZone(false);
            }
            
            if(!isDiffusingR)
                SetGhostNearby(true);
            return;
        }

        if(isDiffusingR)
            SetGhostNearby(false);
        
        // distance to path
        foreach (Vector3 point in pathPoints)
        {
            if (Vector2.Distance(new Vector2(_player.position.x, _player.position.z), point) < _pathDetectRadius)
            {
                if(!isDiffusingL)
                    SetPathNearby(true);
                return;
            }
        }
        
        if(isDiffusingL)
            SetPathNearby(false);
        
    }
    
    private void SetPathNearby(bool isClose)
    {
        isDiffusingL = isClose;
        if (isClose)
        {
            NebulaManager.SendCommand("startLeftDiffusion");
            _sphere.GetComponent<MeshRenderer>().material.color = Color.yellow;
        }
        else
        {
            NebulaManager.SendCommand("stopLeftDiffusion");
            _sphere.GetComponent<MeshRenderer>().material.color = Color.gray;
        }
    }

    private void SetGhostNearby(bool isClose)
    {
        isDiffusingR = isClose;
        if (isClose)
        {
            NebulaManager.SendCommand("startRightDiffusion");
            _sphere.GetComponent<MeshRenderer>().material.color = Color.red;
        }
        else
        {
            NebulaManager.SendCommand("stopRightDiffusion");
            _sphere.GetComponent<MeshRenderer>().material.color = Color.gray;
        }
    }

    private void SetGhostDangerZone(bool isDangerZone)
    {
        isGhostVisible = isDangerZone;
        _ghost.GetChild(0).gameObject.SetActive(isDangerZone);
        _ghost.GetChild(1).gameObject.SetActive(isDangerZone);
        _navMeshWander.SetPlayerAsTarget(isDangerZone);
    }

}

```

# Odor device
The device responsible for emitting the odors was originally developed by: https://github.com/liris-xr/Nebula-Core?tab=readme-ov-file. Since there are not many instructions on the repository, step-by-step instructions will be given here.

## 3D printing
To print the parts, use **Nebula-Complete.stl**. Make sure to include a second tube + holding for the odors since there is only one side in this file. This can be done in Blender or any other 3d software. When printing, use either PETG for humidity resistance, or you can also use PLA. Avoid using ABS because it could cause skin irritation.

<img width="560" alt="cad" src="https://github.com/user-attachments/assets/2246bd16-c9cf-499e-92c2-d376115a0901" />

## Components
This is a list of the components you need:
* 1 x Arduino nano every (ref: ABX00033)
* 2 x Seed studio - Atomizer (ref: 101020090)
* 1 x Sunon - Extraction fan (ref: MF40100V2-1000U-A99)
* 1 x Sunon - Input fan (ref: MF25060V2-1000U-A99)
* 1 x Transistor NPN (ref: BD139)
* Cotton for aroma diffuser (diameter 8mm)
* 1 x odor for path following
* 1 x odor for getting close
* Wires
* Heat-shrinking tubing

## Wiring and Assembly
A wiring diagram is provided by the original developers under **electronic_wiring_diagram.pdf**. Before you begin, use the screws to securely attach the fans to the 3D-printed parts. Additionally, bring the atomizers to the right position by placing them into the 3d printed tubes. Ensure the cables are positioned on the side with the small hole at the end.
 
1. Solder together the **VCC** pins of GroveTransformer1 and GroveTransformer2, the red wire of the Extraction Fan (2), and an additional wire that will connect to the Arduino’s **+5 V** pin.
1. Connect the **EN** pin of GroveTransformer1 to **D5** on the Arduino.
1. Connect the **EN** pin of GroveTransformer2 to **D6** on the Arduino.
1. Connect the red wire of the front fan **(1)** to **A0** on the Arduino.
1. Connect the black wire of the Extraction Fan **(1)** to the collector **(2)** of the transistor.
1. Connect the base **(3)** of the transistor to **D9** on the Arduino.
1. Solder together all **GND** pins, along with an additional wire that will connect to the Arduino’s **GND** pin.

Place the Arduino and the transistor into the left chamber, aligning the Arduino’s USB port with the opening in the 3D-printed part. Ensure the transistor does not come into contact with any metallic components on the Arduino.

<img width="800" alt="device" src="https://github.com/user-attachments/assets/959965ac-d567-44f2-aba8-6de74f8a0847" />

In case you want to test the wiring, which is highly recommended since soldering was done multiple times, the following script can be used to test the setup. It loops through all the components and activates them one by one. The fans are easy to see if they work or not; the atomizers make a low volume high pitch sound when active. Upload the code to the Arduino using an appropriate tool like Arduino IDE. 
1. Connect the Arduino to your PC via cable and configure the right board by downloading **Arduino (mega)AVR Boards** and selecting **Arduino Nano Every**. 
1. Complete the setup by choosing the right COM (this depends on where you plugged in the cable). 
1. After that, press the **Upload** button. 

```cpp
// ===== PIN DEFINITIONS =====
const int ATOMIZER_FAN_PIN   = A0;
const int EXTRACTION_FAN_PIN = 9;
const int ATOMIZER_RIGHT_PIN = 6;
const int ATOMIZER_LEFT_PIN  = 5;

const int FULL_SPEED = 255;
const unsigned long STEP_TIME = 3000; // ms

void allOff()
{
  analogWrite(ATOMIZER_FAN_PIN, 0);
  analogWrite(EXTRACTION_FAN_PIN, 0);
  digitalWrite(ATOMIZER_LEFT_PIN, LOW);
  digitalWrite(ATOMIZER_RIGHT_PIN, LOW);
}

void setup()
{
  pinMode(ATOMIZER_FAN_PIN, OUTPUT);
  pinMode(EXTRACTION_FAN_PIN, OUTPUT);
  pinMode(ATOMIZER_LEFT_PIN, OUTPUT);
  pinMode(ATOMIZER_RIGHT_PIN, OUTPUT);

  Serial.begin(115200);
  while (!Serial) {}

  Serial.println("=== NEBULA HARDWARE TEST ===");
  allOff();
}

void loop()
{
  // 1. All OFF
  Serial.println("TEST 1: ALL OFF");
  allOff();
  delay(STEP_TIME);

  // 2. Atomizer fan
  Serial.println("TEST 2: ATOMIZER FAN ON");
  allOff();
  analogWrite(ATOMIZER_FAN_PIN, FULL_SPEED);
  delay(STEP_TIME);

  // 3. Left atomizer
  Serial.println("TEST 3: LEFT ATOMIZER ON");
  allOff();
  digitalWrite(ATOMIZER_LEFT_PIN, HIGH);
  delay(STEP_TIME);

  // 4. Right atomizer
  Serial.println("TEST 4: RIGHT ATOMIZER ON");
  allOff();
  digitalWrite(ATOMIZER_RIGHT_PIN, HIGH);
  delay(STEP_TIME);

  // 5. Both atomizers
  Serial.println("TEST 5: BOTH ATOMIZERS ON");
  allOff();
  
  digitalWrite(ATOMIZER_LEFT_PIN, HIGH);
  digitalWrite(ATOMIZER_RIGHT_PIN, HIGH);
  delay(STEP_TIME);

  // 6. Extraction fan
  Serial.println("TEST 6: EXTRACTION FAN ON");
  allOff();
  analogWrite(EXTRACTION_FAN_PIN, FULL_SPEED);
  delay(STEP_TIME);
}
```

## Arduino Code
The following code is provided by the original developers of the odor device. This Arduino sketch controls a device with left and right atomizers, an atomization fan, and an extraction fan using a simple state machine. It listens for serial commands (like L, R, S, E, etc.) to switch between modes such as left/right/both atomization, fanless atomization, air extraction, or fully off. During atomization, each side is driven by a software-generated square wave with configurable period and duty cycle, which limits continuous exposure and counts the number of atomization pulses. When atomization stops, the extraction fan automatically runs for a short, fixed duration to clear residual air. In each loop iteration, the code updates the active atomization signals and sets the appropriate pins and fan speeds based on the current mode. Upload the sketch as we did with the test sketch.

```cpp
enum Mode
{
  OFF,
  ATOMIZE_LEFT,
  ATOMIZE_RIGHT,
  ATOMIZE_BOTH,
  EXTRACT_AIR,
  FANLESS_ATOMIZE_BOTH,
};

const int ATOMIZER_FAN_PIN = A0;
const int EXTRACTION_FAN_PIN = 9;
const int ATOMIZER_RIGHT_PIN = 6;
const int ATOMIZER_LEFT_PIN = 5;

const int ATOMIZATION_FAN_SPEED = 255;
const int EXTRACTION_FAN_SPEED = 255;

/**
 * @brief When stopping the atomization, the extraction fan runs for a few seconds. This constant determines for how long it will run.
 */
const long EXTRACTION_DURATION = 4000; // ms

/**
 * @brief Square signal definition for the left atomisation
 */
int atomization_period_l = 1000;   // ms
int atomization_duty_cycle_l = 50; // in %
/**
 * @brief Square signal definition for the right atomisation
 */
int atomization_period_r = 1000;   // ms
int atomization_duty_cycle_r = 50; // in %

/**
 * @brief Atomization square signal used for activation.
 * Prevent a long atomization of volatile product to the nose of the participant
 */
bool atomization_sq_sig_l = false;
bool atomization_sq_sig_r = false;

/**
 * @brief Keeps track of when the extraction fan started after stopping atomizing.
 * Used to stop the extraction fan after the duration is expired.
 */
long extraction_fan_start_time = -1;

long atomizations_counter_l = 0;
long atomizations_counter_r = 0;
long last_atomization_update_l = 0;
long last_atomization_update_r = 0;
bool atomize_left = false;
bool atomize_right = false;


enum Mode current_mode = OFF;

void setup()
{
  pinMode(ATOMIZER_LEFT_PIN, OUTPUT);
  pinMode(ATOMIZER_RIGHT_PIN, OUTPUT);
  pinMode(ATOMIZER_FAN_PIN, OUTPUT);
  pinMode(EXTRACTION_FAN_PIN, OUTPUT);
  Serial.begin(115200); // Open COM PORT => WARNING : if NANO EVERY think to enable DTR while opening COM port on Unity!!
  while (!Serial) {
      ;
  }
  Serial.println("Nebula");
}

void update_left_atomization()
{
  long duration_l = atomization_sq_sig_l ? (atomization_duty_cycle_l / 100.0 * atomization_period_l) : (atomization_period_l - atomization_duty_cycle_l / 100.0 * atomization_period_l);


  // Toggle atomisation every period
  if (millis() - last_atomization_update_l >= duration_l)
  {
    last_atomization_update_l = millis();
    atomization_sq_sig_l = !atomization_sq_sig_l;

    if (atomization_sq_sig_l)
    {
      atomizations_counter_l++;
      Serial.print("Number of left atomizations ");
      Serial.println(atomizations_counter_l);
    }
  }
}

void update_right_atomization()
{
  long duration_r = atomization_sq_sig_r ? (atomization_duty_cycle_r / 100.0 * atomization_period_r) : (atomization_period_r - atomization_duty_cycle_r / 100.0 * atomization_period_r);

  // Toggle atomisation every period
  if (millis() - last_atomization_update_r >= duration_r)
  {
    last_atomization_update_r = millis();
    atomization_sq_sig_r = !atomization_sq_sig_r;

    if (atomization_sq_sig_r)
    {
      atomizations_counter_r++;
      Serial.print("Number of right atomizations ");
      Serial.println(atomizations_counter_r);
    }
  }
}


void reset_atomization_counter_l()
{
  atomizations_counter_l = 0;
}

void reset_atomization_counter_r()
{
  atomizations_counter_r = 0;
}

void loop()
{
  String serialReceived;
  char cmdChar;
  String args;

  while (Serial.available() > 0)
  {
    serialReceived = Serial.readStringUntil('\n');
    Serial.print("Received `");
    Serial.print(serialReceived);
    Serial.println("`");
    cmdChar = serialReceived.charAt(0);
    args = serialReceived.substring(1);

    switch (cmdChar)
    {
    case 'L':
      Serial.println("Left atomization");

      if (current_mode == ATOMIZE_RIGHT)
      {
        current_mode = ATOMIZE_BOTH;
      }
      else
      {
        current_mode = ATOMIZE_LEFT;
      }

      break;
    case 'R':
      Serial.println("Right atomization");

      if (current_mode == ATOMIZE_LEFT)
      {
        current_mode = ATOMIZE_BOTH;
      }
      else
      {
        current_mode = ATOMIZE_RIGHT;
      }

      break;
    case 'l':
      Serial.println("Stop left atomization");

      if (current_mode == ATOMIZE_BOTH)
      {
        current_mode = ATOMIZE_RIGHT;
      }
      else if (current_mode == ATOMIZE_LEFT)
      {
        extraction_fan_start_time = millis();
        current_mode = OFF;
      }

      break;
    case 'r':
      Serial.println("Stop right atomization");

      if (current_mode == ATOMIZE_BOTH)
      {
        current_mode = ATOMIZE_LEFT;
      }
      else if (current_mode == ATOMIZE_RIGHT)
      {
        extraction_fan_start_time = millis();
        current_mode = OFF;
      }

      break;
    case 'F':
      Serial.println("Fanless atomization");
      current_mode = FANLESS_ATOMIZE_BOTH;
      break;
    case 'E':
      Serial.println("Extracting air");
      current_mode = EXTRACT_AIR;
      break;
    case 'S':
      Serial.println("Stopped atomization");

      // If previous mode was atomizing, extract air for a few seconds to clean up the air chamber
      if (current_mode == ATOMIZE_LEFT || current_mode == ATOMIZE_RIGHT || current_mode == ATOMIZE_BOTH)
      {
        extraction_fan_start_time = millis();
      }
      current_mode = OFF;
      break;
    case 'C':
      if (sscanf(args.c_str(), "%d;%d", &atomization_period_l, &atomization_duty_cycle_l) == 2)
      {
        Serial.println("Set atomization left configuration to period=" + String(atomization_period_l) + "ms, duty cycle=" + String(atomization_duty_cycle_l) + "%");
      }
      else
      {
        Serial.println("Invalid arguments, expecting command formatted as `CX;Y` with X the atomization period (ms) and Y the duty cycle (%)");
      }
      break;
    case 'D':
      if (sscanf(args.c_str(), "%d;%d", &atomization_period_r, &atomization_duty_cycle_r) == 2)
      {
        Serial.println("Set atomization right configuration to period=" + String(atomization_period_r) + "ms, duty cycle=" + String(atomization_duty_cycle_r) + "%");
      }
      else
      {
        Serial.println("Invalid arguments, expecting command formatted as `DX;Y` with X the atomization period (ms) and Y the duty cycle (%)");
      }
      break;
    default:
      Serial.println("Unknown command");
      break;
    }
  }

  switch (current_mode)
  {
  case ATOMIZE_LEFT:
    update_left_atomization();
    analogWrite(ATOMIZER_FAN_PIN, ATOMIZATION_FAN_SPEED);
    digitalWrite(ATOMIZER_LEFT_PIN, atomization_sq_sig_l ? HIGH : LOW);
    digitalWrite(ATOMIZER_RIGHT_PIN, 0);
    analogWrite(EXTRACTION_FAN_PIN, 0);
    break;
  case ATOMIZE_RIGHT:
    update_right_atomization();
    analogWrite(ATOMIZER_FAN_PIN, ATOMIZATION_FAN_SPEED);
    digitalWrite(ATOMIZER_LEFT_PIN, 0);
    digitalWrite(ATOMIZER_RIGHT_PIN, atomization_sq_sig_r ? HIGH : LOW);
    analogWrite(EXTRACTION_FAN_PIN, 0);
    break;
  case ATOMIZE_BOTH:
    update_left_atomization();
    update_right_atomization();
    analogWrite(ATOMIZER_FAN_PIN, ATOMIZATION_FAN_SPEED);
    digitalWrite(ATOMIZER_LEFT_PIN, atomization_sq_sig_l ? HIGH : LOW);
    digitalWrite(ATOMIZER_RIGHT_PIN, atomization_sq_sig_r ? HIGH : LOW);
    analogWrite(EXTRACTION_FAN_PIN, 0);
    break;
  case EXTRACT_AIR:
    reset_atomization_counter_l();
    reset_atomization_counter_r();
    analogWrite(ATOMIZER_FAN_PIN, ATOMIZATION_FAN_SPEED);
    digitalWrite(ATOMIZER_LEFT_PIN, LOW);
    digitalWrite(ATOMIZER_RIGHT_PIN, LOW);
    analogWrite(EXTRACTION_FAN_PIN, EXTRACTION_FAN_SPEED);
    break;
  case FANLESS_ATOMIZE_BOTH:
    update_left_atomization();
    update_right_atomization();
    analogWrite(ATOMIZER_FAN_PIN, 0);
    digitalWrite(ATOMIZER_LEFT_PIN, HIGH);
    digitalWrite(ATOMIZER_RIGHT_PIN, HIGH);
    analogWrite(EXTRACTION_FAN_PIN, 0);
    break;
  default: // OFF
    reset_atomization_counter_l();
    reset_atomization_counter_r();
    analogWrite(ATOMIZER_FAN_PIN, ATOMIZATION_FAN_SPEED);
    digitalWrite(ATOMIZER_LEFT_PIN, LOW);
    digitalWrite(ATOMIZER_RIGHT_PIN, LOW);

    // extraction_fan_start_time != -1 is used to prevent activating the fan on boot

    if (extraction_fan_start_time != -1 && millis() - extraction_fan_start_time <= EXTRACTION_DURATION)
    {
      analogWrite(EXTRACTION_FAN_PIN, EXTRACTION_FAN_SPEED);
    }
    else
    {
      analogWrite(EXTRACTION_FAN_PIN, 0);
    }

    break;
  }
}
```
<img width="800" alt="odor_device" src="https://github.com/user-attachments/assets/12d0f538-f2a3-4f7a-a267-e4bb3facfd16" />
<img width="800" alt="odor_device_fans" src="https://github.com/user-attachments/assets/08490fb7-a72a-4276-9c60-1b25b5a9515e" />
<img width="800" alt="odor_device_side" src="https://github.com/user-attachments/assets/11f467eb-a69f-4600-96ab-3ce9807902eb" />

## Unity
To integrate the odor diffusion into Unity, download the latest Unity package from the release section: https://github.com/liris-xr/Nebula-Core/releases. 
Import it to Unity; this will give you three five scripts. **NebulaManager** is the most important one and will be called by our own **OdorAreaManager** script for changing to odors settings. It can run both on Windows and Android builds. This script primarily manages communication between a Unity application and a Nebula hardware device. On Windows platforms, it searches for the correct serial port by sending a handshake string (“Nebula”) to each available COM port and checking for a matching response. Once the correct port is found (or manually specified - I would recommend manually entering the name of the port in the inspector), it opens a serial connection with defined parameters such as baud rate, parity, and timeouts. A dedicated background thread is then started to continuously read incoming serial data without blocking the Unity main thread. Incoming messages are read line by line and can be logged for debugging when listener mode is enabled. The SendCommand method provides a unified way to control the Nebula device from Unity. High-level command strings (for example, starting or stopping left or right diffusion) are mapped to single-character codes expected by the device firmware. These encoded commands are sent over the serial port on Windows, or forwarded to an Android Java plugin when running on Quest or Android devices. The script abstracts away platform differences so the same Unity code can trigger hardware actions regardless of the target platform. On application shutdown, it sends a final stop command and cleanly closes the communication channel to ensure the device is left in a safe state.

```csharp
using System;
using UnityEngine;
using System.ComponentModel;
#if (!UNITY_ANDROID && UNITY_EDITOR_WIN || UNITY_STANDALONE_WIN)
using System.IO.Ports;
#endif
using System.Threading;

public class NebulaManager : MonoBehaviour
{
#if (!UNITY_ANDROID && UNITY_EDITOR_WIN || UNITY_STANDALONE_WIN)
    public static SerialPort nebulaSerial;
#endif
    public static Thread thread;
    public static float playerHeadRadius = 0.3f;

    public bool useListener;
    public bool useNebulaGUI = true;
    public GameObject playerHead;

    [SerializeField] private int baudRate = 115200;
    //By default the correct port is defined automaticaly by using a single handshake (FindPort method)
    //You can manually provide the correct port using the bool and the string bellow 
    [SerializeField] private bool defineManuallyCOMPort = false;
    [SerializeField] private string NebulaPort = "";

#if (UNITY_ANDROID)
    static AndroidJavaObject _pluginInstance;
    [HideInInspector]
#endif

    private void Awake()
    {
#if (UNITY_ANDROID)
            InitializePlugin("fr.enise.unitymaoplugin.MAOPlugin"); //We use an Android ARchive (AAR) to handle the communication between a Quest and the MAO
#elif (UNITY_EDITOR || UNITY_STANDALONE_WIN)
        if (useNebulaGUI) InitializeGUI();

        if (!defineManuallyCOMPort) NebulaPort = FindPort("Nebula");
        try
        {
            nebulaSerial = new SerialPort(NebulaPort, baudRate)
            {
                Parity = Parity.None,
                StopBits = StopBits.One,
                DataBits = 8,
                DtrEnable = true,
                ReadTimeout = 200,
                WriteTimeout = 200
            };
            nebulaSerial.Open();
            thread = new Thread(ThreadLoop);
            thread.Start();
        }
        catch (Exception)
        {
            Debug.LogError("Nebula is not detected : check serial ports");
        }
#endif
        SphereCollider HeadCollider = playerHead.AddComponent<SphereCollider>();
        HeadCollider.radius = playerHeadRadius;
        HeadCollider.isTrigger = true;
    }
    //#endif

    //Method looking for Nebula, we are checking in each serial port if we have the necessary handshake => here "Nebula"
#if (!UNITY_ANDROID && UNITY_EDITOR_WIN || UNITY_STANDALONE_WIN)
    private string FindPort(string handShake)
    {
        string[] portList = SerialPort.GetPortNames();
        foreach (string port in portList)
        {
            if (port != "COM1")
            {
                try
                {
                    SerialPort currentPort = new SerialPort(port, baudRate)
                    {
                        Parity = Parity.None,
                        StopBits = StopBits.One,
                        DataBits = 8,
                        DtrEnable = true,
                        ReadTimeout = 200,
                        WriteTimeout = 200
                    };
                    if (!currentPort.IsOpen)
                    {
                        currentPort.Open();
                        currentPort.WriteLine(handShake);
                        string received = currentPort.ReadLine();
                        currentPort.Close();
                        if (received.Equals(handShake))
                        {
                            Debug.Log("Nebula found on " + port);
                            return port;
                        }
                    }
                }
                catch (Exception) {   }
            }

        }
        return null;
    }

    private void ThreadLoop()
    {
        while (true)
        {
            if (nebulaSerial.BytesToRead > 0)
            {
                try
                {
                    string data = nebulaSerial.ReadTo("\n"); 
                    if (useListener) Debug.Log(data);
                }
                catch (Exception) { }
            }
        }
    }

    public void InitializeGUI()
    {
        gameObject.AddComponent<NebulaGUI>();
    }

#endif
#if (UNITY_ANDROID)
    //Plugin initializer used when scene is built on Quest. Mandatory to use the java android library
    static bool InitializePlugin(string pluginName)
    {
        var pluginClass = new AndroidJavaClass("fr.enise.unitynebulaplugin.NebulaPlugin");

        AndroidJavaClass unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer");
        AndroidJavaObject activity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity");
        AndroidJavaObject context = activity.Call<AndroidJavaObject>("getApplicationContext");

        _pluginInstance = pluginClass.CallStatic<AndroidJavaObject>("InitializePlugin", context, new NebulaPluginCallBack());
        Debug.Log("Plugin initialized !");
//We add an extra delay to be sure that the serial port is correctly opened : might casue issues if we remove it
        Thread.Sleep(2000);

        return true;
    }
#endif

    public static void SendCommand(string command)
    {
        string data = "";
#if (UNITY_ANDROID)
        if (_pluginInstance != null)
        {
            _pluginInstance.Call("SendMessage", command + "\n");
            Debug.Log("Sending " + command);
        }

#elif (UNITY_EDITOR || UNITY_STANDALONE_WIN)
        switch (command)
        {
            case "startLeftDiffusion":
                data = "L";
                break;
            case "startRightDiffusion":
                data = "R";
                break;
            case "stopLeftDiffusion":
                data = "l";
                break;
            case "stopRightDiffusion":
                data = "r";
                break;
            case "stop":
                data = "S";
                break;
            default:
                data = command;
                break;
            }
        try
        {
            nebulaSerial.Write(data + "\n");
        }

        catch (Exception) { }
#endif
    }

    private void OnApplicationQuit()
    {
        StopAllCoroutines();
#if (!UNITY_ANDROID && UNITY_EDITOR_WIN || UNITY_STANDALONE_WIN)
        try
        {
            //Send stop value Nebula
            NebulaManager.SendCommand("stop");
            Thread.Sleep(200);
            NebulaManager.thread.Abort();
            NebulaManager.nebulaSerial.Close();
        }
        catch (Exception) { }

#endif
    }
}

```

# Finishing

Now we can build the app and run it on the Quest. 
1. Under **File > Build Profiles** go to **Android** and click the button **Switch Platform**
1. Set **Device** to **Quest 3**. 
1. Go to **Edit > Project Settings XR Plug-in Management** and make sure to enable **OpenYR under Android** and enable both **Meta Quest Feature Group** and **Meta XR Feature Group**
1. Then go to **Meta XR** for the **Project Setup Tool** and fix all errors in the Android tab (usually **fix all** is enough to get rid of them).
1. Select **Edit > Build and Run**. 
1. Put cotton with the selected odors in the scent chambers.
1. Connect the odor device with the Meta Quest 3. 
1. Secure the odor device by using the openings on the side to strap it with a band to the HMD.

## Common issues and Troubleshooting

**Heatset not detected in Unity**
* Make sure Meta Horizon Link is set as the active runtime in the PC app. 
* Restart Unity, Meta Horizon Link and the headset after enabling developer mode.
* If using a cable, prefer a USB 3.0 port directly on the motherboard.

**Passthrough not visible**
* Verify that Passthrough Support is set to Supported or Required in OVRManager.
* Check that the OVRPassthroughLayer Placement is set to Underlay.
* Ensure the Skybox Material is set to None in Lighting settings.
* Confirm that Passthrough via Meta Horizon Link is enabled in the PC app (Developer tab).

**NavMesh not moving**
* Make sure the NavMeshSurface was baked successfully and appears blue in Scene View.
* Ensure the agent is placed on the NavMesh.
* Check that no colliders intersect with the NavMesh plane.
* Verify that the NavMeshAgent radius and height fit within the baked surface.

**Bullets not hitting the ghost**
* Confirm that the ghost has a Collider component.
* Confirm that the bullet collider is set to Is Trigger.
* Confirm that the ghost GameObject has the tag "Ghost".
* Make sure the bullet prefab contains a Rigidbody and is not marked as kinematic.
* Make sure that you use the new input system.

**Scene transitions not working**
* Double-check that all scenes are added to Build Profiles > Scene List in the correct order.
* Verify scene indices match the logic in the Bullet script.
* Make sure that the menu scene is the first scene. 

**Device not responding in Unity**
* Check that the COM port is correct. It is better to manually enter it.
* Close Arduino IDE Serial Monitor before running Unity (only one app can use the port).
* On Windows, verify the baud rate is 115200 on both sides.

**Weak or delayed odor diffusion**
* Replace cotton regularly; saturated cotton reduces diffusion efficiency.
* Reduce the atomization period or increase the duty cycle cautiously in the Arduino code
* Check airflow direction of both fans (input vs extraction).
* Make sure tubes are airtight and properly aligned with atomizers.

**Performance & Optimization**
* Limit the number of recorded path points if performance drops (e.g., reduce from 20 to 10).
* Increase the distance between point recordings. 
* Remove debug spheres once testing is finished.

## Safety notes
* Avoid prolonged continuous atomization to prevent irritation.
* Mind the type of odors you use and that they are safe for inhalation (use skin-safe, non-toxic aromas only.)
* Always test odors at low intensity before extended sessions.
* Clean the device regularly to prevent residue buildup.

## Odor suggestions
For the odor design, choose two clearly distinguishable scents that are safe to inhale and intended for aroma diffusers. A light, neutral odor (such as pine or a cold, fresh note) works well for path-following and should feel subtle, distant, and slightly unnatural. The danger odor should be sharper and slightly unsettling; smoky or metallic-like notes can create tension without being overpowering. Keep diffusion short and pulsed to avoid saturation and prolonged exposure. The goal is to make the player sense the threat before they see it, without causing discomfort.

## Insights

https://github.com/user-attachments/assets/aa279b9c-40ef-4a52-85f2-9815cd4943ba

_Disclaimer: Due to the low outdoor temperatures in Trondheim this January (−10°C and below), the clips were filmed indoors, as such conditions are not safe for the Meta Quest 3. The room size is not ideal, but it should show the idea._




