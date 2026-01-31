<html>
<body>
<!--StartFragment--><html><head></head><body><h1>VR Wizard Defense - Spatial Computing Cookbook Recipe</h1>
<blockquote>
<p><strong>Difficulty:</strong> Intermediate<br>
<strong>Platform:</strong> Meta Quest (Unity 6000.2.X+)</p>
</blockquote>
<h2>What You'll Build</h2>
<p>A hand-tracked VR defense game where you're a wizard protecting yourself from enemy hordes using gesture-based spells: conjure protective walls by raising your hands and create reflecting shields by bringing your palms together.</p>
<p><strong>Core Mechanics:</strong></p>
<ul>
<li><strong>Wall Conjuring</strong> - Raise hand upward to spawn scalable barrier walls</li>
<li><strong>Shield Reflection</strong> - Bring palms together to create projectile-reflecting shields</li>
<li><strong>Enemy Waves</strong> - Physics-based enemies that spawn infinitely and shoot at you</li>
<li><strong>Projectile System</strong> - Reflected projectiles damage enemies with their own weapons</li>
</ul>
<hr>
<h2>Ingredients (Prerequisites)</h2>
<h3>Required Software</h3>
<ul>
<li><strong>Unity Hub</strong> with Unity 6000.2.X or newer</li>
<li><strong>Meta Quest Developer Account</strong> (<a href="https://developers.meta.com/horizon/documentation/unity/ts-mqdh/">Sign up here</a>)</li>
</ul>
<h3>Unity Packages (Install from Asset Store)</h3>
<ol>
<li><a href="https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169">Meta XR Core SDK</a></li>
<li><a href="https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-264559">Meta XR Interaction SDK</a></li>
<li><a href="https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-ovr-integration-265014">Meta XR Interaction SDK OVR Integration</a></li>
</ol>
<h3>Knowledge Prerequisites</h3>
<ul>
<li>Basic Unity navigation and C# scripting</li>
<li>Understanding of GameObjects, Components, and Prefabs</li>
<li>Familiarity with VR concepts (6DOF tracking, hand tracking)</li>
</ul>
<hr>
<h2>Recipe Steps</h2>
<h3>Step 1: Prepare Your Scene</h3>
<h4>1.1 Create Project</h4>
<ol>
<li>Open Unity Hub</li>
<li>Create new <strong>3D URP</strong> project</li>
<li>Name it "VR_Wizard_Defense"</li>
<li>Select Unity 6000.2.X or newer</li>
</ol>
<h4>1.2 Install Meta XR Packages</h4>
<ol>
<li>Open <strong>Window → Package Manager</strong></li>
<li>Switch to <strong>My Assets</strong></li>
<li>Search and import all three Meta XR packages listed above</li>
<li>Allow Unity to restart if prompted</li>
</ol>
<h4>1.3 Set Up VR Player</h4>
<ol>
<li>Open <strong>Meta → Tools → Building Blocks</strong></li>
<li>Drag <strong>Camera Rig</strong> into Hierarchy</li>
<li>Drag <strong>Hand Tracking</strong> building block directly onto the Camera Rig in Hierarchy</li>
</ol>
<p><strong>Test Point:</strong> Press Play - you should see virtual hand representations</p>
<p><img src="https://github.com/user-attachments/assets/f913c8bd-2691-4a90-b023-26cba01ea54b" alt="Hand Tracking Preview"></p>
<hr>
<h3>Step 2: Build the Wall Spell System</h3>
<p>The wall spell allows players to raise their hand upward to conjure protective barriers that scale based on gesture distance.</p>
<h4>2.1 Create Wall Prefab</h4>
<p><strong>GameObject Setup:</strong></p>
<ol>
<li>Create new <strong>3D Object → Cube</strong>, name it "Wall"</li>
<li>Scale to (2, 1, 0.2) for a thin barrier shape</li>
<li>Create transparent material:
<ul>
<li>Right-click in Project → <strong>Create → Material</strong> → "WallMaterial"</li>
<li>Set Rendering Mode to Transparent</li>
<li>Adjust color and alpha as desired</li>
</ul>
</li>
<li>Apply material to Wall cube</li>
</ol>
<p><strong>Add Wall Script:</strong></p>
<ol>
<li>Create new C# script named <code>Wall.cs</code></li>
<li>Attach to Wall GameObject</li>
<li>Paste the following code:</li>
</ol>
<pre><code class="language-csharp">using UnityEngine;

public class Wall : MonoBehaviour
{
    [Header("Wall Properties")]
    [SerializeField] private float lifetime = 5f;
    [SerializeField] private bool isIndestructible = false;
    
    [Header("Visual Effects")]
    [SerializeField] private GameObject destroyEffectPrefab;
    [SerializeField] private bool fadeOut = true;
    [SerializeField] private float fadeStartTime = 1f;
    
    [Header("Audio")]
    [SerializeField] private AudioClip spawnSound;
    [SerializeField] private AudioClip destroySound;
    
    private float timer = 0f;
    private bool initialized = false;
    private MeshRenderer meshRenderer;
    private Material materialInstance;
    private Color originalColor;
    private AudioSource audioSource;

    private void Awake()
    {
        meshRenderer = GetComponent&lt;MeshRenderer&gt;();
        
        if (meshRenderer != null &amp;&amp; meshRenderer.material != null)
        {
            materialInstance = new Material(meshRenderer.material);
            meshRenderer.material = materialInstance;
            
            if (materialInstance.HasProperty("_Color"))
                originalColor = materialInstance.color;
        }

        audioSource = GetComponent&lt;AudioSource&gt;();
        if (audioSource == null)
        {
            audioSource = gameObject.AddComponent&lt;AudioSource&gt;();
            audioSource.spatialBlend = 1f;
            audioSource.playOnAwake = false;
        }

        if (spawnSound != null &amp;&amp; audioSource != null)
            audioSource.PlayOneShot(spawnSound);
    }

    public void Initialize(float wallLifetime)
    {
        lifetime = wallLifetime;
        initialized = true;
        timer = 0f;
    }

    private void Update()
    {
        if (!initialized || isIndestructible) return;

        timer += Time.deltaTime;

        // Fade out effect
        if (fadeOut &amp;&amp; materialInstance != null &amp;&amp; materialInstance.HasProperty("_Color"))
        {
            float timeUntilDestruction = lifetime - timer;
            
            if (timeUntilDestruction &lt;= fadeStartTime)
            {
                float fadeProgress = 1f - (timeUntilDestruction / fadeStartTime);
                Color fadedColor = originalColor;
                fadedColor.a = Mathf.Lerp(originalColor.a, 0f, fadeProgress);
                materialInstance.color = fadedColor;
            }
        }

        if (timer &gt;= lifetime)
            DestroyWall();
    }

    public void DestroyWall()
    {
        if (destroySound != null &amp;&amp; audioSource != null)
            audioSource.PlayOneShot(destroySound);

        if (destroyEffectPrefab != null)
            Instantiate(destroyEffectPrefab, transform.position, Quaternion.identity);

        Destroy(gameObject, destroySound != null ? destroySound.length : 0f);
    }

    public void TakeDamage(float damage)
    {
        if (!isIndestructible)
            DestroyWall();
    }
}
</code></pre>
<p><strong>Key Features:</strong></p>
<ul>
<li>Automatic lifetime management with fade-out</li>
<li>Optional destroy effects and audio</li>
<li>Damage detection for projectiles</li>
</ul>
<ol start="5">
<li>Save as Prefab: Drag Wall from Hierarchy to Project window</li>
</ol>
<h4>2.2 Create Wall Spawn Indicator</h4>
<ol>
<li>Create <strong>3D Object → Quad</strong>, name it "WallIndicator"</li>
<li>Rotate 90° on X-axis to lay flat</li>
<li>Scale to (1, 1, 1)</li>
<li>Create bright colored material for visibility</li>
<li>Apply material and save as Prefab</li>
<li>Delete from scene (will be spawned by script)</li>
</ol>
<h4>2.3 Implement Wall Spell Casting</h4>
<p><strong>Add Hand Tracker Class:</strong></p>
<p>This helper class tracks upward hand movement to determine when to spawn walls.</p>
<pre><code class="language-csharp">using System.Collections.Generic;
using UnityEngine;

public class HandTracker
{
    private List&lt;Vector3&gt; trackingPoints;
    private Vector3 lastTrackedPosition;
    private float distanceThreshold;
    private float timeout;
    private float timeSinceLastMovement;
    private bool isActive;
    private float totalUpwardMovement;
    
    public bool IsActive =&gt; isActive;
    public float TotalUpwardMovement =&gt; totalUpwardMovement;
    public bool ShowIndicator { get; private set; }
    public bool CanSpawnWall { get; private set; }

    public HandTracker(float distanceThreshold, float timeout)
    {
        this.distanceThreshold = distanceThreshold;
        this.timeout = timeout;
        trackingPoints = new List&lt;Vector3&gt;();
        Reset();
    }

    public void Update(Vector3 currentPosition, float deltaTime)
    {
        if (trackingPoints.Count == 0)
        {
            trackingPoints.Add(currentPosition);
            lastTrackedPosition = currentPosition;
            timeSinceLastMovement = 0f;
            return;
        }

        float distanceMoved = Vector3.Distance(currentPosition, lastTrackedPosition);
        
        if (distanceMoved &gt;= distanceThreshold)
        {
            trackingPoints.Add(currentPosition);
            lastTrackedPosition = currentPosition;
            timeSinceLastMovement = 0f;
            isActive = true;
            CalculateUpwardMovement();
        }
        else
        {
            timeSinceLastMovement += deltaTime;
            
            if (timeSinceLastMovement &gt;= timeout)
            {
                Reset();
                return;
            }
        }

        UpdateFlags();
    }

    private void CalculateUpwardMovement()
    {
        if (trackingPoints.Count &lt; 2)
        {
            totalUpwardMovement = 0f;
            return;
        }

        totalUpwardMovement = 0f;
        for (int i = 1; i &lt; trackingPoints.Count; i++)
        {
            float deltaY = trackingPoints[i].y - trackingPoints[i - 1].y;
            if (deltaY &gt; 0)
                totalUpwardMovement += deltaY;
        }
    }

    private void UpdateFlags()
    {
        ShowIndicator = totalUpwardMovement &gt;= 0.10f; // 10cm threshold
        CanSpawnWall = totalUpwardMovement &gt;= 0.20f;  // 20cm threshold
    }

    private void Reset()
    {
        trackingPoints.Clear();
        isActive = false;
        totalUpwardMovement = 0f;
        timeSinceLastMovement = 0f;
        ShowIndicator = false;
        CanSpawnWall = false;
    }
}
</code></pre>
<p><strong>Create Main Wall Spell Controller:</strong></p>
<ol>
<li>Select <strong>Camera Rig</strong> in Hierarchy</li>
<li>Add Component → New Script → <code>WallSpell.cs</code></li>
<li>Paste the following code:</li>
</ol>
<pre><code class="language-csharp">using UnityEngine;
using System.Collections;

public class WallSpell : MonoBehaviour
{
    [Header("VR References")]
    [SerializeField] private Transform vrHead;
    [SerializeField] private Transform leftHand;
    [SerializeField] private Transform rightHand;
    
    [Header("Wall Settings")]
    [SerializeField] private GameObject wallPrefab;
    [SerializeField] private float wallLifetime = 5f;
    [SerializeField] private LayerMask floorLayerMask;
    [SerializeField] private float maxRaycastDistance = 50f;
    
    [Header("Hand Gesture Settings")]
    [SerializeField] private float trackingDistanceThreshold = 0.05f;
    [SerializeField] private float indicatorThreshold = 0.10f;
    [SerializeField] private float wallSpawnThreshold = 0.20f;
    [SerializeField] private float gestureTimeout = 2f;
    [SerializeField] private float minWallScale = 0.5f;
    [SerializeField] private float maxWallScale = 3f;
    [SerializeField] private float scaleMultiplier = 5f;
    
    [Header("Cooldown")]
    [SerializeField] private float cooldownTime = 2f;
    
    [Header("Visual Feedback")]
    [SerializeField] private GameObject spawnIndicatorPrefab;
    [SerializeField] private bool showDebugRay = true;
    
    private float leftHandCooldown = 0f;
    private float rightHandCooldown = 0f;
    private GameObject currentLeftWall;
    private GameObject currentRightWall;
    private Vector3 currentSpawnPoint;
    private bool hasValidSpawnPoint = false;
    private GameObject spawnIndicator;
    
    private HandTracker leftHandTracker;
    private HandTracker rightHandTracker;

    private void Start()
    {
        if (vrHead == null)
        {
            Camera mainCam = Camera.main;
            if (mainCam != null)
                vrHead = mainCam.transform;
        }
        
        if (spawnIndicatorPrefab != null)
        {
            spawnIndicator = Instantiate(spawnIndicatorPrefab);
            spawnIndicator.SetActive(false);
        }
        
        leftHandTracker = new HandTracker(trackingDistanceThreshold, gestureTimeout);
        rightHandTracker = new HandTracker(trackingDistanceThreshold, gestureTimeout);
    }

    private void Update()
    {
        if (leftHandCooldown &gt; 0f) leftHandCooldown -= Time.deltaTime;
        if (rightHandCooldown &gt; 0f) rightHandCooldown -= Time.deltaTime;

        UpdateSpawnPoint();

        if (leftHand != null)
        {
            leftHandTracker.Update(leftHand.position, Time.deltaTime);
            CheckHandGesture(leftHandTracker, ref currentLeftWall, ref leftHandCooldown, true);
        }

        if (rightHand != null)
        {
            rightHandTracker.Update(rightHand.position, Time.deltaTime);
            CheckHandGesture(rightHandTracker, ref currentRightWall, ref rightHandCooldown, false);
        }
        
        if (spawnIndicator != null)
        {
            bool showIndicator = hasValidSpawnPoint &amp;&amp; 
                                (leftHandTracker.ShowIndicator || rightHandTracker.ShowIndicator);
            spawnIndicator.SetActive(showIndicator);
            
            if (showIndicator)
                spawnIndicator.transform.position = currentSpawnPoint;
        }
    }

    private void UpdateSpawnPoint()
    {
        if (vrHead == null)
        {
            hasValidSpawnPoint = false;
            return;
        }

        Ray ray = new Ray(vrHead.position, vrHead.forward);
        RaycastHit hit;

        if (Physics.Raycast(ray, out hit, maxRaycastDistance, floorLayerMask))
        {
            currentSpawnPoint = hit.point;
            hasValidSpawnPoint = true;
            
            if (showDebugRay)
                Debug.DrawLine(vrHead.position, hit.point, Color.blue);
        }
        else
        {
            hasValidSpawnPoint = false;
            
            if (showDebugRay)
                Debug.DrawRay(vrHead.position, vrHead.forward * maxRaycastDistance, Color.red);
        }
    }

    private void CheckHandGesture(HandTracker tracker, ref GameObject activeWall, 
                                  ref float cooldown, bool isLeftHand)
    {
        if (!hasValidSpawnPoint) return;
        if (cooldown &gt; 0f &amp;&amp; activeWall == null) return;

        if (activeWall == null &amp;&amp; tracker.CanSpawnWall &amp;&amp; cooldown &lt;= 0f)
        {
            float wallScale = CalculateWallScale(tracker.TotalUpwardMovement);
            SpawnWall(ref activeWall, wallScale, isLeftHand);
            cooldown = cooldownTime;
        }
        else if (activeWall != null &amp;&amp; tracker.IsActive)
        {
            float wallScale = CalculateWallScale(tracker.TotalUpwardMovement);
            UpdateWallScale(activeWall, wallScale);
        }
        else if (activeWall != null &amp;&amp; !tracker.IsActive)
        {
            FinalizeWall(ref activeWall);
        }
    }

    private float CalculateWallScale(float totalUpwardMovement)
    {
        float additionalMovement = Mathf.Max(0f, totalUpwardMovement - wallSpawnThreshold);
        float normalizedMovement = Mathf.Clamp01(additionalMovement * scaleMultiplier);
        return Mathf.Lerp(minWallScale, maxWallScale, normalizedMovement);
    }

    private void SpawnWall(ref GameObject wall, float scale, bool isLeftHand)
    {
        if (wallPrefab == null) return;

        wall = Instantiate(wallPrefab, currentSpawnPoint, Quaternion.identity);
        wall.transform.localScale = new Vector3(wall.transform.localScale.x, scale, 
                                                wall.transform.localScale.z);
        
        Vector3 directionToPlayer = vrHead.position - currentSpawnPoint;
        directionToPlayer.y = 0;
        if (directionToPlayer.magnitude &gt; 0.01f)
            wall.transform.rotation = Quaternion.LookRotation(directionToPlayer);
    }

    private void UpdateWallScale(GameObject wall, float newScale)
    {
        if (wall == null) return;
        Vector3 currentScale = wall.transform.localScale;
        wall.transform.localScale = new Vector3(currentScale.x, newScale, currentScale.z);
    }

    private void FinalizeWall(ref GameObject wall)
    {
        if (wall == null) return;

        Wall wallComponent = wall.GetComponent&lt;Wall&gt;();
        if (wallComponent != null)
            wallComponent.Initialize(wallLifetime);
        else
            Destroy(wall, wallLifetime);

        wall = null;
    }
}
</code></pre>
<p><strong>Configure the Component:</strong></p>
<ol>
<li>
<p>In Inspector, assign:</p>
<ul>
<li><strong>VR Head:</strong> Camera Rig → OVRCameraRig → TrackingSpace → CenterEyeAnchor</li>
<li><strong>Left Hand:</strong> Camera Rig → OVRCameraRig → TrackingSpace → LeftHandAnchor</li>
<li><strong>Right Hand:</strong> Camera Rig → OVRCameraRig → TrackingSpace → RightHandAnchor</li>
<li><strong>Wall Prefab:</strong> Your Wall prefab</li>
<li><strong>Spawn Indicator Prefab:</strong> Your WallIndicator prefab</li>
<li><strong>Floor Layer Mask:</strong> Select "Default" or create a "Floor" layer</li>
</ul>
</li>
<li>
<p>Create a floor plane:</p>
<ul>
<li><strong>3D Object → Plane</strong>, scale to (10, 1, 10)</li>
<li>Ensure it's on the layer selected in Floor Layer Mask</li>
</ul>
</li>
</ol>
<p><strong>Test Point:</strong> Press Play, raise your hand slowly - indicator should appear at 10cm, wall spawns at 20cm</p>
<hr>
<h3>Step 3: Build the Shield Spell System</h3>
<p>The shield allows players to create a projectile-reflecting barrier by bringing their palms together.</p>
<h4>3.1 Create Shield Prefab</h4>
<p><strong>GameObject Setup:</strong></p>
<ol>
<li>Create <strong>3D Object → Quad</strong>, name it "Shield"</li>
<li>Scale to (1, 1, 1)</li>
<li>Add <strong>Box Collider</strong> component
<ul>
<li>Check <strong>Is Trigger</strong></li>
<li>Adjust size to match Quad</li>
</ul>
</li>
<li>Add <strong>Rigidbody</strong> component
<ul>
<li>Uncheck <strong>Use Gravity</strong></li>
<li>Check <strong>Is Kinematic</strong></li>
</ul>
</li>
<li>Create shield material (semi-transparent, bright color)</li>
<li>Apply material</li>
</ol>
<p><strong>Add Shield Script:</strong></p>
<pre><code class="language-csharp">using UnityEngine;

public class Shield : MonoBehaviour
{
    [Header("Shield Properties")]
    [SerializeField] private int maxHits = 4;
    [SerializeField] private bool blockAllProjectiles = false;
    
    [Header("Visual Effects")]
    [SerializeField] private GameObject destroyEffectPrefab;
    
    [Header("Audio")]
    [SerializeField] private AudioClip blockSound;
    [SerializeField] private AudioClip destroySound;
    
    private ShieldSpell spellController;
    private int currentHits = 0;
    private AudioSource audioSource;

    private void Awake()
    {
        audioSource = GetComponent&lt;AudioSource&gt;();
        if (audioSource == null)
        {
            audioSource = gameObject.AddComponent&lt;AudioSource&gt;();
            audioSource.spatialBlend = 1f;
            audioSource.playOnAwake = false;
        }
    }

    public void Initialize(ShieldSpell controller)
    {
        spellController = controller;
    }

    private void OnTriggerEnter(Collider other)
    {
        Projectile projectile = other.GetComponent&lt;Projectile&gt;();
        if (projectile != null)
        {
            HandleProjectileBlock(projectile, other);
        }
    }

    private void HandleProjectileBlock(Projectile projectile, Collider projectileCollider)
    {
        if (blockSound != null &amp;&amp; audioSource != null)
            audioSource.PlayOneShot(blockSound);

        ReflectProjectile(projectile, projectileCollider);

        if (!blockAllProjectiles)
        {
            currentHits++;
            
            if (currentHits &gt;= maxHits)
                DestroyShield();
        }
    }

    private void ReflectProjectile(Projectile projectile, Collider projectileCollider)
    {
        Rigidbody projectileRb = projectileCollider.GetComponent&lt;Rigidbody&gt;();
        if (projectileRb == null) return;

        Vector3 incomingDirection = projectileRb.linearVelocity.normalized;
        Vector3 shieldNormal = transform.forward;
        Vector3 reflectedDirection = Vector3.Reflect(incomingDirection, shieldNormal);

        float projectileSpeed = projectileRb.linearVelocity.magnitude;

        // Re-initialize projectile with reflected direction (owner = null)
        projectile.Initialize(reflectedDirection, null);
        projectileRb.linearVelocity = reflectedDirection * projectileSpeed;
    }

    private void DestroyShield()
    {
        if (destroySound != null &amp;&amp; audioSource != null)
            audioSource.PlayOneShot(destroySound);

        if (destroyEffectPrefab != null)
            Instantiate(destroyEffectPrefab, transform.position, Quaternion.identity);

        if (spellController != null)
            spellController.DestroyShield();
        else
            Destroy(gameObject);
    }
}
</code></pre>
<ol start="7">
<li>Save as Prefab</li>
</ol>
<h4>3.2 Implement Shield Spell Casting</h4>
<ol>
<li>Select <strong>Camera Rig</strong> in Hierarchy</li>
<li>Add Component → New Script → <code>ShieldSpell.cs</code></li>
<li>Paste the following code:</li>
</ol>
<pre><code class="language-csharp">using UnityEngine;
using System.Collections;

public class ShieldSpell : MonoBehaviour
{
    [Header("OVR Hand References")]
    [SerializeField] private Transform leftHandPalm;
    [SerializeField] private Transform rightHandPalm;
    
    [Header("Shield Settings")]
    [SerializeField] private GameObject shieldPrefab;
    [SerializeField] private float activationDistance = 0.1f;
    [SerializeField] private float activationHoldTime = 0.5f;
    [SerializeField] private float shieldLifetime = 10f;
    [SerializeField] private float minShieldScale = 0.3f;
    [SerializeField] private float maxShieldScale = 3f;
    
    [Header("Visual Feedback")]
    [SerializeField] private bool showDebugLines = true;
    
    private GameObject activeShield;
    private bool isCharging = false;
    private float chargeTimer = 0f;
    private bool shieldActive = false;

    private void Update()
    {
        if (leftHandPalm == null || rightHandPalm == null) return;

        float palmDistance = Vector3.Distance(leftHandPalm.position, rightHandPalm.position);

        if (palmDistance &lt;= activationDistance &amp;&amp; !shieldActive)
        {
            if (!isCharging)
            {
                isCharging = true;
                chargeTimer = 0f;
            }

            chargeTimer += Time.deltaTime;

            if (chargeTimer &gt;= activationHoldTime)
                ActivateShield();
        }
        else
        {
            if (isCharging &amp;&amp; !shieldActive)
            {
                isCharging = false;
                chargeTimer = 0f;
            }
        }

        if (shieldActive &amp;&amp; activeShield != null)
            UpdateShield();
    }

    private void ActivateShield()
    {
        if (shieldPrefab == null) return;

        Vector3 spawnPosition = (leftHandPalm.position + rightHandPalm.position) / 2f;
        Vector3 direction = rightHandPalm.position - leftHandPalm.position;
        Quaternion rotation = Quaternion.LookRotation(Vector3.Cross(direction, Vector3.up), Vector3.up);

        activeShield = Instantiate(shieldPrefab, spawnPosition, rotation);
        
        Shield shieldComponent = activeShield.GetComponent&lt;Shield&gt;();
        if (shieldComponent != null)
            shieldComponent.Initialize(this);

        isCharging = false;
        shieldActive = true;

        StartCoroutine(DestroyShieldAfterTime());
    }

    private void UpdateShield()
    {
        if (activeShield == null) return;

        Vector3 midpoint = (leftHandPalm.position + rightHandPalm.position) / 2f;
        activeShield.transform.position = midpoint;

        Vector3 direction = rightHandPalm.position - leftHandPalm.position;
        if (direction.magnitude &gt; 0.01f)
        {
            Quaternion rotation = Quaternion.LookRotation(Vector3.Cross(direction, Vector3.up), Vector3.up);
            activeShield.transform.rotation = rotation;
        }

        float handDistance = Vector3.Distance(leftHandPalm.position, rightHandPalm.position);
        float scale = Mathf.Clamp(handDistance, minShieldScale, maxShieldScale);
        activeShield.transform.localScale = new Vector3(scale * 2, scale, scale * 2);
    }

    private IEnumerator DestroyShieldAfterTime()
    {
        yield return new WaitForSeconds(shieldLifetime);
        DestroyShield();
    }

    public void DestroyShield()
    {
        if (activeShield != null)
        {
            Destroy(activeShield);
            activeShield = null;
        }
        shieldActive = false;
    }

    private void OnDrawGizmos()
    {
        if (!showDebugLines || leftHandPalm == null || rightHandPalm == null) return;

        Gizmos.color = isCharging ? Color.yellow : (shieldActive ? Color.cyan : Color.white);
        Gizmos.DrawLine(leftHandPalm.position, rightHandPalm.position);
        Gizmos.DrawWireSphere(leftHandPalm.position, 0.02f);
        Gizmos.DrawWireSphere(rightHandPalm.position, 0.02f);
        
        Gizmos.color = Color.green;
        Gizmos.DrawWireSphere(leftHandPalm.position, activationDistance);
    }
}
</code></pre>
<p><strong>Configure the Component:</strong></p>
<ol>
<li>Assign same hand transforms as Wall Spell</li>
<li>Assign <strong>Shield Prefab</strong></li>
<li>Adjust activation distance and timing as desired</li>
</ol>
<p><strong>Test Point:</strong> Press Play, bring palms together and hold - shield should appear and follow your hands</p>
<hr>
<h3>Step 4: Create the Projectile System</h3>
<h4>4.1 Create Projectile Prefab</h4>
<ol>
<li>Create <strong>3D Object → Sphere</strong>, name it "Projectile", scale to (0.2, 0.2, 0.2)</li>
<li>Add <strong>Sphere Collider</strong>, check <strong>Is Trigger</strong></li>
<li>Add <strong>Rigidbody</strong>:
<ul>
<li>Uncheck <strong>Use Gravity</strong></li>
<li>Set <strong>Collision Detection</strong> to "Continuous Dynamic"</li>
</ul>
</li>
<li>Create bright colored material and apply</li>
<li>Add the Projectile script:</li>
</ol>
<pre><code class="language-csharp">using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public class Projectile : MonoBehaviour
{
    [Header("Projectile Settings")]
    [SerializeField] private float speed = 20f;
    [SerializeField] private float damage = 10f;
    [SerializeField] private float lifetime = 5f;
    [SerializeField] private bool destroyOnHit = true;
    
    [Header("Visual")]
    [SerializeField] private GameObject hitEffectPrefab;
    
    private Rigidbody rb;
    private GameObject owner;
    private Vector3 direction;

    private void Awake()
    {
        rb = GetComponent&lt;Rigidbody&gt;();
        rb.useGravity = false;
        rb.collisionDetectionMode = CollisionDetectionMode.ContinuousDynamic;
        
        Destroy(gameObject, lifetime);
    }

    public void Initialize(Vector3 shootDirection, GameObject projectileOwner)
    {
        direction = shootDirection.normalized;
        owner = projectileOwner;
        rb.linearVelocity = direction * speed;
        
        if (direction != Vector3.zero)
            transform.rotation = Quaternion.LookRotation(direction);
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject == owner) return;
        
        Shield shield = other.GetComponent&lt;Shield&gt;();
        if (shield != null) return;
        
        IDamageable damageable = other.GetComponent&lt;IDamageable&gt;();
        if (damageable != null)
        {
            damageable.TakeDamage(damage);
        }
        else
        {
            Enemy enemy = other.GetComponent&lt;Enemy&gt;();
            if (enemy != null)
                enemy.TakeDamage(damage);
        }
        
        if (hitEffectPrefab != null)
            Instantiate(hitEffectPrefab, transform.position, Quaternion.identity);
        
        if (destroyOnHit)
            Destroy(gameObject);
    }
}

public interface IDamageable
{
    void TakeDamage(float damage);
}
</code></pre>
<ol start="6">
<li>Save as Prefab</li>
</ol>
<hr>
<h3>Step 5: Build the Enemy System</h3>
<h4>5.1 Create Enemy Prefab</h4>
<ol>
<li>Create <strong>3D Object → Capsule</strong>, name it "Enemy"</li>
<li>Add <strong>Capsule Collider</strong> and <strong>Rigidbody</strong></li>
<li>Create enemy material (contrasting color) and apply</li>
<li>Create empty child GameObject named "FirePoint", position it at (0, 0, 0.5) relative to enemy</li>
<li>Add Enemy script:</li>
</ol>
<pre><code class="language-csharp">using System;
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public class Enemy : MonoBehaviour
{
    [Header("Movement")]
    [SerializeField] private float moveSpeed = 5f;
    
    [Header("Combat")]
    [SerializeField] private GameObject projectilePrefab;
    [SerializeField] private Transform firePoint;
    [SerializeField] private float shootInterval = 1.5f;
    [SerializeField] private float shootRange = 30f;
    
    [Header("Health")]
    [SerializeField] private float maxHealth = 100f;
    
    private Transform target;
    private Rigidbody rb;
    private float shootTimer;
    private float currentHealth;
    
    public event Action OnEnemyDestroyed;

    private void Awake()
    {
        rb = GetComponent&lt;Rigidbody&gt;();
        rb.useGravity = true;
        rb.constraints = RigidbodyConstraints.FreezeRotationX | RigidbodyConstraints.FreezeRotationZ;
        
        currentHealth = maxHealth;
        
        if (firePoint == null)
        {
            GameObject firePointObj = new GameObject("FirePoint");
            firePointObj.transform.SetParent(transform);
            firePointObj.transform.localPosition = Vector3.forward * 0.5f;
            firePoint = firePointObj.transform;
        }
    }

    public void SetTarget(Transform newTarget)
    {
        target = newTarget;
    }

    private void Update()
    {
        if (target == null) return;
        
        Vector3 directionToTarget = (target.position - transform.position).normalized;
        if (directionToTarget != Vector3.zero)
        {
            Quaternion lookRotation = Quaternion.LookRotation(directionToTarget);
            transform.rotation = Quaternion.Slerp(transform.rotation, lookRotation, Time.deltaTime * 5f);
        }
        
        shootTimer += Time.deltaTime;
        float distanceToTarget = Vector3.Distance(transform.position, target.position);
        
        if (shootTimer &gt;= shootInterval &amp;&amp; distanceToTarget &lt;= shootRange)
        {
            Shoot();
            shootTimer = 0f;
        }
    }

    private void FixedUpdate()
    {
        if (target == null) return;
        
        Vector3 directionToTarget = target.position - transform.position;
        directionToTarget.y = 0;
        directionToTarget.Normalize();
        
        Vector3 targetVelocity = directionToTarget * moveSpeed;
        targetVelocity.y = rb.linearVelocity.y;
        
        rb.linearVelocity = targetVelocity;
    }

    private void Shoot()
    {
        if (projectilePrefab == null || target == null) return;
        
        GameObject projectile = Instantiate(projectilePrefab, firePoint.position, firePoint.rotation);
        
        Projectile projectileScript = projectile.GetComponent&lt;Projectile&gt;();
        if (projectileScript != null)
        {
            Vector3 shootDirection = (target.position - firePoint.position).normalized;
            projectileScript.Initialize(shootDirection, gameObject);
        }
    }

    public void TakeDamage(float damage)
    {
        currentHealth -= damage;
        Die();
    }

    private void Die()
    {
        OnEnemyDestroyed?.Invoke();
        Destroy(gameObject);
    }

    private void OnDrawGizmosSelected()
    {
        Gizmos.color = Color.yellow;
        Gizmos.DrawWireSphere(transform.position, shootRange);
    }
}
</code></pre>
<ol start="6">
<li>In Inspector, assign <strong>Projectile Prefab</strong></li>
<li>Save as Prefab</li>
</ol>
<h4>5.2 Create Enemy Spawner</h4>
<ol>
<li>Create <strong>Empty GameObject</strong> in scene, name it "EnemySpawner"</li>
<li>Position at (0, 0, 0)</li>
<li>Add new script <code>EnemySpawner.cs</code>:</li>
</ol>
<pre><code class="language-csharp">using UnityEngine;

public class EnemySpawner : MonoBehaviour
{
    [Header("Spawn Settings")]
    [SerializeField] private GameObject enemyPrefab;
    [SerializeField] private Transform target;
    [SerializeField] private float spawnRadius = 50f;
    [SerializeField] private float spawnInterval = 2f;
    [SerializeField] private int maxEnemies = 20;
    
    [Header("Visual Debug")]
    [SerializeField] private bool showSpawnSphere = true;
    
    private float spawnTimer;
    private int currentEnemyCount;

    private void Start()
    {
        if (target == null)
        {
            Debug.LogWarning("No target assigned - using spawner position");
            target = transform;
        }
    }

    private void Update()
    {
        spawnTimer += Time.deltaTime;
        
        if (spawnTimer &gt;= spawnInterval &amp;&amp; currentEnemyCount &lt; maxEnemies)
        {
            SpawnEnemy();
            spawnTimer = 0f;
        }
    }

    private void SpawnEnemy()
    {
        if (enemyPrefab == null) return;
        
        Vector3 randomDirection = Random.onUnitSphere;
        Vector3 spawnPosition = transform.position + randomDirection * spawnRadius;
        spawnPosition.y = 0f;
        
        GameObject enemy = Instantiate(enemyPrefab, spawnPosition, Quaternion.identity);
        
        Enemy enemyScript = enemy.GetComponent&lt;Enemy&gt;();
        if (enemyScript != null)
        {
            enemyScript.SetTarget(target);
            enemyScript.OnEnemyDestroyed += OnEnemyDestroyed;
        }
        
        currentEnemyCount++;
    }
    
    private void OnEnemyDestroyed()
    {
        currentEnemyCount--;
    }

    private void OnDrawGizmos()
    {
        if (!showSpawnSphere) return;
        Gizmos.color = new Color(1f, 0f, 0f, 0.3f);
        Gizmos.DrawWireSphere(transform.position, spawnRadius);
    }
}
</code></pre>
<ol start="4">
<li>In Inspector, assign:
<ul>
<li><strong>Enemy Prefab:</strong> Your Enemy prefab</li>
<li><strong>Target:</strong> Camera Rig → OVRCameraRig → TrackingSpace → CenterEyeAnchor</li>
<li>Adjust spawn settings as desired</li>
</ul>
</li>
</ol>
<hr>
<h2>Testing &amp; Troubleshooting</h2>
<h3>Common Issues</h3>

Problem | Solution
-- | --
Hands not visible | Ensure Hand Tracking building block is child of Camera Rig
Walls spawn at wrong location | Check Floor Layer Mask matches your floor object's layer
Shield doesn't reflect | Verify Shield has Box Collider set to "Is Trigger"
Projectiles pass through walls | Add collider to Wall prefab (not trigger)
Enemies don't spawn | Ensure Enemy Spawner has valid target and enemy prefab


<h3>Performance Tips</h3>
<ul>
<li>Limit max enemies to 15-20 for smooth performance</li>
<li>Use object pooling for projectiles in production</li>
<li>Reduce particle effects if frame rate drops</li>
<li>Test on actual Quest hardware for accurate performance</li>
</ul>
<hr>
<h2>Extensions &amp; Challenges</h2>
<h3>Beginner Extensions</h3>
<ol>
<li><strong>Add sound effects</strong> - Populate audio clip fields in Wall, Shield, and Projectile scripts</li>
<li><strong>Create particle effects</strong> - Add destruction effects using Unity's Particle System</li>
<li><strong>Visual polish</strong> - Improve materials with shaders and textures</li>
</ol>
<h3>Intermediate Challenges</h3>
<ol>
<li><strong>Implement object pooling</strong> for projectiles to improve performance</li>
<li><strong>Add enemy types</strong> with different behaviors (fast/slow, melee/ranged)</li>
<li><strong>Create a scoring system</strong> that tracks enemies defeated</li>
<li><strong>Add health system</strong> for player with game over state</li>
</ol>
<h3>Advanced Projects</h3>
<ol>
<li><strong>Implement different spell types</strong> (fireballs, lightning, ice walls)</li>
<li><strong>Create combo system</strong> - chain gestures for powerful spells</li>
<li><strong>Add wave-based difficulty</strong> - progressively harder enemy spawns</li>
<li><strong>Implement hand pose detection</strong> for more complex spell casting gestures</li>
</ol>
<hr>
<h2>Key Learning Outcomes</h2>
<p>After completing this recipe, you should understand:</p>
<ul>
<li><strong>Hand tracking integration</strong> in Unity VR using Meta XR SDK</li>
<li><strong>Gesture recognition</strong> through position tracking and thresholds</li>
<li><strong>Physics-based interactions</strong> for projectile reflection and collision</li>
<li><strong>VR interaction design</strong> principles for intuitive spell casting</li>
<li><strong>Raycasting</strong> for world-space UI placement</li>
<li><strong>Event-driven programming</strong> for game state management</li>
<li><strong>Prefab workflows</strong> for efficient game object management</li>
</ul>
<hr>
<h2>Additional Resources</h2>
<ul>
<li><a href="https://developers.meta.com/horizon/documentation/unity/unity-gs-overview/">Meta XR Documentation</a></li>
<li><a href="https://docs.unity3d.com/Manual/VRBestPractices.html">Unity VR Best Practices</a></li>
<li><a href="https://developers.meta.com/horizon/documentation/unity/unity-handtracking/">Hand Tracking Guidelines</a></li>
</ul>
<hr>
<p><strong>Recipe Complete!</strong> You now have a fully functional VR wizard defense game. Deploy to Quest and start defending yourself with magic! 🧙‍♂️✨</p></body></html><!--EndFragment-->
</body>
