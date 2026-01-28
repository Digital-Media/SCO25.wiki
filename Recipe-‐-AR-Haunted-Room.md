# Recipe - HauntedRoomAR 


---

## 0. What you’re building 
You will make a mobile AR scene where:
1. The user scans the room.
2. The user taps a surface once to place a **SpawnAnchor**.
3. **Ghosts** spawn around the anchor and move in a “floaty” way.
4. The user **taps a ghost** to remove it (kill/despawn).

<img width="577" height="324" alt="image" src="https://github.com/user-attachments/assets/252dde07-7014-48ab-a142-84e93976bfc2" />

---

## 1. Requirements 

### 1.1 Hardware
- An Android phone that supports ARCore.
- A USB cable.

### 1.2 Install Unity Hub + Unity Editor
1. Install **Unity Hub**.
2. In Unity Hub, install a Unity Editor version that supports the **AR Mobile Template**.

> Tip: If you already have Unity installed, still confirm Android build support is installed (next step).

### 1.3 Install Android Build Support (Android SDK/NDK + OpenJDK)
In Unity Hub:
1. Go to **Installs** → select your Unity version → **Add modules**.
2. Install:
   - **Android Build Support**
   - **Android SDK & NDK Tools**
   - **OpenJDK**

This is the “Android kit” you need to build to your phone.

<img width="590" height="318" alt="image" src="https://github.com/user-attachments/assets/58bdb1ec-07c3-40f1-b84b-5e2600df616f" />

### 1.4 Enable Developer Mode + USB Debugging on Android
On your phone:
1. Settings → About phone → tap **Build number** 7 times (enables Developer Options).
2. Settings → Developer options:
   - Enable **USB debugging**
3. Connect phone via USB and accept the “Allow USB debugging” prompt.

### 1.5 Quick sanity check: device shows up for builds
In Unity:
1. File → Build Profiles → Android → Switch Platform.
2. Plug in phone.
3. In Build Settings, confirm your phone appears in the **Run Device** dropdown.

---

## 2. Create the AR project (AR Mobile Template)

### 2.1 Create the project
1. Unity Hub → New project.
2. Select template: **AR Mobile Template**.
3. Create project.
<img width="582" height="409" alt="image" src="https://github.com/user-attachments/assets/6d6b29f2-e9a9-4547-9abd-773a1e7c962c" />

### 2.2 Open the template scene
- Open the template’s sample scene (commonly `SampleScene`).

### 2.3 Confirm the important scene objects exist
In Hierarchy, confirm you have (names may vary slightly):
- `AR Session`
- `XR Origin (AR Rig)`
- `Main Camera` (usually inside XR Origin)
- `Object Spawner`
- `Screen Space Ray Interactor`

<img width="305" height="204" alt="image" src="https://github.com/user-attachments/assets/95874555-a694-453f-9e96-3a1158e27d40" />

---

## 3. Build once early (debug check)
Do this **before** you add gameplay so you know the pipeline works.

### 3.1 Player settings (minimum)
1. File → Build Settings → Android → Switch Platform.
2. Player Settings:
   - Set a valid **Package Name** (e.g. `com.yourname.ghostar`)
   - Ensure **Minimum API** is reasonable for your device

### 3.2 Make a quick build
1. Build And Run.
2. Confirm:
   - App installs
   - Camera opens
   - You can see plane detection / interaction baseline (whatever the template provides)

For quick debugging on the editor, make sure you have **XR Simulation** enabled in **Project Settings**

<img width="587" height="573" alt="image" src="https://github.com/user-attachments/assets/3aebe9bd-b3a2-4466-8609-d67284c73a6b" />


---

## 4. Create your placeable anchor (SpawnAnchor)

### 4.1 Create an anchor object in Unity
1. In Hierarchy: Create → 3D Object (e.g. Cylinder/Cube) OR use your pyramid model.
2. Rename it: `SpawnAnchor`.

### 4.2 Make it obvious visually
- Scale it so it’s visible in AR.
- Give it a clear color/material so it stands out on surfaces.

### 4.3 Make it a prefab
1. Drag `SpawnAnchor` from Hierarchy into Project window to create a prefab.
2. Delete the scene instance if you want (the spawner will create it later).

<img width="521" height="744" alt="image" src="https://github.com/user-attachments/assets/e25dda12-395e-4ae3-85ec-493f6984a995" />

---

## 5. Configure placement (Object Spawner)

### 5.1 Find the Object Spawner
In Hierarchy:
- `XR Origin (AR Rig)` → `Object Spawner` 

### 5.2 Set the prefabs list
In Inspector for Object Spawner:
1. In `Object Prefabs`, add **SpawnAnchor prefab** as the only entry.
2. Remove extra entries (ghost, torus, etc.) so only SpawnAnchor can be placed.

### 5.3 Ensure it places ONLY once
You will add a script that disables further placement after the first anchor exists.

- Add tag (next section)
- Add this script to Object Spawner:

```
using UnityEngine;
public class OneSpawnAnchorOnly : MonoBehaviour

{
	[SerializeField] MonoBehaviour arInteractorSpawnTrigger; 
    [SerializeField] string anchorTag = "SpawnAnchor";
  
    void Update()
    {
        if (GameObject.FindGameObjectWithTag(anchorTag) != null)
        {
            arInteractorSpawnTrigger.enabled = false;
            enabled = false; 
        }
    }
}
```

<img width="525" height="871" alt="image" src="https://github.com/user-attachments/assets/8643643d-e7e2-4d23-8371-6e0831265fa8" />


---

## 6. Import the ghost asset + create the Ghost prefab

### 6.1 Import the ghost model (Asset Store)
- Add your Asset Store link here:
  - **Ghost asset:** https://assetstore.unity.com/packages/3d/characters/creatures/ghost-character-free-267003

Steps:
1. Window → Package Manager → My Assets 
2. Download → Import
3. Locate the ghost model/prefab in the imported folders

### 6.2 Create a Ghost GameObject from the asset
1. Drag the ghost model/prefab into the scene once.
2. Adjust scale so it looks correct in AR (often assets import huge or tiny).

### 6.3 Make Ghost a prefab
1. Drag ghost GameObject into Project window → create `Ghost.prefab`.
2. Delete the scene instance if you want.

<img width="564" height="609" alt="image" src="https://github.com/user-attachments/assets/b7d39a57-2656-4f39-bd36-607c9a4c5231" />

---

## 7. Make ghosts tappable (interaction setup)

### 7.1 Add a Collider
On the Ghost prefab:
1. Add Component → Physics → (Sphere Collider / Capsule Collider / Box Collider)
2. Adjust collider size to match the model.

<img width="585" height="374" alt="image" src="https://github.com/user-attachments/assets/09dd6fc6-38ce-4ec0-b08c-8a9b118552e2" />

### 7.2 Add Ghost Script to handle movement
Create a new script and add it to the prefab:

```
using UnityEngine;
using System.Collections; 
public class Ghost : MonoBehaviour

{

    [Header("Drift")]
    [SerializeField] float speed = 0.15f;
    [SerializeField] float directionChangeMin = 1.0f;
    [SerializeField] float directionChangeMax = 3.0f;

    [Header("Initial rotation")]
    [SerializeField] bool randomYawOnSpawn = true;

    [Header("Ghost bob (sine)")]
    [SerializeField] float bobAmplitude = 0.06f;
    [SerializeField] float bobFrequency = 1.2f;
    [SerializeField] float turnSpeed = 6f;
    
    Quaternion targetRot;
    [SerializeField] Transform center;      
    public void SetCenter(Transform t) => center = t;
    [SerializeField] float minHeightAboveCenter = 0.05f;
    [SerializeField] float maxHeightAboveCenter = 0.80f;
    [SerializeField] float roamRadius = 2f;
    [SerializeField] float pullStrength = 1.2f;

    Vector3 dir;
    Vector3 basePos;
    float bobOffset;

    void OnEnable()
    {
        if (randomYawOnSpawn)
            transform.rotation = Quaternion.Euler(0f, Random.Range(0f, 360f), 0f);

        basePos = transform.position;
        bobOffset = Random.Range(0f, 1000f);

        PickNewDirection();
        StopAllCoroutines();
        StartCoroutine(DirectionLoop());
    }

    void Update()
    {
        basePos += dir * speed * Time.deltaTime;
        if (center != null)
        {
            Vector3 offset = basePos - center.position;
            if (offset.magnitude > roamRadius)
            {
                Vector3 clamped = Vector3.ClampMagnitude(offset, roamRadius);
                Vector3 targetPos = center.position + clamped;
                basePos = Vector3.Lerp(basePos, targetPos, pullStrength * Time.deltaTime);
            }
            float minY = center.position.y + minHeightAboveCenter;
            float maxY = center.position.y + maxHeightAboveCenter;
            basePos.y = Mathf.Clamp(basePos.y, minY, maxY);
        }
        float bob = Mathf.Sin((Time.time + bobOffset) * bobFrequency) * bobAmplitude;
        transform.position = basePos + Vector3.up * bob;
        transform.rotation = Quaternion.Slerp(transform.rotation, targetRot, turnSpeed * Time.deltaTime);
    }

    IEnumerator DirectionLoop()
    {
        while (true)
        {
            yield return new WaitForSeconds(Random.Range(directionChangeMin, directionChangeMax));
            PickNewDirection();
        }
    }

    void PickNewDirection()
    {
        dir = Random.onUnitSphere;
        dir.y *= 0.5f;
        dir.Normalize();
        Vector3 flat = new Vector3(dir.x, 0f, dir.z);
        if (flat.sqrMagnitude > 0.0001f)
            targetRot = Quaternion.LookRotation(flat, Vector3.up);
    }

    void OnDisable()
    {
        StopAllCoroutines();
    }

    public void Kill()
    {
        Destroy(gameObject);
    }
}
```

<img width="527" height="752" alt="image" src="https://github.com/user-attachments/assets/c6370542-b5ad-4c13-8e34-d3314dc6fd00" />

### 7.3 Add XR interactable component
On the Ghost prefab:
1. Add Component → XR → **XR Simple Interactable**.
2. Wire the “tap/selection” event to your kill method:
   - **(Hook Select Entered → Ghost.Kill() here)**

Important:
- Do NOT mark the collider as Trigger unless your interaction setup requires it (start with default).

<img width="514" height="368" alt="image" src="https://github.com/user-attachments/assets/a4e7a8f4-1770-41cd-9ba9-999d928be516" />
<img width="513" height="126" alt="image" src="https://github.com/user-attachments/assets/65ecd3b7-088d-40b3-8869-c175f166bcf4" />

---

## 8. Spawn ghosts from the anchor 

### 8.1 Add a spawner component to SpawnAnchor
On the `SpawnAnchor` prefab:
- Add this script:

```
using System.Collections;
using UnityEngine;

public class GhostSpawner : MonoBehaviour
{
    [SerializeField] GameObject ghostPrefab;
    [SerializeField] float spawnRadius = 1.5f;
    [SerializeField] float spawnInterval = 1.0f;

    void Start() => StartCoroutine(SpawnLoop());

    IEnumerator SpawnLoop()
    {
        while (true)
        {
            Vector3 offset = Random.insideUnitSphere * spawnRadius;
            var go = Instantiate(ghostPrefab, transform.position + offset, Quaternion.identity);

            var ghost = go.GetComponent<Ghost>();
            if (ghost != null)
                ghost.SetCenter(transform);

            yield return new WaitForSeconds(spawnInterval);
        }
    }
}
```

### 8.2 Spawner fields to expose
In the spawner component, you’ll typically want inspector fields like:
- Ghost Prefab reference
- Spawn interval
- Spawn radius


Set them in the Inspector:
- ghostPrefab = `Ghost.prefab`
- spawnRadius = (choose something like 1–2 meters)
- spawnInterval = (e.g., 0.5–2 seconds)

<img width="527" height="260" alt="image" src="https://github.com/user-attachments/assets/588cbafb-eafa-4c26-99c0-46b2390f9a9f" />

---

## 9. Build & Run (Android) + verify everything

### 9.1 Test checklist
On device:
- Planes are detected / you can aim at a surface
- First tap places **SpawnAnchor**
- Further taps DO NOT place additional anchors
- Ghosts spawn around the anchor
- Ghosts float without drifting away forever
- Ghosts do not go below the detected surface
- Tapping a ghost removes it

### 9.2 If “Build And Run” doesn’t find your phone
- Confirm USB debugging is enabled
- Try a different cable/USB port
- Accept the phone’s permission prompts again
- Restart Unity + reconnect

---

## 10. Common fixes & troubleshooting

### 10.1 Pink / magenta models (materials broken)
Symptoms:
- Ghost (or other models) render bright pink.

Common cause:
- Shader is missing or incompatible with your render pipeline (often URP vs Built-in mismatch).

Fix approach (general):

<img width="584" height="487" alt="image" src="https://github.com/user-attachments/assets/87338784-1455-4baf-a994-bf7d0df6ad1d" />

<img width="574" height="536" alt="image" src="https://github.com/user-attachments/assets/c8c10754-a258-41fe-9583-0aa1dc2413fa" />

Initialize And Convert

### 10.2 Ghost tapping doesn’t work
- Ensure Ghost has:
  - Collider (correct size)
  - XR Simple Interactable
- Ensure your AR rig has:
  - Screen Space Ray Interactor
- Ensure the event hookup exists on the Ghost prefab:

<img width="508" height="137" alt="image" src="https://github.com/user-attachments/assets/5651554a-9180-47f9-8aca-a69aad9a05ee" />


---

