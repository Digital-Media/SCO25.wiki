# PortalBall Passthrough Game – Cookbook Guide
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/a8afbd91-9a51-4299-b1e0-8064e9725f54" />

This guide provides a step-by-step cookbook for building a passthrough portal game in Unity for the Meta Quest 3. The game loop is simple: portals appear in your real room, launch balls toward you, and you defend yourself by hitting them away with a hand-tracked racket.

## What the Game Is

The project is a passthrough VR reflex game. While you see your real environment through passthrough, virtual portals open within your field of view. Each portal grows in and launches a ball toward the player’s head. Balls initially use scripted flight (gravity off) to reliably travel toward the player in Link Play Mode. When the player hits a ball with the racket, the ball switches to normal physics (gravity on) and the portal closes immediately. The UI displays score, bounces, and remaining lives. Over time the difficulty ramps up by increasing portal frequency, maximum active portals, and ball speed.

Scoring rules:

* First successful hit: 100 points
* Each subsequent hit: +10 more than the previous (110, 120, 130, …)

Lives:

* Starts with 3 lives.
* A ball hitting the player reduces lives by 1
* At 0 lives, “Game Over” shows for 3 seconds and the scene restarts

---

## How the System Works

The project is built on the Meta XR SDK in Unity’s Universal Render Pipeline (URP). It uses core Building Blocks for its main functionality:

* Camera rig and passthrough: The `OVRInteractionComprehensive` and `Passthrough` building blocks establish the player’s viewpoint and enable seeing the real world. The camera background is made transparent so the passthrough layer shows through.
* Interaction and hand tracking: The `OVRInteractionComprehensive` block provides the hand tracking and interaction system. A custom racket prefab is made `Grabbable` so the player can pick it up. To avoid missed collisions during fast swings in Link Play Mode, a custom sweep-based racket script (`RacketSweepHit` / `RacketStrikeSweep`) is used.
* Room/scene awareness: During development, a simple invisible plane floor is used for reliable physics. For advanced setups, `EffectMesh` and the MR Utility Kit (MRUK) can create colliders from a real-world room scan, enabling bounces on real walls and furniture. In Link Play Mode, MRUK room queries can fail (e.g., error code -2), so the project is designed to work without MRUK.
* Gameplay loop: A central `GameManager` controls flow. It spawns portal prefabs within a randomized rectangular area in front of the player’s view (distance + left/right + up/down). Each portal instance grows in, changes border color when ready, then spawns a ball. Balls fly toward `PlayerTarget` using scripted flight. When hit, they switch to physics and the portal closes.
* UI: A world-space canvas with TextMeshPro is updated by `GameManager.UpdateHud()` to show score, bounces, and lives.

---

## PRE: Creating the Assets (optional)

### A) Racket modeling 

1. Start with a circle profile in Maya or Blender o a 3D software of your choice.
2. Use Curve Tools to draw the racket outline (head + handle).
3. Extrude the profile along the curve.
4. Add thickness and clean topology.
5. UV unwrap and pack.
6. Export as FBX.

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/user-attachments/assets/adfb91a6-a858-4956-aa26-e0357405795f" alt="Racket_delete_mirror" width="48%" />
  <img src="https://github.com/user-attachments/assets/88f07c56-5db9-484f-b30a-aa4ab714154d" alt="Racket_complete" width="48%" />
</div>

### B) Portal modeling (Maya)

1. Start with a stretched circle (oval).
2. Extrude a thin ring for the border.
3. Keep the center separate if you want different materials.


### C) Texturing (Substance Painter)

1. Import FBX and bake mesh maps (AO, curvature, normal).
2. Racket:
I used Polygon fill and a Fill Layer to create the textures for the Racket
3. Portal:

   * emissive border for glow
4. Export using URP preset and assign textures to URP/Lit materials in Unity.
<div style="display: flex; justify-content: space-around; align-items: center;">
  <img width="48%" alt="image" src="https://github.com/user-attachments/assets/9cf04948-e5de-4d79-8aee-43b865b609e8" />
  <img width="48%" alt="image" src="https://github.com/user-attachments/assets/a292ad39-f105-4f11-ab98-63125ab389a8" />
</div>

---


## 0) Prerequisites: Getting Your Setup Ready

### 0.1 Enable Meta Developer Mode

Before you can test projects on your Quest, you need to be a registered developer.

1. Create a Meta account if you don’t have one.
2. Go to the Meta Quest Developers portal and turn your account into a developer account.
3. Open the Meta Quest mobile app on your phone, connect to your headset, and enable Developer Mode.

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img width="48%" alt="Developer account" src="https://github.com/user-attachments/assets/29dcdf21-0565-4aca-bea6-f51ab28e962e" />
<img width="48%" alt="image" src="https://github.com/user-attachments/assets/8a606b1a-36cd-4e9a-bcb2-5513d8d371a0" />
</div>

### 0.2 Configure Meta Quest Link

For rapid iteration, use Meta Quest Link to run directly from the Unity Editor.

1. Install and open the Meta Quest Link app on your PC.
2. Connect Quest 3 with a USB-C cable (or use Air Link).
3. In the Link PC app settings, go to the General tab.
4. Enable Unknown Sources.
5. Ensure the OpenXR Runtime is set to Meta/Oculus.


<img width="48%" alt="image" src="https://github.com/user-attachments/assets/f9238ea2-7dcb-49b1-be9e-e590b7c9343a" />

### 0.3 Enable Passthrough over Link (Beta)
Make sure you have those options chekced. You find that in the Meta Link Tab under Settings -> Developer
<img width="48%" alt="image" src="https://github.com/user-attachments/assets/66f67c76-4aa5-4414-b0f0-7d373d53ccf7" />

To see passthrough in the Unity Editor via Link, enable the beta feature.

1. In Meta Quest Link, go to Settings → Beta.
2. Enable Developer Runtime Features.
3. Enable Passthrough over Meta Quest Link.

If passthrough stops working, restarting the Link app and reconnecting the headset usually fixes it.
---

## 1) Unity Project Setup

### 1.1 Create the project

1. Create a new Unity project using the 3D (URP) template.
2. Go to File → Build Settings and switch the platform to Android (for eventual standalone builds). Link Play Mode still works while iterating.
<img width="48%" alt="AndroidProfile" src="https://github.com/user-attachments/assets/5733e326-54f8-4e76-b668-604c8a5d8e29" />

### 1.2 Install Meta XR SDK packages

Install the Meta XR SDK packages (Asset Store or Package Manager):

* Meta XR Core SDK
* Meta XR Interaction SDK
* Meta XR MR Utility Kit (optional)

### 1.3 Configure XR Plug-in Management

1. Edit → Project Settings.
2. XR Plug-in Management.
3. Install if prompted.
4. Enable the XR provider you’re using consistently (e.g., Oculus provider on PC + Android).

<img width="48%" alt="XRPlugin" src="https://github.com/user-attachments/assets/6cacf8aa-f4dd-49c3-b312-0c5f3b77d50f" />

---

## 2) Scene Setup with Building Blocks
For the main scene I decided to stick with the Meta Building blocks that come with the Meta SDK Pack. They offer simple packs for UI, Interaction, Audio etc. and you can add it by simple pressing a button to get it into your scene. You can save huge amount of time taking those building blocks by not having to manually drag scripts or attach them for controlls for instance. You don't have to re-invent the wheel here.

Building Blocks are used to assemble core XR functionality quickly.

1. Create a new empty scene.
2. Open the Building Blocks window via Oculus → Building Blocks.
3. Add the following blocks:

   * [Required] OVRInteractionComprehensive
   * [Required] Passthrough
   * [Optional] EffectMesh
   * [Optional] MRUK

Notes:

* MRUK can fail in Link Play Mode (e.g., room query error -2). The game should still run using a test floor.
* If any errors come up, usually the Project Setup Tool give you recommended fixes that you should do.

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img width="48%" alt="image" src="https://github.com/user-attachments/assets/3482ce33-b38a-4ebc-a644-790fe54ba2cf" />
<img width="48%" alt="image" src="https://github.com/user-attachments/assets/8d448529-a6fb-4980-a24e-5bddb91d69b0" />
</div>

---

## 3) Verifying the Passthrough Setup

### 3.1 OVRManager settings

1. Select OVRCameraRig.
2. In OVRManager, set Passthrough Support to Supported or Required.
3.) Set HandTracking Support to Hands only or to both depending on what you want. In my case I choose Hands only.
4.) Change the Hand Tracking Frequency to HIGH.

<img width="48%" alt="image" src="https://github.com/user-attachments/assets/71c35a74-841b-47d1-bd80-656d15119d84" />


### 3.2 OVRPassthroughLayer settings

1. Locate OVRPassthroughLayer.
2. Ensure there is only one instance.
3. Placement: Underlay.
4. Projection Surface: Reconstructed.

<img width="831" height="392" alt="image" src="https://github.com/user-attachments/assets/e5b6adeb-a80b-4a7a-bd74-666fe3e6941a" />


### 3.3 Camera background

1. Select CenterEyeAnchor.
2. Camera background type: Solid Color.
3. Background color: RGBA (0, 0, 0, 0).

---

## 4) Creating the World and Floor
You can use the EffectMesh BuildingBlock if you want to use Room Data or Space Setup data (spatial data) to debug where you walls and furnitures are or you  do it yourself:


### 4.1 Option A: Temporary test floor

1. Create a plane (GameObject → 3D Object → Plane).
2. Name it TestFloor.
3. Position at (0, 0, 0) and scale up.
4. Disable MeshRenderer but keep the collider.

### 4.2 Option B: EffectMesh colliders

If using EffectMesh:

1. Select [BuildingBlock] EffectMesh.
2. Enable Colliders.
3. Ensure Labels includes FLOOR (and optionally WALL).

<img width="48%" alt="image" src="https://github.com/user-attachments/assets/288bdc1d-e913-4e8a-8f6a-98803a0fccac" />


---

## 5) Building the Racket

### 5.1 Racket prefab hierarchy

Create the following structure:

* RacketRoot

  * Grip
  * FaceProbe
  * RacketModel
  * Colliders

    * HandleCollider
    * FaceCollider

Details:

* RacketRoot: parent object, keep scale at (1,1,1)
* Grip: defines the grab pose location and orientation
* FaceProbe: centered on the racket face, used by sweep hit
* HandleCollider: CapsuleCollider
* FaceCollider: BoxCollider with thickness (e.g., 0.03–0.05 m)

### 5.2 RacketRoot components

Add to RacketRoot:

1. Rigidbody (Interpolate = Interpolate, Collision Detection = Continuous Speculative)
2. Grabbable
3. Hand Grab Interactable
4. RacketSweepHit / RacketStrikeSweep

In the sweep hit script:

* assign FaceProbe
* set the ball layer mask to Ball


<div style="display: flex; justify-content: space-around; align-items: center;">
  <img width="48%" src="https://github.com/user-attachments/assets/d12de396-512d-4e6a-b328-cb7103329cf9" />
<img width="48%" alt="image" src="https://github.com/user-attachments/assets/679080dd-d570-4d2f-9fbc-4f4c1c0d484f" />
</div>

The RacketSweepHit.cs:
`using System.Collections.Generic;
using UnityEngine;

public sealed class RacketStrikeSweep : MonoBehaviour
{
    public Transform myProbe;
    public float myRadius = 0.10f;
    public LayerMask myBallMask;
    public float myMinSwingSpeed = 0.6f;

    public float myRestitution = 1.0f;
    public float myAddAlongSwing = 1.0f;
    public float myAddAlongNormal = 0.2f;

    public float myMaxBallSpeed = 25.0f;
    public int myCooldownFrames = 2;

    private Vector3 _lastProbePos;
    private readonly Dictionary<int, int> _lastHitFrameByBall = new Dictionary<int, int>();

    private void Awake()
    {
        Transform t = myProbe != null ? myProbe : transform;
        _lastProbePos = t.position;
    }

    private void FixedUpdate()
    {
        Transform t = myProbe != null ? myProbe : transform;

        Vector3 p0 = _lastProbePos;
        Vector3 p1 = t.position;

        Vector3 delta = p1 - p0;
        float dist = delta.magnitude;

        Vector3 swingVel = dist > 0.0001f ? delta / Time.fixedDeltaTime : Vector3.zero;
        float swingSpeed = swingVel.magnitude;

        if (swingSpeed < myMinSwingSpeed)
        {
            _lastProbePos = p1;
            return;
        }

        Collider[] overlaps = Physics.OverlapSphere(p1, myRadius, myBallMask, QueryTriggerInteraction.Ignore);
        if (overlaps == null || overlaps.Length == 0)
        {
            _lastProbePos = p1;
            return;
        }

        Vector3 faceN = t.forward.normalized;

        for (int i = 0; i < overlaps.Length; i++)
        {
            Rigidbody ball = overlaps[i].attachedRigidbody;
            if (ball == null) continue;

            int id = ball.GetInstanceID();
            if (_lastHitFrameByBall.TryGetValue(id, out int lastFrame))
            {
                if (Time.frameCount - lastFrame <= myCooldownFrames) continue;
            }

            _lastHitFrameByBall[id] = Time.frameCount;

            Vector3 toBall = ball.worldCenterOfMass - p1;
            Vector3 n = Vector3.Dot(toBall, faceN) >= 0.0f ? faceN : -faceN;

            Vector3 v = ball.linearVelocity;
            Vector3 rel = v - swingVel;
            Vector3 reflectedRel = Vector3.Reflect(rel, n) * myRestitution;

            Vector3 addSwing = swingVel * myAddAlongSwing;
            Vector3 addNormal = n * (swingSpeed * myAddAlongNormal);

            Vector3 newV = reflectedRel + swingVel + addSwing + addNormal;

            float s = newV.magnitude;
            if (s > myMaxBallSpeed) newV = newV * (myMaxBallSpeed / s);

            ball.linearVelocity = newV;

            PortalBall portalBall = ball.GetComponent<PortalBall>();
            if (portalBall != null)
            {
                portalBall.MarkHitByPlayer();
                if (portalBall.Manager != null) portalBall.Manager.AddBounce();
            }
        }

        _lastProbePos = p1;
    }
}
`

---

## 6) Building the Ball Prefab

1. Create BallPrefab.
2. Add Rigidbody and SphereCollider.
3. Rigidbody settings:

   * Collision Detection: Continuous Speculative
   * Interpolate: Interpolate
4. Attach PortalBall script.
5. Assign layer Ball.

<img width="48%" alt="image" src="https://github.com/user-attachments/assets/c0652eb3-fa10-4830-b1a1-e15363c3eb38" />

PortalBall.cs:
`using UnityEngine;

public sealed class PortalBall : MonoBehaviour
{
    public GameManager Manager;
    public PortalInstance SourcePortal;

    public bool WasHitByPlayer { get; private set; }

    public Transform Target; 
    public float FlySpeed; 
    public bool IsPortalFlight; 

    private Rigidbody _rb; 

    private void Awake() 
    {
        _rb = GetComponent<Rigidbody>();
    }

    private void FixedUpdate() 
    {
        if (!IsPortalFlight) return;
        if (_rb == null) return;
        if (Target == null) return;

        _rb.useGravity = false;

        Vector3 toTarget = Target.position - _rb.worldCenterOfMass;
        if (toTarget.sqrMagnitude < 0.0001f) return;

        Vector3 dir = toTarget.normalized;
        _rb.linearVelocity = dir * FlySpeed;
    }

    public void StartPortalFlight(Transform target, float speed) 
    {
        Target = target;
        FlySpeed = speed;
        IsPortalFlight = true;

        if (_rb != null)
        {
            _rb.useGravity = false;
            Vector3 dir = (Target.position - _rb.worldCenterOfMass).normalized;
            _rb.linearVelocity = dir * FlySpeed;
        }
    }

    public void MarkHitByPlayer()
    {
        if (WasHitByPlayer) return;
        WasHitByPlayer = true;

        IsPortalFlight = false; 
        if (_rb != null) _rb.useGravity = true; 

        if (SourcePortal != null)
        {
            SourcePortal.OnBallHitByPlayer(this);
        }
    }
}`
---

## 7) Building the Portal System

### 7.1 Portal prefab hierarchy

* PortalPrefab
 * Collider
  * VisualRoot

    * Outline
  * BallSpawn

Details:

* VisualRoot: rotate visuals here if the portal appears sideways
* Outline: border mesh renderer (used for color changes)
* BallSpawn: spawn point for the ball, typically localPosition

<img width="48%" alt="image" src="https://github.com/user-attachments/assets/49ba3a1c-58c1-4204-a81e-2f2179a4bb58" />

### 7.2 PortalInstance script

1. Attach PortalInstance to PortalPrefab root.
2. Assign BorderRenderer to Outline renderer.
3. Assign BallSpawn to BallSpawn transform.

PortalInstance.cs:
`using System.Collections;
using UnityEngine;

public sealed class PortalInstance : MonoBehaviour
{
    public GameManager Manager;
    public PortalBall BallPrefab;

    public Renderer BorderRenderer;
    public Transform BallSpawn;

    public Color ChargingColor = Color.cyan;
    public Color ReadyColor = Color.green;

    public float GrowTime = 0.7f;
    public float ShootDelay = 0.15f;

    public float CloseTime = 0.4f;

    private PortalBall _currentBall;

    public void Begin()
    {
        if (BorderRenderer != null) BorderRenderer.material.color = ChargingColor;
        transform.localScale = Vector3.one * 0.001f;
        StartCoroutine(GrowRoutine());
    }

    private IEnumerator GrowRoutine()
    {
        float t = 0.0f;
        while (t < GrowTime)
        {
            t += Time.deltaTime;
            float a = Mathf.Clamp01(t / GrowTime);
            float s = Mathf.SmoothStep(0.001f, 1.0f, a);
            transform.localScale = Vector3.one * s;
            yield return null;
        }

        transform.localScale = Vector3.one;

        if (BorderRenderer != null) BorderRenderer.material.color = ReadyColor;

        yield return new WaitForSeconds(ShootDelay);

        ShootBall();
    }

    private void ShootBall()
    {
        if (BallPrefab == null) return;
        if (Manager == null) return;
        if (_currentBall != null) return;

        Transform spawn = BallSpawn != null ? BallSpawn : transform;

        Vector3 forward = transform.forward.normalized;
        Vector3 startPos = spawn.position - forward * 0.12f;
        Quaternion startRot = Quaternion.LookRotation(forward, Vector3.up);

        PortalBall ball = Instantiate(BallPrefab, startPos, startRot);

        PortalBall pb = ball.GetComponent<PortalBall>(); 
        if (pb != null) 
        {
            pb.Manager = Manager; 
            pb.SourcePortal = this; 
            pb.StartPortalFlight(Manager.PlayerTarget, Manager.GetRandomizedBallSpeed()); 
        }

        _currentBall = ball;
    }


    public void OnBallHitByPlayer(PortalBall ball)
    {
        if (ball == null) return;
        if (ball != _currentBall) return;

        _currentBall = null;

        if (Manager != null)
        {
            Manager.OnBallHitAway(ball, this);
        }

        CloseAndDestroy();
    }

    public void CloseAndDestroy()
    {
        StartCoroutine(CloseRoutine());
    }

    private IEnumerator CloseRoutine()
    {
        float t = 0.0f;
        Vector3 start = transform.localScale;

        while (t < CloseTime)
        {
            t += Time.deltaTime;
            float a = Mathf.Clamp01(t / CloseTime);
            float s = Mathf.SmoothStep(1.0f, 0.001f, a);
            transform.localScale = start * s;
            yield return null;
        }

        Destroy(gameObject);
    }
}
`

---

## 8) GameManager and In-Scene Elements

### 8.1 Scene objects

Create Game Manager Script + a empty GameObject where you attach it.
Then drag all the necessary fields into the Script in the Inspector tab.

`using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.SceneManagement;

public sealed class GameManager : MonoBehaviour
{
    public Camera PlayerCamera;
    public TextMeshProUGUI HudText;

    public PortalInstance PortalPrefab;
    public PortalBall BallPrefab;

    public LayerMask EnvironmentMask = ~0;
    public float MaxRayDistance = 6.0f;

    public int StartLives = 3;
    public float DifficultyRampSeconds = 120.0f;

    public float StartSpawnInterval = 4.0f;
    public float EndSpawnInterval = 1.2f;

    public float StartBallSpeed = 2.2f;
    public float EndBallSpeed = 7.5f;

    public int StartMaxPortals = 1;
    public int EndMaxPortals = 6;

    public Color PortalChargingColor = new Color(0.3f, 0.7f, 1.0f, 1.0f);
    public Color PortalReadyColor = new Color(0.2f, 1.0f, 0.4f, 1.0f);
    
    public Transform PlayerTarget;
    
    public float PortalDistance = 2.0f; 
    public float PortalHorizontalRange = 1.0f; 
    public float PortalVerticalRange = 0.6f; 

    public float BallSpeedJitterMin = 0.85f; 
    public float BallSpeedJitterMax = 1.15f; 



    private readonly List<PortalInstance> _portals = new List<PortalInstance>();

    private int _lives;
    private int _score;
    private int _bounces;
    private int _hitCount;

    private float _timeAlive;
    private float _spawnTimer;

    private bool _gameOver;

    private void Start()
    {
        _lives = StartLives;
        _score = 0;
        _bounces = 0;
        _hitCount = 0;

        _timeAlive = 0.0f;
        _spawnTimer = 0.0f;
        _gameOver = false;

        UpdateHud();
        SpawnPortalInViewArea(); 

    }

    private void Awake() 
    {
        if (PlayerTarget == null)
        {
            Camera cam = Camera.main;
            if (cam != null) PlayerTarget = cam.transform;
        }
    }

    private void Update()
    {
        if (_gameOver) return;
        if (PlayerCamera == null) return;
        if (PortalPrefab == null) return;

        _timeAlive += Time.deltaTime;

        float t = Mathf.Clamp01(_timeAlive / Mathf.Max(0.01f, DifficultyRampSeconds));
        float spawnInterval = Mathf.Lerp(StartSpawnInterval, EndSpawnInterval, t);

        _spawnTimer += Time.deltaTime;
        if (_spawnTimer >= spawnInterval)
        {
            _spawnTimer = 0.0f;

            int maxPortals = Mathf.RoundToInt(Mathf.Lerp(StartMaxPortals, EndMaxPortals, t));
            if (_portals.Count < maxPortals)
            {
                SpawnPortalInViewArea(); 
            }
        }
    }

    public void AddBounce()
    {
        if (_gameOver) return;
        _bounces += 1;
        UpdateHud();
    }

    public void OnPlayerHit(PortalBall ball)
    {
        if (_gameOver) return;

        _lives -= 1;
        UpdateHud();

        if (_lives <= 0)
        {
            StartCoroutine(GameOverRoutine());
        }
    }

    public PortalInstance SpawnPortalInViewArea() 
    {
        Transform t = PlayerTarget != null ? PlayerTarget : PlayerCamera.transform;

        Vector3 center = t.position + t.forward * PortalDistance;

        float rx = Random.Range(-PortalHorizontalRange, PortalHorizontalRange);
        float ry = Random.Range(-PortalVerticalRange, PortalVerticalRange);

        Vector3 pos = center + t.right * rx + t.up * ry;

        Vector3 lookDir = (t.position - pos).normalized;
        Quaternion rot = Quaternion.LookRotation(lookDir, Vector3.up);

        PortalInstance portal = Instantiate(PortalPrefab, pos, rot);
        portal.Manager = this;
        portal.ChargingColor = PortalChargingColor;
        portal.ReadyColor = PortalReadyColor;
        portal.BallPrefab = BallPrefab;

        RegisterPortal(portal);
        portal.Begin();

        return portal;
    }


    
    public void OnBallHitAway(PortalBall ball, PortalInstance portal)
    {
        if (_gameOver) return;

        _hitCount += 1;
        int add = 100 + (_hitCount - 1) * 10;
        _score += add;

        UpdateHud();

        if (portal != null)
        {
            _portals.Remove(portal);
        }
    }

    public float GetCurrentBallSpeed()
    {
        float t = Mathf.Clamp01(_timeAlive / Mathf.Max(0.01f, DifficultyRampSeconds));
        return Mathf.Lerp(StartBallSpeed, EndBallSpeed, t);
    }

    public void RegisterPortal(PortalInstance portal)
    {
        if (portal == null) return;
        if (!_portals.Contains(portal)) _portals.Add(portal);
    }

    private void SpawnPortal(bool forceInFront)
    {
        Vector3 pos;
        Quaternion rot;
        GetPortalPose(forceInFront, out pos, out rot);

        PortalInstance portal = Instantiate(PortalPrefab, pos, rot);
        portal.Manager = this;
        portal.ChargingColor = PortalChargingColor;
        portal.ReadyColor = PortalReadyColor;
        portal.BallPrefab = BallPrefab;

        RegisterPortal(portal);
        portal.Begin();
    }

    public float GetRandomizedBallSpeed() 
    {
        float baseSpeed = GetCurrentBallSpeed();
        float m = Random.Range(BallSpeedJitterMin, BallSpeedJitterMax);
        return baseSpeed * m;
    }

    
    private void GetPortalPose(bool forceInFront, out Vector3 pos, out Quaternion rot)
    {
        Transform camT = PlayerCamera.transform;

        Vector3 dir;
        if (forceInFront)
        {
            dir = camT.forward;
        }
        else
        {
            Vector2 r = Random.insideUnitCircle.normalized;
            dir = (camT.forward + camT.right * r.x * 0.9f + camT.up * r.y * 0.25f).normalized;
        }

        Vector3 rayOrigin = camT.position;
        Ray ray = new Ray(rayOrigin, dir);

        bool hitSomething = Physics.Raycast(ray, out RaycastHit hit, MaxRayDistance, EnvironmentMask, QueryTriggerInteraction.Ignore);

        if (hitSomething)
        {
            pos = hit.point + hit.normal * 0.01f;
            rot = Quaternion.LookRotation(-hit.normal, Vector3.up);
            return;
        }

        float dist = forceInFront ? 2.3f : Random.Range(2.0f, 4.0f);
        pos = rayOrigin + dir * dist;
        pos.y = Mathf.Max(0.9f, camT.position.y + Random.Range(-0.2f, 0.4f));
        rot = Quaternion.LookRotation((camT.position - pos).normalized, Vector3.up);
    }

    private IEnumerator GameOverRoutine()
    {
        _gameOver = true;

        if (HudText != null)
        {
            HudText.text = "Game Over";
        }

        yield return new WaitForSeconds(3.0f);

        Scene scene = SceneManager.GetActiveScene();
        SceneManager.LoadScene(scene.name);
    }

    private void UpdateHud()
    {
        if (HudText == null) return;
        HudText.text = "Score: " + _score + "\nBounces: " + _bounces + "\nLife: " + _lives;
    }
}
`

* GameManager (with GameManager.cs)
* UI (world-space canvas + TextMeshPro)
* PlayerHitbox (under CenterEyeAnchor)

### 8.2 Player hitbox

1. Under CenterEyeAnchor create PlayerHitbox.
2. Add SphereCollider (Is Trigger = true, radius ~0.2).
3. Add PlayerHitbox.cs and link the GameManager reference.

<img width="48%" alt="image" src="https://github.com/user-attachments/assets/5ef6ef77-2613-4381-95b9-5f7c6e305bd1" />

PlayerHitbox.cs:
using UnityEngine;

public sealed class PlayerHitbox : MonoBehaviour
{
    public GameManager Manager;

    private void OnTriggerEnter(Collider other)
    {
        PortalBall ball = other.attachedRigidbody != null ? other.attachedRigidbody.GetComponent<PortalBall>() : other.GetComponent<PortalBall>();
        if (ball == null) return;

        if (Manager != null)
        {
            Manager.OnPlayerHit(ball);
        }

        Destroy(ball.gameObject);
    }
}

### 8.3 UI text

Create a TMP text formatted like:

* Score: 0
* Bounces: 0
* Life: 3

Link this TMP text to GameManager’s HUD field.

<img width="48%" alt="image" src="https://github.com/user-attachments/assets/ff662535-3382-420a-85a6-0577921df494" />

---

## 9) Gameplay and Difficulty

### 9.1 Portal spawning in a view-area

The GameManager spawns portals in a rectangular area in front of the player:

* PortalDistance controls how far in front
* PortalHorizontalRange controls left/right offset
* PortalVerticalRange controls up/down offset

Each portal is rotated to face the player.

### 9.2 Ball flight and the physics switch

* The portal spawns a ball and starts “portal flight”:

  * gravity off
  * velocity continuously points toward PlayerTarget
* When hit:

  * the racket calls MarkHitByPlayer()
  * portal flight stops
  * gravity turns on
  * the portal closes immediately

### 9.3 Difficulty ramp

Over time:

* spawn interval decreases
* maximum active portals increases
* base ball speed increases
* optional per-ball jitter adds variety

<img width="48%" src="https://github.com/user-attachments/assets/05d22364-16c9-4d9d-96dc-e526fc001193" />

---


## Troubleshooting; If things start getting difficult

* Passthrough stopped in Link: check Beta toggles and restart Link.
* Portals appear sideways: rotate VisualRoot, not the PortalPrefab root.
* Balls not flying toward player: verify PlayerTarget reference (CenterEyeAnchor).
* Balls tunneling through racket: use sweep hit script + continuous collision + thicker face collider.
* Portal visible only in one eye: usually shader/camera incompatibility; test with a simple URP/Lit material and remove any portal-camera/rendertexture pipeline components.

---

## Showcase

Here is the final showcase video of the project. Keep in mind that due the limitations of the passthrough in Link Mode, the passthrough coudn't be recorded with it:

Also this was recorded with Oculus Mirror so that's why no Portal shows up, but in VR View this works fine and you can see the Portals spawn in:

https://github.com/user-attachments/assets/9065bd59-38cc-4c4f-80d9-873710ceef9b


---