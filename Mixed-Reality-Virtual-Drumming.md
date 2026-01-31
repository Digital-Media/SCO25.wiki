## Project Overview & Goals

This guide documents the creation of a **Virtual Drumming application** for Meta Quest 2 and 3 using Unity. The primary goal of this project is to leverage **Mixed Reality (Passthrough)** to create a versatile drumming environment. Users can spawn virtual drums into their real-world surroundings using intuitive hand gestures.

### Core Concepts
*   **Augmented Practice:** The application is designed to be overlayed onto **physical drums** (e.g., practice pads or a real kit). This allows for visual feedback during practice. While currently a prototype, the project can be easily extended to include features such as displaying musical notation or validating rhythmic accuracy against a backing track.
*   **Virtual Playback:** In the absence of physical drums, the application functions as a standalone virtual instrument, triggering high-quality audio samples upon collision.
*   **Hand-Tracked Physics:** Instead of using controllers, the app utilizes the user's **real hands**. It estimates the position of virtual drumsticks based on the user's wrist orientation. While this approach primarily captures wrist-driven strokes (and may not fully capture complex finger techniques), it provides a lightweight and immersive experience sufficient for basic to intermediate playing.

### Interaction Design
The user interface avoids traditional menus in favor of spatial gestures:
*   **Spawning:** Pinch with both hands and pull apart to create a drum of a specific size.
*   **Configuration:** Hovering over a drum opens a contextual UI.
*   **Selection:** A **swipe motion** with the right hand cycles through different drum types (Snare, Tom, Cymbal, etc.).
*   **Closing UI:** Holding an **"Open Hand"** gesture with both hands closes the menu.
*   **Deletion:** Holding a **"Fist"** gesture with both hands deletes the currently selected drum.

## 1. Prerequisites & Project Setup

### Hardware
*   **Headset:** Meta Quest 2 or Meta Quest 3.
*   **PC Connection:** Meta Horizon Link App (Air Link or Cable) is required for Play Mode testing with Passthrough.

### Unity Environment
*   **Template:** Unity Universal 3D (URP).
*   **Platform:** Switch Build Target to **Android**.

### Packages & SDKs
Install the following from the Unity Asset Store or Package Manager:
1.  **Meta XR Core SDK**
2.  **Meta XR Interaction SDK**
3.  **Meta XR SDK Essentials**

### XR Configuration
1.  Go to **Edit > Project Settings > XR Plug-in Management**.
2.  Select the **Android** tab and check **OpenXR**.
3.  Under OpenXR "Interaction Profiles", ensure **Meta Quest Touch Profile** and **Oculus Touch Controller Profile** (or Hand Interaction profiles) are added if needed, though for this project we rely heavily on **OVRPlugin** features integrated via the Meta XR Feature Group.
4.  In the **OpenXR** settings, enable the **Meta XR Feature Group**.
5.  **Auto-Fixes:** Allow the Meta XR setup tool to apply automatic fixes (Project Validation) for optimal performance and compatibility.

### Scene & Camera Setup
Before configuring Passthrough, you need the basic rig in the scene.

1.  **OVRCameraRig:**
    *   This core component comes with the Meta XR package.
    *   In the Project window, search for `OVRCameraRig`. **Important:** Select **"All"** or **"Packages"** in the search filter, as it resides in the SDK packages, not your local Assets folder by default.
    *   Delete the default **Main Camera** from your scene.
    *   Drag the `OVRCameraRig` prefab into your scene.

2.  **Hand Visualization:**
    *   Search for `OVRHandPrefab` (again, ensure search scope is **"All"**).
    *   Expand `OVRCameraRig` > `TrackingSpace`.
    *   Drag the `OVRHandPrefab` onto the `LeftHandAnchor`.
    *   Drag another `OVRHandPrefab` onto the `RightHandAnchor`.
    *   **Configuration:**
        *   Select the left hand prefab: Set **Hand Type** to `Hand Left` and **Show State** to `Always`.
        *   Select the right hand prefab: Set **Hand Type** to `Hand Right` and **Show State** to `Always`.

### Passthrough Setup
To see the real world behind the drums:
1.  In the scene, locate the `OVRCameraRig`.
2.  Select the `OVRManager` component.
3.  Set **Passthrough Support** to **Supported**.
4.  Enable **Enable Passthrough**.
5.  On the `OVRCameraRig` > `TrackingSpace` > `CenterEyeAnchor` (Camera), set **Clear Flags** to **Solid Color** and the **Background** color to Black (0,0,0) with **0 Alpha** (Transparent), or utilize the `OVRPassthroughLayer` script component if using the newer composition methods.

---

## 2. Core Scripts & Prefab Implementation

Create the following C# scripts in your `Assets/_App` folder and follow the instructions to build the corresponding prefabs.

### A. Hand & Stick Tracking
These scripts map the position of the user's real hands to virtual drumsticks. To balance tracking accuracy with physical collisions, we use a **Ghost Stick** (purely for position calculation) which a **Physics Stick** (with a Rigidbody) then follows.

#### `HandStickEstimator.cs`
*Attached to the Hand Prefabs (Left/Right).* estimates where a drumstick would be held relative to the wrist.

```csharp
using UnityEngine;

public class HandStickEstimator : MonoBehaviour
{
    [Header("References")]
    public OVRSkeleton handSkeleton;   // The OVR Hand (Left or Right)
    public Transform virtualStick;     // The stick prefab we just made

    [Header("Calibration (Tweak these in Play Mode!)")]
    // Default: 5cm forward from wrist, 4cm up, angled slightly in
    public Vector3 gripOffset = new Vector3(0.04f, 0.03f, 0.05f);
    public Vector3 gripRotation = new Vector3(0, 0, 0);

    void Update()
    {
        // 1. Check if OVR is ready
        if (handSkeleton == null || !handSkeleton.IsInitialized) return;

        // 2. Find the Wrist Bone (The most stable anchor)
        // Note: We use "BindPoses" or the "Bones" list if populated
        if (handSkeleton.Bones.Count == 0) return;

        Transform wrist = handSkeleton.Bones[(int)OVRSkeleton.BoneId.Hand_WristRoot].Transform;

        // 3. Apply Position
        // We calculate the position relative to the wrist's local space
        // This ensures the stick follows your hand when you move/rotate
        virtualStick.position = wrist.TransformPoint(gripOffset);

        // 4. Apply Rotation
        // We combine the wrist's rotation with our manual offset
        virtualStick.rotation = wrist.rotation * Quaternion.Euler(gripRotation);
    }
}
```

#### `PhysicsSticks.cs`
*Attached to the Virtual Stick GameObjects.* Moves the sticks using physics (`Rigidbody`) to ensure proper collision detection with drums without passing through them (tunneling).

```csharp
using UnityEngine;

public class PhysicsStick : MonoBehaviour
{
    [Header("Target")]
    public Transform targetToFollow;

    [Header("Physics Settings")]
    // If true, we move the Center of Mass to the handle (0,0,0) instead of the stick center
    // This makes rotation feel much snappier.
    public bool fixCenterOfMass = true;

    public AudioClip woodClickSound;
    private AudioSource myAudio;
    private Rigidbody rb;

    private float lastHitTime = 0f;
    private float retriggerThreshold = 0.05f;

    void Start()
    {
        rb = GetComponent<Rigidbody>();

        // 1. Setup Rigidbody for "Instant" tracking
        rb.useGravity = false;
        rb.maxAngularVelocity = 100f; // Allow fast rotation

        // 2. Fix the Pivot Point (Crucial for drumsticks)
        if (fixCenterOfMass)
        {
            rb.centerOfMass = Vector3.zero; // Moves weight to the handle
        }

        // Setup Audio
        myAudio = gameObject.AddComponent<AudioSource>();
        myAudio.playOnAwake = false;
        myAudio.spatialBlend = 1.0f;
    }

    // We use FixedUpdate for all physics movement
    void FixedUpdate()
    {
        if (targetToFollow == null) return;

        // --- POSITION ---
        // Calculate the exact velocity needed to reach the target in THIS physics step
        Vector3 positionDifference = targetToFollow.position - rb.position;

        // Formula: Velocity = Distance / Time
        rb.linearVelocity = positionDifference / Time.fixedDeltaTime;

        // --- ROTATION ---
        // Calculate the rotation difference
        Quaternion rotationDifference = targetToFollow.rotation * Quaternion.Inverse(rb.rotation);
        rotationDifference.ToAngleAxis(out float angle, out Vector3 axis);

        // Fix the 360 degree wrap-around issue
        if (angle > 180f) angle -= 360f;

        // Apply angular velocity to rotate instantly
        if (Mathf.Abs(angle) > Mathf.Epsilon)
        {
            // Convert degrees to radians for the physics engine
            Vector3 angularVel = (axis * angle * Mathf.Deg2Rad) / Time.fixedDeltaTime;
            rb.angularVelocity = angularVel;
        }
    }

    void OnCollisionEnter(Collision other)
    {
        if (other.gameObject.CompareTag("Stick"))
        {
            // Check time instead of "isPlaying"
            if (Time.time - lastHitTime > retriggerThreshold)
            {
                if (woodClickSound != null)
                {
                    // Randomize pitch slightly for realism
                    myAudio.pitch = Random.Range(0.9f, 1.1f);
                    myAudio.PlayOneShot(woodClickSound, 0.4f);

                    // Update timestamp
                    lastHitTime = Time.time;
                }
            }
        }
    }
}
```

#### **Construction: Physics & Ghost Sticks**
To achieve responsive tracking while maintaining physical collisions (preventing sticks from passing through drums), we use a "Ghost Stick" architecture.

1.  **The Ghost Sticks:**
    *   Create an empty GameObject named `StickManager`.
    *   Add two child empty GameObjects: `LeftGhost` and `RightGhost`.
    *   These "ghosts" represent the ideal position of the sticks as calculated by the hand tracking, but they have no physics themselves.

2.  **The Physics Stick Prefab:**
    *   Create a Cylinder (Scale: X=0.015, Y=0.2, Z=0.015) OR better yet, an Empty GameObject with a child graphics object.
    *   **Recommendation:** Use an Empty GameObject as the root.
    *   Add a `Rigidbody`:
        *   **Mass:** 0.5
        *   **Use Gravity:** False
        *   **Is Kinematic:** False
        *   **Collision Detection:** Continuous Dynamic
        *   **Interpolate:** Interpolate
    *   Add a `CapsuleCollider`:
        *   **Center:** (0, 0, 0.2)
        *   **Radius:** 0.01
        *   **Height:** 0.4
        *   **Direction:** Z-Axis
    *   Add the `PhysicsStick` script.
    *   Set **Fix Center Of Mass** to `True`.
    *   Assign a `WoodClickSound` AudioClip.
    *   Set Tag to "Stick".

3.  **The Setup:**
    *   Place two instances of the **Physics Stick Prefab** in the scene.
    *   Assign `LeftGhost` as the **Target To Follow** for the left physics stick.
    *   Assign `RightGhost` as the **Target To Follow** for the right physics stick.

---

### B. Drum Creation & Management
This manager handles the "Double Pinch" gesture to spawn new drums in the scene.

#### `DrumCreationManager.cs`
*Attached to an empty GameObject in the scene (e.g., "DrumManager").*

```csharp
using UnityEngine;
using System.Collections.Generic;

/// <summary>
/// Manages the creation of drums using a two-hand pinch gesture.
/// Pinch with both hands to preview; release to spawn.
/// </summary>
public class DrumCreationManager : MonoBehaviour
{
    [Header("Hand References")]
    public OVRHand leftHand;
    public OVRHand rightHand;

    [Header("Prefabs")]
    [Tooltip("The drum prefab to spawn.")]
    public GameObject drumPrefab;
    [Tooltip("A transparent/ghost material for the preview.")]
    public Material previewMaterial;

    [Header("Settings")]
    public float minDrumSize = 0.1f;
    public float maxDrumSize = 1.0f;
    public float drumHeight = 0.015f; // Even slimmer profile (1.5cm)

    private GameObject currentPreview;
    private bool isPinching = false;

    void Start()
    {
        if (leftHand == null || rightHand == null)
        {
            Debug.LogError("DrumCreationManager: Hands are NOT assigned in the Inspector!");
        }
        else
        {
            Debug.Log("DrumCreationManager: Initialized with hands.");
        }

        if (drumPrefab == null)
        {
            Debug.LogError("DrumCreationManager: 'Drum Prefab' is NOT assigned in the Inspector! Spawning will fail.");
        }
    }

    void Update()
    {
        if (leftHand == null || rightHand == null) return;

        // Block spawning if a Drum UI is currently open
        if (DrumInteraction.activeInteraction != null)
        {
            if (isPinching)
            {
                // If we were previewing and then UI opened (rare but possible), cancel preview
                if (currentPreview != null) Destroy(currentPreview);
                isPinching = false;
            }
            return;
        }

        // Check pinch state
        bool leftPinch = leftHand.GetFingerIsPinching(OVRHand.HandFinger.Index);
        bool rightPinch = rightHand.GetFingerIsPinching(OVRHand.HandFinger.Index);
        bool nowPinching = leftPinch && rightPinch;

        if (nowPinching)
        {
            if (!isPinching)
            {
                Debug.Log("DrumCreationManager: Double Pinch STARTED!");
                StartPreview();
            }

            // Update Preview Transform
            UpdatePreview();
        }
        else
        {
            if (isPinching)
            {
                Debug.Log("DrumCreationManager: Double Pinch RELEASED. Attempting to spawn drum.");
                FinishSpawn();
            }
        }

        isPinching = nowPinching;
    }

    void StartPreview()
    {
        if (drumPrefab == null)
        {
            Debug.LogError("DrumCreationManager: Cannot Start Preview. Drum Prefab is NULL.");
            return;
        }

        // Instantiate a temporary preview
        currentPreview = Instantiate(drumPrefab);
        Debug.Log("DrumCreationManager: Preview Instantiated.");

        // Strip colliders/physics from preview if needed, or swap material
        // For simplicity, we just change the materials on MeshRenderers
        Renderer[] renderers = currentPreview.GetComponentsInChildren<Renderer>();
        foreach (var r in renderers)
        {
            if (previewMaterial != null) r.material = previewMaterial;
        }

        // Disable scripts that shouldn't run during preview (like Audio)
        var audio = currentPreview.GetComponentInChildren<AudioSource>();
        if (audio) audio.enabled = false;

        var logic = currentPreview.GetComponent<MonoBehaviour>(); // Generic disable
        if (logic) logic.enabled = false;
    }

        void UpdatePreview()
        {
            if (currentPreview == null) return;
    
            // 1. Calculate Positions
            Vector3 p1 = leftHand.PointerPose.position;
            Vector3 p2 = rightHand.PointerPose.position;
            Vector3 center = (p1 + p2) * 0.5f;
            float distance = Vector3.Distance(p1, p2);
    
            // 2. Set Scale (Diameter = distance, Height = fixed)
            float diameter = Mathf.Clamp(distance, minDrumSize, maxDrumSize);
            // A Unity Cylinder is 2 units tall. To get 'drumHeight', we scale by 'drumHeight / 2'
            float yScale = drumHeight * 0.5f; 
            currentPreview.transform.localScale = new Vector3(diameter, yScale, diameter);
    
            // 3. Set Rotation
            Vector3 rightDir = (p2 - p1).normalized;
            
            // NEW LOGIC: Use World Up (Vector3.up) as reference.
            // This ensures the drum surface is horizontal (0 degrees) by default.
            // Tilting occurs if you move one hand higher than the other (Roll).
            // Rotating hands (yaw) occurs if you move one hand forward/back.
            Vector3 refUp = Vector3.up;
    
            Vector3 forward = Vector3.Cross(rightDir, refUp).normalized;
            Vector3 finalUp = Vector3.Cross(forward, rightDir).normalized;
    
            if (forward != Vector3.zero && finalUp != Vector3.zero)
            {
                currentPreview.transform.rotation = Quaternion.LookRotation(forward, finalUp);
            }
    
            // 4. Set Position with OFFSET
            // Move down by half the fixed height
            float offsetAmount = drumHeight * 0.5f; 
            currentPreview.transform.position = center - (currentPreview.transform.up * offsetAmount);
        }
    void FinishSpawn()
    {
        if (currentPreview == null)
        {
            Debug.LogError("DrumCreationManager: Cannot Finish Spawn. 'currentPreview' is null.");
            return;
        }

        // Capture final transform data
        Vector3 finalPos = currentPreview.transform.position;
        Quaternion finalRot = currentPreview.transform.rotation;
        Vector3 finalScale = currentPreview.transform.localScale;

        // Destroy preview
        Destroy(currentPreview);

        // Spawn real drum
        if (drumPrefab != null)
        {
            GameObject newDrum = Instantiate(drumPrefab, finalPos, finalRot);
            newDrum.transform.localScale = finalScale;

            Debug.Log($"DrumCreationManager: SPAWNED DRUM at {finalPos} with Scale {finalScale}");

            // Add Interaction Component if not present
            var interaction = newDrum.GetComponent<DrumInteraction>();
            if (interaction == null)
            {
                interaction = newDrum.AddComponent<DrumInteraction>();
            }
            
            // Explicitly pass the hands we already know about!
            interaction.InjectHands(leftHand, rightHand);
        }
    }
}
```

### C. Drum Logic (Audio, Visuals & Interaction)

#### `DrumTrigger.cs`
*Attached to the Drum Prefab.* Detects hits from sticks, plays audio, and spawns the hit effect.

```csharp
using UnityEngine;

public class DrumTrigger : MonoBehaviour
{
    public AudioSource audioSource;
    public GameObject hitRingPrefab;

    // We use OnCollisionEnter instead of OnTriggerEnter
    // This happens when two solid objects hit each other
    private void OnCollisionEnter(Collision collision)
    {
        // 1. Check tag
        if (collision.gameObject.CompareTag("Stick"))
        {
            // 2. Calculate Volume based on how hard you hit
            // "relativeVelocity" tells us the impact speed
            float hitForce = collision.relativeVelocity.magnitude;

            // Map speed to volume (Clamp between 0 and 1)
            float volume = Mathf.Clamp(hitForce * 0.5f, 0.2f, 1.0f);

            PlaySound(volume);
            SpawnHitRing();
        }
    }

    void SpawnHitRing()
    {
        if (hitRingPrefab != null)
        {
            // Assume the drum is a standard cylinder (Pivot in center, Top at Local Y = 1)
            Vector3 spawnPos = transform.position + (transform.up * transform.localScale.y) + (transform.up * 0.01f);
            Quaternion spawnRot = transform.rotation; // Match drum rotation

            GameObject ring = Instantiate(hitRingPrefab, spawnPos, spawnRot);
            
            // Match the drum's width (X/Z scale). 
            Vector3 newScale = ring.transform.localScale;
            newScale.x = transform.localScale.x;
            newScale.z = transform.localScale.z;
            ring.transform.localScale = newScale;
        }
    }

    void PlaySound(float vol)
    {
        if (audioSource != null && audioSource.clip != null)
        {
            audioSource.pitch = Random.Range(0.95f, 1.05f);
            audioSource.PlayOneShot(audioSource.clip, vol);
        }
    }
}
```

#### `DrumInteraction.cs`
*Attached to the Drum Prefab.* Handles hover detection to show feedback and manages the opening of the configuration UI.

```csharp
using UnityEngine;

/// <summary>
/// Handles interaction with a spawned drum (opening UI).
/// Attach this to the Drum Prefab.
/// </summary>
public class DrumInteraction : MonoBehaviour
{
    [Header("Interaction Settings")]
    public float tapRadius = 0.1f;
    public float activationTime = 2.0f; 
    public LayerMask handLayer; 

    [Header("Visual Feedback")]
    public GameObject interactionFeedbackPrefab; 
    private GameObject currentFeedback;

    [Header("Drum Data")]
    public DrumTypeData[] availableTypes;
    private int currentTypeIndex = 0;

    [System.Serializable]
    public struct DrumTypeData
    {
        public string name;
        public Material material;
        public AudioClip sound;
    }

    [Header("UI Reference")]
    public GameObject uiPrefab; 
    private GameObject currentUI;
    
    // Static reference to ensure only one UI is open at a time
    public static DrumInteraction activeInteraction;

    private OVRHand rightHand; 
    private OVRHand leftHand;

    private float hoverTimer = 0f;
    private bool isHovering = false;

    public void InjectHands(OVRHand left, OVRHand right)
    {
        leftHand = left;
        rightHand = right;
        Debug.Log("DrumInteraction: Hands injected manually via Manager.");
    }

    void Start()
    {
        FindHands();
        
        // Default to first type
        if (availableTypes != null && availableTypes.Length > 0)
        {
            ApplyType(0);
        }
    }

    public void ApplyType(int index)
    {
        if (availableTypes == null || availableTypes.Length == 0) return;
        
        // Wrap index
        if (index < 0) index = availableTypes.Length - 1;
        if (index >= availableTypes.Length) index = 0;

        currentTypeIndex = index;
        var t = availableTypes[currentTypeIndex];
        SetType(t.material, t.sound);
    }

    public void CycleType(int direction)
    {
        ApplyType(currentTypeIndex + direction);
    }

    public DrumTypeData GetCurrentType()
    {
        if (availableTypes != null && availableTypes.Length > 0)
             return availableTypes[currentTypeIndex];
        return default;
    }

    void FindHands()
    {
        if (leftHand != null && rightHand != null) return;

        var hands = Object.FindObjectsByType<OVRHand>(FindObjectsSortMode.None);
        foreach (var h in hands)
        {
            var skel = h.GetComponent<OVRSkeleton>();
            if (skel == null) skel = h.GetComponentInChildren<OVRSkeleton>();

            if (skel != null)
            {
                if (skel.GetSkeletonType() == OVRSkeleton.SkeletonType.HandLeft) 
                    leftHand = h;
                else if (skel.GetSkeletonType() == OVRSkeleton.SkeletonType.HandRight) 
                    rightHand = h;
            }
        }
    }

    void Update()
    {
        if (currentUI != null)
        {
            // If UI is open, ensure hover is reset but allow a smooth fade-out (0.25s) 
            if (isHovering || currentFeedback != null) 
                ResetHover(0.25f);
            return; 
        }

        if (leftHand == null || rightHand == null) FindHands();

        // Check both hands
        bool rightHover = CheckHandHover(rightHand);
        bool leftHover = CheckHandHover(leftHand);

        if (rightHover || leftHover)
        {
            if (!isHovering)
            {
                isHovering = true;
                SpawnFeedback();
            }

            hoverTimer += Time.deltaTime;

            if (hoverTimer >= activationTime)
            {
                UpdateFeedback(1.0f); 
                OpenUI();
            }
            else
            {
                UpdateFeedback(hoverTimer / activationTime);
            }
        }
        else
        {
            if (isHovering) ResetHover(0f); 
        }
    }

    void ResetHover(float delay)
    {
        isHovering = false;
        hoverTimer = 0f;
        if (currentFeedback != null)
        {
             Destroy(currentFeedback, delay);
             currentFeedback = null; 
        }
    }

    void SpawnFeedback()
    {
        if (interactionFeedbackPrefab != null)
        {
            Vector3 spawnPos = transform.position + (transform.up * transform.localScale.y) + (transform.up * 0.01f);
            currentFeedback = Instantiate(interactionFeedbackPrefab, spawnPos, transform.rotation);
            currentFeedback.transform.localScale = Vector3.zero;
        }
    }

    void UpdateFeedback(float progress)
    {
        if (currentFeedback != null)
        {
            Vector3 targetPos = transform.position + (transform.up * transform.localScale.y) + (transform.up * 0.01f);
            currentFeedback.transform.position = targetPos;
            currentFeedback.transform.rotation = transform.rotation;

            float worldScale = transform.localScale.x; 
            float t = Mathf.Clamp01(progress);
            float s = (0.5f + t * 1.0f) * worldScale; 
            
            currentFeedback.transform.localScale = new Vector3(s, s, s);
        }
    }

    bool CheckHandHover(OVRHand hand)
    {
        if (hand == null || !hand.IsTracked) return false;

        OVRSkeleton skel = hand.GetComponent<OVRSkeleton>();
        if (skel == null) skel = hand.GetComponentInChildren<OVRSkeleton>(); 
        if (skel == null || skel.Bones.Count == 0) return false;

        Transform indexTip = skel.Bones[(int)OVRSkeleton.BoneId.Hand_IndexTip].Transform;
        
        Vector3 drumUp = transform.up;
        Vector3 drumPos = transform.position;
        Vector3 tipPos = indexTip.position;
        Vector3 diff = tipPos - drumPos;

        float verticalHeight = Vector3.Dot(diff, drumUp);
        Vector3 horizontalDiff = diff - (drumUp * verticalHeight);
        float distFromAxis = horizontalDiff.magnitude;

        float radiusThreshold = 0.5f * transform.localScale.x; 
        bool withinHeight = verticalHeight >= 0.0f && verticalHeight <= 0.3f; 
        bool withinRadius = distFromAxis <= radiusThreshold;

        return withinRadius && withinHeight;
    }

    void OpenUI()
    {
        if (uiPrefab == null)
        {
            Debug.LogError("DrumInteraction: UI Prefab is NULL!");
            return;
        }

        if (activeInteraction != null && activeInteraction != this)
        {
            activeInteraction.CloseUI();
        }

        activeInteraction = this;
        Debug.Log("DrumInteraction: Opening UI...");

        Vector3 spawnPos = transform.position + (transform.up * 0.25f);
        Transform cam = Camera.main.transform;
        Quaternion lookRot = Quaternion.LookRotation(transform.position - cam.position); 
        
        currentUI = Instantiate(uiPrefab, spawnPos, lookRot);
        
        var controller = currentUI.GetComponent<DrumUIController>();
        if (controller != null)
        {
            controller.Initialize(this, leftHand, rightHand);
        }
    }

    public void CloseUI()
    {
        if (currentUI != null) Destroy(currentUI);
        if (activeInteraction == this) activeInteraction = null;
    }

    public void DeleteDrum()
    {
        CloseUI();
        Destroy(gameObject);
    }

    public void SetType(Material mat, AudioClip clip)
    {
        var rend = GetComponentInChildren<MeshRenderer>();
        if (rend) rend.material = mat;

        var audio = GetComponentInChildren<AudioSource>();
        if (audio) audio.clip = clip;
    }
}
```

#### Shader Implementation: Drum Rim Highlight
The drum prefab uses a custom URP Shader Graph to create a glowing "rim" effect. This helps the virtual drums stand out against the Passthrough background and provides a visual cue for the drum's physical boundaries.

**A. Creating the "DrumRim" Shader**
1.  **Create Shader:** In the Project window, right-click and select **Create > Shader Graph > URP > Lit Shader Graph**. Name it `DrumShader`.
2.  **Graph Settings:** Open the graph and in the Graph Inspector, set:
    *   **Surface Type:** Transparent
    *   **Blending Mode:** Additive
    *   **Render Face:** Front (or Both)
3.  **Nodes Setup:**
    *   **Fresnel Effect:** Create a Fresnel Effect node (Normal: World Space, View Dir: World Space).
    *   **Rim Power Property:** Create a Float property named `Rim Power` in the Blackboard. Connect it to the Power input of the Fresnel node.
    *   **Color Property:** Create a Color property (set to **HDR** mode) for the glow color.
    *   **Multiply:** Create a Multiply node. Connect the Color and the output of the Fresnel Effect.
4.  **Connecting to Master Stack:**
    *   Connect the output of the Multiply node to the **Emission** slot.
    *   Connect the output of the Multiply node to the **Alpha** slot.
    *   **Fragment Settings:**
        *   Metallic: 0
        *   Smoothness: 0.5
        *   Ambient Occlusion: 1
    *   *Note: Base Color should be disconnected (or black/grey).*
<img src="https://github.com/user-attachments/assets/c8ab2fa1-4a1e-48be-b7ac-3dead6e193b1" width="800" alt="DrumShader Graph" />


**B. Creating the Material**
1.  **Create Material:** Right-click the `DrumShader` file and select **Create > Material**. Name it `Mat_Drum`.
2.  **Configure Material:**
    *   Select `Mat_Drum`.
    *   Adjust **Rim Power** (1-5) to control edge thickness.
    *   Use the material to populate the drum type list in the next step

#### **Construction: The Drum Prefab**
1.  Create a Cylinder (Height/Y-Scale: 0.1).
2.  Add a `Rigidbody`:
    *   **Mass:** 1
    *   **Angular Drag:** 0.05
    *   **Is Kinematic:** True
    *   **Collision Detection:** Discrete
3.  Add `DrumTrigger` script.
    *   Assign `AudioSource` (Spatial Blend = 1.0).
    *   Assign `HitRingPrefab` (see below).
4.  Add `DrumInteraction` script.
    *   **Tap Radius:** 0.15
    *   **Activation Time:** 2
    *   Assign `InteractionFeedbackPrefab`.
    *   Assign `UiPrefab`.
    *   Populate **Available Types**.
5.  Add a `MeshCollider` (Convex: Unchecked, Is Trigger: Unchecked).
6.  **Material:** Apply `Mat_Drum` (using `DrumShader`).

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/596f5b86-6fa7-43fa-b10d-7779f8b8a959" width="250" alt="Drum Prefab Setup 1" /><br />
      <em>Inspector Top</em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/7a1f6176-b446-4fce-b692-9b59cf3926c0" width="250" alt="Drum Prefab Setup 2" /><br />
      <em>Inspector Bottom</em>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d273c16a-dd7f-4c11-81b3-ed07908e1bd7" width="250" alt="Drum Prefab View" /><br />
      <em>Scene View</em>
    </td>
  </tr>
</table>


#### `HitRing.cs`
*Attached to the Hit Ring Prefab.* Controls the expanding ring animation.

```csharp
using UnityEngine;

public class HitRing : MonoBehaviour
{
    public float lifeTime = 1.0f;
    public float floatSpeed = 2.0f;
    public float endScaleMultiplier = 1.5f;
    public AnimationCurve fadeCurve = AnimationCurve.EaseInOut(0, 1, 1, 0);

    private float timer = 0f;
    private Vector3 initialScale;
    private Renderer ringRenderer;
    private Color initialColor;
    private static readonly int BaseColorId = Shader.PropertyToID("_BaseColor");

    void Start()
    {
        initialScale = transform.localScale;
        ringRenderer = GetComponentInChildren<Renderer>();
        if (ringRenderer != null)
        {
            if (ringRenderer.material.HasProperty(BaseColorId))
                initialColor = ringRenderer.material.GetColor(BaseColorId);
            else
                initialColor = ringRenderer.material.color;
        }
        
        Destroy(gameObject, lifeTime);
    }

    void Update()
    {
        timer += Time.deltaTime;
        float progress = timer / lifeTime;

        transform.position += Vector3.up * floatSpeed * Time.deltaTime;
        transform.localScale = Vector3.Lerp(initialScale, initialScale * endScaleMultiplier, progress);

        if (ringRenderer != null)
        {
            float alpha = fadeCurve.Evaluate(progress);
            Color newColor = initialColor;
            newColor.a = initialColor.a * alpha;

            if (ringRenderer.material.HasProperty(BaseColorId))
                ringRenderer.material.SetColor(BaseColorId, newColor);
            else
                ringRenderer.material.color = newColor;
        }
    }
}
```

#### Shader Implementation: Procedural Hit Ring
The Hit Ring uses a procedural Unlit URP Shader Graph to create a sharp, glowing circle.

**A. Creating the "Ring" Shader**
1.  **Create Shader:** Right-click in the Project window and select **Create > Shader Graph > URP > Unlit Shader Graph**. Name it `RingShader`.
2.  **Graph Settings:** In the Graph Inspector, set:
    *   **Surface Type:** Transparent
    *   **Blending Mode:** Alpha
    *   **Render Face:** Front
3.  **The Logic (Node by Node):**
    *   **Distance Node:** Create a **UV** node and a **Vector2** node (set to X:0.5, Y:0.5). Connect them to a **Distance** node.
    *   **The Masking (Smoothstep):** To create the ring "band," we use two Smoothstep nodes:
        *   **Outer Edge:** Smoothstep (Edge1: **0.44**, Edge2: **0.46**).
        *   **Inner Edge:** Smoothstep (Edge1: **0.5**, Edge2: **0.48**) (Inverted).
    *   **Combining:** Multiply the two Smoothstep outputs together.
    *   **Coloring:** Multiply the result by a **BaseColor** property (HDR).
4.  **Final Output:**
    *   Connect the final Multiply output to the **Base Color** slot.
    *   Connect the final Multiply output to the **Alpha** slot.
<img src="https://github.com/user-attachments/assets/fb7b05a7-946c-4c3c-b5c9-37fe263d1ace" width="800" alt="Ring Shader Graph" />


**B. Creating and Applying the Material**
1.  **Create Material:** Right-click `RingShader` -> **Create > Material**. Name it `Mat_HitRing`.
2.  **Configure:** Set the BaseColor to your desired ripple color (HDR).

#### **Construction: The Hit Ring Prefab**
A visual ripple effect.
1.  Create a Quad or Plane.
2.  Apply `Mat_HitRing` (Material created above).
3.  Add `HitRing` script.
4.  Tweak `LifeTime` (e.g., 0.5) and `EndScaleMultiplier` (e.g., 1.5).

### D. UI & Gestures

#### `DrumUIController.cs`
*Attached to the UI Prefab.* Controls gestures for switching drum types (Swiping) or deleting drums (Dual Fist).

```csharp
using UnityEngine;
using TMPro;

public class DrumUIController : MonoBehaviour
{
    [Header("UI References")]
    public TMP_Text statusText; 
    public TMP_Text instructionText; 
    public UnityEngine.UI.Image gestureProgressImage; 

    private DrumInteraction targetDrum;
    private OVRHand rightHand;
    private OVRHand leftHand;

    private Vector3 lastRightPos;
    private Vector3 lastLeftPos;
    private float swipeThreshold = 0.15f; 
    private float swipeCooldown = 0.5f;
    private float lastSwipeTime = 0;

    private float gestureHoldTime = 0f;
    private const float GESTURE_CONFIRM_TIME = 0.5f; 
    private float gestureEnableTime = 0f;

    public void Initialize(DrumInteraction drum, OVRHand left, OVRHand right)
    {
        targetDrum = drum;
        leftHand = left;
        rightHand = right;
        UpdateUI();
        
        if (gestureProgressImage != null) gestureProgressImage.fillAmount = 0;
        gestureEnableTime = Time.time + 2.0f;
        
        if (rightHand != null) lastRightPos = rightHand.transform.position;
        if (leftHand != null) lastLeftPos = leftHand.transform.position;
    }

    void Update()
    {
        if (targetDrum == null) return;
        if (Time.time < gestureEnableTime)
        {
            if (rightHand != null) lastRightPos = rightHand.transform.position;
            if (leftHand != null) lastLeftPos = leftHand.transform.position;
            return;
        }
        
        if (rightHand != null && rightHand.IsTracked) CheckSwipe(rightHand);

        if (leftHand != null && leftHand.IsTracked && rightHand != null && rightHand.IsTracked)
            CheckDualGestures();
        else
             if (gestureProgressImage != null) gestureProgressImage.fillAmount = 0;
    }

    void CheckSwipe(OVRHand hand)
    {
        Vector3 currentPos = hand.transform.position;
        Vector3 delta = currentPos - lastRightPos;
        float speedX = delta.x / Time.deltaTime;
        
        if (Time.time - lastSwipeTime > swipeCooldown)
        {
            if (speedX > 1.0f) // Fast Swipe Right
            {
                targetDrum.CycleType(1);
                lastSwipeTime = Time.time;
                UpdateUI();
            }
            else if (speedX < -1.0f) // Fast Swipe Left
            {
                targetDrum.CycleType(-1);
                lastSwipeTime = Time.time;
                UpdateUI();
            }
        }
        lastRightPos = currentPos;
    }

    void CheckDualGestures()
    {
        float leftPinch = GetAveragePinch(leftHand);
        float rightPinch = GetAveragePinch(rightHand);

        bool bothFists = leftPinch > 0.5f && rightPinch > 0.5f;
        bool bothOpen = leftPinch < 0.2f && rightPinch < 0.2f;

        float leftSpeed = (leftHand.transform.position - lastLeftPos).magnitude / Time.deltaTime;
        lastLeftPos = leftHand.transform.position; 
        bool isSteady = leftSpeed < 0.2f; 

        float progress = 0f;

        if (bothFists)
        {
            gestureHoldTime += Time.deltaTime;
            progress = Mathf.Clamp01(gestureHoldTime / GESTURE_CONFIRM_TIME);
            
            if (gestureHoldTime > GESTURE_CONFIRM_TIME)
            {
                targetDrum.DeleteDrum();
                gestureHoldTime = 0; 
                progress = 0;
            }
        }
        else if (bothOpen && isSteady)
        {
            gestureHoldTime += Time.deltaTime;
            progress = Mathf.Clamp01(gestureHoldTime / 1.0f);
            
            if (gestureHoldTime > 1.0f) 
            {
                targetDrum.CloseUI();
                gestureHoldTime = 0;
                progress = 0;
            }
        }
        else
        {
            gestureHoldTime = 0;
            progress = 0;
        }

        if (gestureProgressImage != null)
        {
            gestureProgressImage.fillAmount = progress;
            gestureProgressImage.color = bothFists ? Color.red : Color.white; 
        }
    }

    float GetAveragePinch(OVRHand hand)
    {
        float index = hand.GetFingerPinchStrength(OVRHand.HandFinger.Index);
        float middle = hand.GetFingerPinchStrength(OVRHand.HandFinger.Middle);
        float ring = hand.GetFingerPinchStrength(OVRHand.HandFinger.Ring);
        float pinky = hand.GetFingerPinchStrength(OVRHand.HandFinger.Pinky);
        return (index + middle + ring + pinky) / 4.0f;
    }

    void UpdateUI()
    {
        if (statusText != null && targetDrum != null)
        {
            var type = targetDrum.GetCurrentType();
            statusText.text = $"Current: {type.name}";
        }
    }
}
```

#### **Construction: The UI Prefab**
A World Space Canvas that appears above the drum.
1.  Create a Canvas (Render Mode: World Space).
2.  Add `DrumUIController`.
3.  Add TextMeshPro elements for Status and Instructions.
4.  Add an Image (Filled type) for gesture progress feedback.

<img src="https://github.com/user-attachments/assets/2ae9aa8d-513f-475a-85d5-334b31d5491e" width="350" alt="UI Hierarchy" />


#### `DrumPropertyControl.cs`
*Alternative controller logic used for in-world adjustment panels.*

```csharp
using UnityEngine;
using UnityEngine.UI; 
using System.Collections.Generic;

public class DrumPropertyControl : MonoBehaviour
{
    [Header("Drum Library")]
    public List<GameObject> drumPrefabs; 
    public int currentDrumIndex = 0;

    [Header("UI References")]
    public GameObject canvasRoot; 

    private GameObject currentActiveDrum;
    private Transform userHead;
    private float currentTilt = 0f;

    public void Initialize(Transform cameraTransform)
    {
        userHead = cameraTransform;
        SpawnDrumVisuals();
    }

    void SpawnDrumVisuals()
    {
        if (currentActiveDrum != null) Destroy(currentActiveDrum);

        if (drumPrefabs.Count > 0)
        {
            currentActiveDrum = Instantiate(drumPrefabs[currentDrumIndex], transform.position, transform.rotation, transform);
            ApplyTilt();
        }
    }

    public void OnNextDrum()
    {
        currentDrumIndex = (currentDrumIndex + 1) % drumPrefabs.Count;
        SpawnDrumVisuals();
    }

    public void OnPrevDrum()
    {
        currentDrumIndex--;
        if (currentDrumIndex < 0) currentDrumIndex = drumPrefabs.Count - 1;
        SpawnDrumVisuals();
    }

    public void OnTiltForward() { currentTilt += 5f; ApplyTilt(); }
    public void OnTiltBack() { currentTilt -= 5f; ApplyTilt(); }

    public void OnConfirm()
    {
        currentActiveDrum.transform.SetParent(null);
        Destroy(gameObject);
    }

    void ApplyTilt()
    {
        if (currentActiveDrum == null || userHead == null) return;
        Vector3 directionToHead = userHead.position - currentActiveDrum.transform.position;
        directionToHead.y = 0;
        Quaternion lookRotation = Quaternion.LookRotation(directionToHead); 
        currentActiveDrum.transform.rotation = lookRotation * Quaternion.Euler(currentTilt, 0, 0);
    }
}
```

---

## 3. Scene Assembly

1.  **OVRCameraRig:** Delete the default Main Camera. Drag `OVRCameraRig` into the scene.
2.  **Hand Tracking & Sticks:**
    *   Create an empty GameObject named `StickManager`.
    *   Add two `HandStickEstimator` scripts to `StickManager`.
    *   Create two child empty GameObjects under `StickManager`: `LeftGhost` and `RightGhost`.
    *   **Configure Estimators:**
        *   For the **Left Estimator**: Assign the `OVRHand` (Left) and `LeftGhost` as the `Virtual Stick`.
        *   For the **Right Estimator**: Assign the `OVRHand` (Right) and `RightGhost` as the `Virtual Stick`.
    *   **Physics Sticks:**
        *   Place two instances of the **Physics Stick Prefab** in the scene (Name them `LeftStick` and `RightStick`).
        *   **Important:** Keep them as root objects or separate from the `StickManager` hierarchy to avoid transform parenting issues with physics.
        *   Assign `LeftGhost` (from StickManager) to the `PhysicsStick` script on `LeftStick`.
        *   Assign `RightGhost` (from StickManager) to the `PhysicsStick` script on `RightStick`.
3.  **Managers:**
    *   Create an empty GameObject named `DrumManager`.
    *   Add `DrumCreationManager`.
    *   Assign **Left Hand** and **Right Hand** references (the OVRHand components setup above).
    *   Assign the **Drum Prefab**.
    *   (Optional) Assign a **Preview Material** (e.g., a semi-transparent blue material).
    *   Adjust drum settings such as size and height.

4.  **Final Project Hierarchy**
<img src="https://github.com/user-attachments/assets/f8161464-8feb-45fc-af36-2bd9c24ed87f" width="300" alt="Project Hierarchy" />

## 4. Usage

1.  **Spawn:** Pinch index finger and thumb on **both** hands simultaneously. Move hands apart to define size. Release to spawn.
2.  **Play:** Use the virtual sticks (attached to your wrists) to hit the drums.
3.  **Configure:** Hover your hand over a drum for 2 seconds to open the UI.
4.  **Edit:**
    *   **Swipe Right/Left** (fast hand motion) to change drum type.
    *   **Close UI:** Hold both hands open (palms out) steadily.
    *   **Delete Drum:** Make fists with both hands and hold.

## 5. Final Showcase
Due to the limitations of the Meta Quest 2 I used for this project, I couldn't manage to record the passthrough image.

https://github.com/user-attachments/assets/01124e7f-68ec-484d-b9b5-a1dee62d46ec


