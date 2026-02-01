Simon Höglinger

# Ingredients
Software:
> *  Unity 6000.2.10f1<br>

Hardware:
> *  Android Smartphone (compatible with Google Play Services for AR)
> *  PC/Laptop for Unity

# Project Setup
## Niantic Lightship dev account
1. Create a Niantic Lightship dev account: (https://lightship.dev/signin/create-account)
2. Create a new Project: (https://lightship.dev/account/projects)
## Unity Project
3. Create a new Unity Project:
> *  Version 6000.2.10f1
> *  Universal 3D
## Packages
4. Install the Niantic SDK Packages:
> *  Click Window (in the top menu) > Package Management > Package Manager
> *  Click + > Add package from git URL [Package](https://github.com/niantic-lightship/ardk-upm.git)
5. Authenicate Niantic SDK in Unity
> *  Click Lightship (in the top menu) > Settings
> *  Click Get API Key or open your created Lightship project: [Projects](https://lightship.dev/account/projects)
> *  Copy the API Key from your Lightship project and paste it in the API Key field <br> <br>
<img width="670" height="207" alt="image" src="https://github.com/user-attachments/assets/e351acd1-1dc0-4918-9b5d-7d947fa1f2f4" /> <br>
6. Activate the XR Loader for Android
> *  Click Lightship (in the top menu) > XR Plug-in Management
> *  Select the Android tab > check Niantic Lightship SDK + Google ARCore

# Scene Setup
1. Create a new Unity Scene
2. Delete the Main Camera (in the hierarchy)
## AR Scene
3. Add ARSession
> *  Right Click in the hierarchy > Game Object > XR > AR Session
4. Add XR Origin
> *  Right click in the hierarchy > Game Object > XR > XR Origin (Mobile AR)
5. Add ARLocationManager component to XR Orgin

# Add a real world location
## Downloading a VPS Location
1. Download a VPS activated location from the the [Geospatial Browser](https://lightship.dev/account/geospatial-browser)
> *  Location should be near you
> *  You should be able to move 360 degrees around the real world location
> *  VPS Status : active
2. Drag ZIP-Archive into the Project (don't unzip it)
## Adding the VPS Location to the scene
3. In the ARLocationManager component click "Add AR Location" <br> <br>
<img width="654" height="78" alt="image" src="https://github.com/user-attachments/assets/81618453-a128-49bd-89a4-3ca95fe78fa2" /> <br> <img width="1250" height="600" alt="image" src="https://github.com/user-attachments/assets/09ebc8f8-5e46-40dc-9190-5a7af9100d76" />


# Occlusion and Meshing Setup
## Adding Occlusion
1. To the Main Camera under XR Orgin > Camera Offset add the ArOcclusionManager component
> *  Settings: <br> <br> <img width="664" height="165" alt="image" src="https://github.com/user-attachments/assets/9770ff39-475b-4bf3-a068-7df50683ee6c" />
## Adding Meshing
2. Create MeshManager
> *  Right click XR Orgin -> Create Empty
> *  Name the new Empty "MeshManager"
> *  Add ArMeshManager and Lightship Meshing Extension component
3. Create MeshChunk
> *  Create a new Empty
> *  Name it "MeshChunk"
> *  Add a Mesh Filter and Mesh Collider component
> *  Drag the GameObject to the Asset Window to make it a Prefab
> *  Delete the GameObject in the hierarchy
4. Assign the Prefab to Mesh Prefab (in the ArMeshManager component) <br>
<img width="671" height="186" alt="image" src="https://github.com/user-attachments/assets/8ffcf60b-5543-4b9b-a767-a47426eaab40" />

# Player and Shooting Setup
## Create a Player
1. Create Player
> *  Right click Main Camera under XR Orgin > Camera Offset -> Create Empty
> *  Name the new Empty "Player"
> *  Change Tag to "Player"
> *  Create a new Layer "Player" and assign it to the Player
> *  Adjust Physics Settings under Edit (top menu) > Project Settings > Physics > Settings: <br> <br> <img width="522" height="446" alt="image" src="https://github.com/user-attachments/assets/abdeb233-71bb-4791-b067-9684ca465294" /> <br>
> *  Add Capsule Collider. Player Input, Health (script), PlayerGun (script) and Player (script) component
> *  Adjust Capsule Collider size, so it touches the ground

Code for Health, PlayerGun and Player:
```
using System;
using UnityEngine;

[RequireComponent(typeof(Collider))]
public class Health : MonoBehaviour, IDamageable
{
    [SerializeField] private int health = 20;

    private bool _isInvulnerable;
    private int _currenthealth;

    public Action OnDeath;
    public Action<int> OnTakeDamage;


    void Start()
    {
        _currenthealth = health;
    }

    public void TakeDamage(int damage)
    {
        if (_isInvulnerable) return;

        _currenthealth -= damage;

        OnTakeDamage?.Invoke(_currenthealth);

        if (_currenthealth <= 0)
        {
            Die();
        }
    }

    public void SetInvulnerbility(bool invulnerable)
    {
        _isInvulnerable = invulnerable;
    }

    public bool GetInvulnerbility()
    {
        return _isInvulnerable;
    }

    public void ResetHealth()
    {
        _currenthealth = health;
    }

    private void Die()
    {
        OnDeath?.Invoke();
        Debug.Log(gameObject.name + " died.");
    }

    public int MaxHealth => health;
}
```
```
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerGun : MonoBehaviour
{
    [SerializeField] private Projectile projectile;

    private Camera _arCamera;
    private Vector2 _lastTouchPosition;

    private void Start()
    {
        _arCamera = Camera.main;
    }

    public void Fire(InputAction.CallbackContext context)
    {
        if (!context.started)
            return;

       Transform arLocation = GameManager.Instance.GetCurrentArLocationTransform();

        Ray ray = _arCamera.ScreenPointToRay(_lastTouchPosition);

        if (Physics.Raycast(ray, out RaycastHit hit))
        {
            Vector3 direction = (hit.point - transform.position).normalized;

            Projectile p = Instantiate(projectile, transform.position, Quaternion.identity);
            p.transform.parent = arLocation;
            p.FireProjectile(direction);
        }
        else
        {
            Projectile p = Instantiate(projectile, transform.position, Quaternion.identity);
            p.transform.parent = arLocation;
            p.FireProjectile(transform.forward);
        }
    }

    public void OnTouchPosition(InputAction.CallbackContext context)
    {
        _lastTouchPosition = context.ReadValue<Vector2>();
    }
}
```
```
using System;
using UnityEngine;

[RequireComponent (typeof(PlayerGun), typeof(Health))]
public class Player : MonoBehaviour
{
    private Health _healthComponent;
    private PlayerGun _playerGunComponent;

    void Start()
    {
        _playerGunComponent = GetComponent<PlayerGun>();
        _healthComponent = GetComponent<Health>();
        _healthComponent.OnDeath += GameManager.Instance.GameOver;

        GameManager.Instance.OnGameOver += DisablePlayerGun;
        GameManager.Instance.OnWin += DisablePlayerGun;
        GameManager.Instance.OnGameRestart += ResetPlayer;
    }

    private void DisablePlayerGun()
    {
        if (_playerGunComponent != null)
        {
            _playerGunComponent.enabled = false;
        }
    }

    private void EnablePlayerGun()
    {
        if (_playerGunComponent != null)
        {
            _playerGunComponent.enabled = true;
        }
    }

    private void ResetPlayer()
    {
        EnablePlayerGun();
        _healthComponent.ResetHealth();
    }
}
```
## Input Setup
2. Setup Player Input
> *  Add Player Input component to Player GameObject
> *  Create a new Input Action Asset
> *  Add Point Action: <br> <img width="276" height="37" alt="image" src="https://github.com/user-attachments/assets/aecf1bf4-70ef-4c55-a81c-1e800d14d991" /> <br> 
<img width="362" height="221" alt="image" src="https://github.com/user-attachments/assets/2ab167f2-7010-415d-a81f-340fd2a52dec" /> <br> <img width="362" height="186" alt="image" src="https://github.com/user-attachments/assets/bf487b89-25ec-4e00-9fdd-05cfede6e178" /> <br>
> *  Add Touch Action: <br> <img width="275" height="40" alt="image" src="https://github.com/user-attachments/assets/696ebaa4-82b1-4389-b606-3a30d630f501"  /> <br> 
<img width="363" height="201" alt="image" src="https://github.com/user-attachments/assets/0c027e5d-aedd-445e-8cbe-1446a2470aa8" /> <br> <img width="361" height="180" alt="image" src="https://github.com/user-attachments/assets/80531ca9-b44c-4cfc-8447-b9c128218cdc" /> <br>
> *  Click Save Asset
> *  Assign it in the Player Input component
> *  In the Player Input component set Behavior to "Invoke Unity Events"
> *  Setup the Events: <br> <br> <img width="662" height="836" alt="image" src="https://github.com/user-attachments/assets/18001622-9c05-4465-93cf-87846f12fe66" />
## Creating a projectile for shooting
3. Create a Player Projectile
> *  Create a new Empty
> *  Name it "PlayerProjectile"
> *  Add a Sphere Collider, Rigidbody and Projectile (script) component
> *  Set the Radius of the Sphere Collider to 0.2 <br>
> *  Projectile Settings: <br> <br> <img width="673" height="233" alt="image" src="https://github.com/user-attachments/assets/145ee59c-3546-4df3-b2cd-e040fd0ee470" />
> *  Create a new Layer "PlayerProjectile" and assign it to the Projectile
> *  Adjust Physics Settings under Edit (top menu) > Project Settings > Physics > Settings: <br> <br> <img width="522" height="446" alt="image" src="https://github.com/user-attachments/assets/abdeb233-71bb-4791-b067-9684ca465294" /> <br>
> *  Create a visual effect for the Projectile
> *  Create a Particle System Prefab and assign it to Impact VFX

Code for Projectile:
```
using UnityEngine;

[RequireComponent (typeof(Rigidbody))]
public class Projectile : MonoBehaviour
{
    [SerializeField] private float force = 50f;
    [SerializeField] private int damage = 1;

    [Header("VFX")]
    [SerializeField] private GameObject impactVfx;

    [Header("Non-Damagable Tags")]
    [SerializeField] private string[] tags;

    private Rigidbody _rb;

    public void Awake()
    {
        _rb = GetComponent<Rigidbody>();

        if (_rb == null) return;

        _rb.useGravity = false;

        Destroy(gameObject, 3f);
    }

    private void OnCollisionEnter(Collision collision)
    {
        foreach (string tag in tags)
        {
            if (tag == collision.transform.tag)
            {
                Destroy(gameObject);
                return;
            }
        }

        if (collision.transform.TryGetComponent(out IDamageable damageable))
        {
            damageable.TakeDamage(damage);
        }

        if (impactVfx != null) 
            Instantiate(
                impactVfx,
                collision.GetContact(0).point,
                Quaternion.Euler(collision.GetContact(0).normal)
            );
        Destroy(gameObject);
    }

    public void FireProjectile(float force, Vector3 direction)
    {
        _rb.AddForce (direction * force, ForceMode.Impulse);
    }

    public void FireProjectile(Vector3 direction)
    {
        _rb.AddForce(direction * force, ForceMode.Impulse);
    }
}
```
> * Drag the GameObject to the Asset Window to make it a Prefab
> * Delete the GameObject in the hierarchy
> * Assign the Projectile Prefab to the PlayerGun (script) component

# Enemy Setup
## Creating the main enemy
1. Create Enemy Orb
> *  Right click your AR Location under XR Orgin -> Create Empty
> *  Name the new Empty "EnemyOrb"
> *  Change Tag to "Enemy"
> *  Add Sphere Collider. Rigidbody, EnemyOrb (script), EnemySpawner (script) and Health (script) component
> *  Set the Radius of the Sphere Collider to 0.2
> *  Position the Enemy Orb where you want it at the AR Location
> *  Setup Empty Transform as "Hiding spots" around the AR Location
> *  Assign the "Hiding spots" to the Hiding Spots array in the EnemyOrb component <br> <br> <img width="673" height="180" alt="image" src="https://github.com/user-attachments/assets/9cf5a9ba-f555-4e76-a056-36b374f494c6" /> <br>
> *  Create visuals for the EnemyOrb
> *  Example: <br> <br> <img width="1071" height="582" alt="image" src="https://github.com/user-attachments/assets/798df438-5de6-4d91-993e-3f08beb37b81" />

Code for EnemyOrb:
```
using UnityEngine;

[RequireComponent (typeof(Rigidbody), typeof(Health), typeof(EnemySpawner))]
public class EnemyOrb : MonoBehaviour
{
    [SerializeField] private int damageToHideThreshold = 5;
    [SerializeField] private float moveSpeed = 5f;

    [SerializeField] private Transform[] hidingSpots;

    private int _damageTakenSinceLastHidden;
    bool _wasHit;

    private Rigidbody _rb;
    private Transform _currentHidingSpot;
    private Vector3 _startPos;
    private Health _healthComponent;
    private EnemySpawner _enemySpawner;

    void Start()
    {
        _rb = GetComponent<Rigidbody>();
        _healthComponent = GetComponent<Health>();
        _enemySpawner = GetComponent<EnemySpawner>();

        if (_rb == null) return;

        _rb.useGravity = false;

        _healthComponent.OnTakeDamage += HandleHit;
        _healthComponent.OnDeath += Die;

        _startPos = transform.localPosition;

        GameManager.Instance.OnGameRestart += ResetOrb;
    }

    private void OnDestroy()
    {
        _healthComponent.OnTakeDamage -= HandleHit;
        _healthComponent.OnDeath -= Die;
        GameManager.Instance.OnGameRestart -= ResetOrb;
    }

    void Update()
    {
        if (!_healthComponent.GetInvulnerbility()) return;

        if (Vector3.Distance(transform.position, _currentHidingSpot.position) < 1f)
        {
            _healthComponent.SetInvulnerbility(false);
        }
    }

    void FixedUpdate()
    {
        if (_currentHidingSpot == null) return;

        if (Vector3.Distance(_rb.position, _currentHidingSpot.position) < 0.05f)
        {
            _rb.linearVelocity = Vector3.zero;
            _rb.position = _currentHidingSpot.position;
        }
    }

    private void Die()
    {
        _enemySpawner.DestroyAllEnemies();
        
        gameObject.SetActive(false);
        GameManager.Instance.Win();
    }

    private void HandleHit(int health)
    {
        if (!_wasHit)
        {
            _wasHit = true;
            _enemySpawner.ActivateSpawner();
        }

        _damageTakenSinceLastHidden++;
        if (_damageTakenSinceLastHidden >= damageToHideThreshold)
        {
            _damageTakenSinceLastHidden = 0;
            Hide();
        }
    }

    private void Hide()
    {
        _healthComponent.SetInvulnerbility(true);
        int hidingSpotIndex = Random.Range(0, hidingSpots.Length - 1);

        _currentHidingSpot = hidingSpots[hidingSpotIndex];

        Vector3 dir = (_currentHidingSpot.position - _rb.position).normalized;
        _rb.linearVelocity = dir * moveSpeed;
    }

    private void ResetOrb()
    {
        _enemySpawner.DestroyAllEnemies();
        _enemySpawner.ResetSpawner();
        _wasHit = false;
        _damageTakenSinceLastHidden = 0;
        _healthComponent.ResetHealth();

        transform.localPosition = _startPos;
        transform.rotation = Quaternion.identity;

        gameObject.SetActive(true);
    }
}
```
## Creating enemies to protect the main enemy
2. Create Enemy Drone
> *  Create a new Empty
> *  Name it "EnemyDrone"
> *  Change Tag to "Enemy"
> *  Add a Sphere Collider, Rigidbody, Health (script) and EnemyDrone (script) component
> *  Set the Radius of the Sphere Collider to 0.4
> *  Set the Health to a lower value like 2
> *  Create visuals for the EnemyOrb
> *  Example: <br> <br> <img width="1069" height="578" alt="image" src="https://github.com/user-attachments/assets/1f97acb5-e9d4-41e0-a48b-fdc391930dac" />

Code for EnemyDrone:
```
using System;
using UnityEngine;
using Random = UnityEngine.Random;

[RequireComponent(typeof(Rigidbody), typeof(Health))]
public class EnemyDrone : MonoBehaviour
{
    [Header("References")]
    [SerializeField] private Projectile projectile;

    [Header("Orbit")]
    [SerializeField] private float orbitRadius = 2f;
    [SerializeField] private float orbitRadiusVariance = 0.5f;
    [SerializeField] private float orbitSpeed = 30f;  // degrees/sec
    [SerializeField] private float orbitSpeedVariance = 5f;
    [SerializeField] private float heightOffset = 0.2f;
    [SerializeField] private float centerFollowSharpness = 12f;

    [Header("Combat")]
    [SerializeField] private float fireRate = 2.5f;

    private Rigidbody _rb;
    private Transform _arLocation;
    private Transform _playerTransform;
    private Health _healthComponent;

    private float _angle;
    private float _radius;
    private float _height;
    private float _speed;
    private float _fireTimer;
    private Vector3 _centerSmooth;

    private bool _hasDied;

    public Action<EnemyDrone> OnDeath;

    void Awake()
    {
        _rb = GetComponent<Rigidbody>();
        _rb.useGravity = false;

        _healthComponent = GetComponent<Health>();
    }

    void Start()
    {
        _arLocation = GameManager.Instance.GetCurrentArLocationTransform();
        _playerTransform = GameManager.Instance.GetPlayerTransform();
        _centerSmooth = _playerTransform.position;

        _healthComponent.OnDeath += Die;

        _fireTimer = Random.Range(0f, fireRate);

        _height = Random.Range(0.5f, 0.5f + heightOffset);
        _angle = Random.Range(0f, Mathf.PI * 2f);
        _radius = Random.Range(orbitRadius - orbitRadiusVariance, orbitRadius + orbitRadiusVariance);

        float[] dirs = { -1f, 1f };
        float moveDir = dirs[Random.Range(0, dirs.Length -1)];
        _speed = Random.Range(orbitSpeed - orbitSpeedVariance, orbitSpeed +  orbitSpeedVariance) * moveDir;
    }

    void OnDestroy()
    {
        _healthComponent.OnDeath -= Die;
    }

    void FixedUpdate()
    {
        if (!_playerTransform) return;
        if (_hasDied) return;

        Orbit();
        FacePlayer();
    }

    void Update()
    {
        HandleShooting();
    }

    void Orbit()
    {
        _centerSmooth = Vector3.Lerp(
            _centerSmooth,
            _playerTransform.position,
            centerFollowSharpness * Time.fixedDeltaTime
            );

        _angle += _speed * Mathf.Deg2Rad * Time.fixedDeltaTime;

        Vector3 offset = new Vector3(
            Mathf.Cos(_angle),
            _height,
            Mathf.Sin(_angle)
        ) * _radius;

        Vector3 desiredPos = _centerSmooth + offset;
        Vector3 toTarget = desiredPos - _rb.position;

        _rb.AddForce(toTarget * 20f , ForceMode.Acceleration);
    }


    void FacePlayer()
    {
        Vector3 lookDir = _playerTransform.position - transform.position;

        if (lookDir.sqrMagnitude < 0.001f) return;

        Quaternion targetRot = Quaternion.LookRotation(lookDir);
        _rb.MoveRotation(Quaternion.Slerp(
            _rb.rotation,
            targetRot,
            10f * Time.fixedDeltaTime
        ));
    }

    void HandleShooting()
    {
        _fireTimer += Time.deltaTime;

        if (_fireTimer >= fireRate)
        {
            _fireTimer = 0f;
            Shoot();
        }
    }

    void Shoot()
    {
        Vector3 direction = (_playerTransform.position - transform.position).normalized;

        Projectile p = Instantiate(projectile, transform.position + Vector3.forward, Quaternion.identity);
        p.transform.parent = _arLocation;
        p.FireProjectile(direction);
    }

    public void Die()
    {
        _hasDied = true;
        _rb.useGravity = true;
        _rb.linearDamping = 0f;

        OnDeath?.Invoke(this);

        Destroy(gameObject, 3f);
    }
}
```
## Create a projectile for the enemies
3. Create an Enemy Projectile
> *  Copy the PlayerProjectile Prefab
> *  Name it EnemyProjectile
> *  Projectile Settings: <br> <br> <img width="671" height="232" alt="image" src="https://github.com/user-attachments/assets/166f0ed9-2ee5-47e9-9f74-c29fce213848" />
> *  Create a new Layer "Projectile" and assign it to the Projectile
> *  Adjust Physics Settings under Edit (top menu) > Project Settings > Physics > Settings: <br> <br> <img width="522" height="446" alt="image" src="https://github.com/user-attachments/assets/abdeb233-71bb-4791-b067-9684ca465294" /> <br>
> *  Change a visual effect to differentiate it from the player projectile
> *  No Impact VFX is needed
4. Assign the EnemyProjectile Prefab to the EnemyDrone (script) component
## Enemy Spawner Setup
5. Assign the EnemyDrone Prefab to the EnemySpawner component of the EnemyOrb
6. Adjust Spawner Settings to increase or decrease difficulty

# Game Manager
1. Create Game Manager
> *  Create a new Empty
> *  Name it "GameManager"
> *  Add GameManager (script) component to it

Code for GameManager:
```
using Niantic.Lightship.AR.LocationAR;
using System;
using UnityEngine;
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance;

    private ARLocationManager _arlocationManager;
    private Transform _playerTransform;

    public Action OnGameOver;
    public Action OnWin;
    public Action OnGameRestart;

    private void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
        }
        else
        {
            Destroy(gameObject);
        }

        _playerTransform = GameObject.FindGameObjectWithTag("Player").transform;

        if (_playerTransform == null)
        {
            Debug.LogWarning("[GameManager] PlayerTransform not found.");
        }

        _arlocationManager = FindAnyObjectByType<ARLocationManager>();

        if (_arlocationManager == null)
        {
            Debug.LogWarning("[GameManager] ARLocationManager not found.");
        }
    }

    public Transform GetCurrentArLocationTransform()
    {
        ARLocation[] arLocations = _arlocationManager.GetComponentsInChildren<ARLocation>();

        foreach (ARLocation arLocation in arLocations)
        {
            if (arLocation.isActiveAndEnabled) return arLocation.transform;
        }

        return null;
    }

    public Transform GetPlayerTransform()
    {
        return _playerTransform; 
    }

    public void GameOver()
    {
        Time.timeScale = 0f;
        OnGameOver?.Invoke();
    }

    public void Win()
    {
        Time.timeScale = 0f;
        OnWin?.Invoke();
    }

    public void Restart()
    {
        Time.timeScale = 1f;
        OnGameRestart?.Invoke();
    }
}
```

# UI
## Creating UI for Player Health
1. Create Canvas
> *  Right click in hierarchy -> UI > Canvas
> *  Name the canvas "UI"
> *  Canvas Scaler Settings: <br> <br> <img width="672" height="152" alt="image" src="https://github.com/user-attachments/assets/599422d9-7472-45fa-94b9-8688d6104496" />
> 2. Create Health Panel
> *  Right click UI GameObject -> UI > Panel
> *  Name the panel "Health"
> *  Set the color of the Image component to red
> *  Set the alpha of the Image component's color to 0
> *  Add the HealthUI (script) component
> *  Set the player's Health component as the reference in the HealthUI component

Code for HealthUI:
```
using Niantic.Protobuf.WellKnownTypes;
using System.Collections;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class HealthUI : MonoBehaviour
{
    [SerializeField] private float flashDuration = 0.3f;
    [Header("References")]
    [SerializeField] private Health health;

    private Image _damageFlash;
    private TMP_Text _healthText;

    private int _maxHealth;

    void Start()
    {
        _damageFlash = GetComponent<Image>();
        _healthText = GetComponentInChildren<TMP_Text>();
        _healthText.text = "100 %";

        _maxHealth = health.MaxHealth;
        health.OnTakeDamage += HandleTakeDamage;
        GameManager.Instance.OnGameRestart += ResetHealthText;
    }

    private void HandleTakeDamage(int health)
    {
        FlashDamage();
        SetHealthText(health);
    }

    private void FlashDamage()
    {
        StartCoroutine(LerpImageAlpha(_damageFlash, 0.6f, flashDuration));
    }

    private void SetHealthText(int health)
    {
        int healthInPercentage = 100 / _maxHealth * health;

        _healthText.text = healthInPercentage.ToString() + " %";
    }

    private void ResetHealthText()
    {
        _healthText.text = "100 %";
    }

    private IEnumerator LerpImageAlpha(Image image, float maxAlpha, float duration)
    {
        float startAlpha = image.color.a;
        float time = 0f;

        Color color = image.color;

        while (time < duration / 2)
        {
            time += Time.deltaTime;
            float t = time / duration;

            color.a = Mathf.Lerp(startAlpha, maxAlpha, t);
            image.color = color;

            yield return null;
        }

        while (time < duration)
        {
            time += Time.deltaTime;
            float t = time / duration;

            color.a = Mathf.Lerp(maxAlpha, startAlpha, t);
            image.color = color;

            yield return null;
        }

        // Ensure exact final value
        color.a = 0f;
        image.color = color;
    }
}
```
3. Create Health Display
> *  Right click Health GameObject -> UI > Text (TextMeshPro)
> *  Name it "HealthText"

## Creating UI for Game Over
4. Create Game Over Panel
> *  Right click UI GameObject -> UI > Panel
> *  Name the panel "GameOver"
> * > Design the GameOver panel how you want
5. Create Play Again button
> *  Right click Health GameObject -> UI > Button
> *  Name it "PlayAgain"
> *  Add PlayAgainButton (script) component
> *  Setup for Button: <br> <br> <img width="661" height="107" alt="image" src="https://github.com/user-attachments/assets/6f8d7f91-97a4-4e7d-b06b-04a7e5676170" />
> 6. Create Quit button
> *  Right click Health GameObject -> UI > Button
> *  Name it "Quit"
> *  Add QuitButton (script) component
> *  Setup for Button: <br> <br> <img width="661" height="108" alt="image" src="https://github.com/user-attachments/assets/774c143f-32e9-44d5-9879-bd36272a25aa" /> <br>

Code for PlayAgainButton, QuitButton:
```
using UnityEngine;

public class PlayAgainButton : MonoBehaviour
{
    public void PlayAgain()
    {
        GameManager.Instance.Restart();
    }
}
```
```
using UnityEngine;

public class QuitButton : MonoBehaviour
{
    public void QuitGame()
    {
        Application.Quit();
    }
}
```
## Creating UI for Win
7. Same setup as the Game Over panel

## Setting up the UI Manager
> 8. Create UIManager
> *  Add the UIManager (script) component to the UI GameObject
> *  Assign the GameOver and Win Panel in the UIManager component

Code for UIManager:
```
using UnityEngine;

public class UIManager : MonoBehaviour
{
    [SerializeField] private GameObject gameOverUI;
    [SerializeField] private GameObject winUI;

    private void Start()
    {
        if (gameOverUI != null)
        {
            gameOverUI.SetActive(false); 
        }

        if (winUI != null)
        {
            winUI.SetActive(false);
        }

        GameManager.Instance.OnGameOver += ShowGameOverUI;
        GameManager.Instance.OnWin += ShowWinUI;
        GameManager.Instance.OnGameRestart += HideAllUI;
    }

    private void ShowGameOverUI()
    {
        if (gameOverUI == null) return;

        gameOverUI.SetActive(true);
    }

    private void HideGameOverUI()
    {
        if (gameOverUI == null) return;

        gameOverUI.SetActive(false);
    }

    private void ShowWinUI()
    {
        if (winUI == null) return;

        winUI.SetActive(true);
    }

    private void HideWinUI()
    {
        if (winUI == null) return;

        winUI.SetActive(false);
    }

    private void HideAllUI()
    {
        if (winUI == null) return;

        winUI.SetActive(false);

        if (gameOverUI == null) return;

        gameOverUI.SetActive(false);
    }
}
```

# Build Settings

1. Create a Build Profile
> *  Click File (in the top menu) > Build Profiles > Add Build Profile
> *  Select Android
> *  Click "Add Build Profile"
2. Edit Player Settings
> *  Click Player Settings in the Build Profiles window
> *  Set the following settings:
> > * Orientation - Set to Auto Rotation
> > * Rendering - Uncheck Auto Graphics API. If Vulkan appears in the Graphics API list, remove it
> > * Identification - Set the Minimum API Level to Android 7.0 'Nougat' (API Level 24) or higher
> > * Configuration - Set the Scripting Backend to IL2CPP, then enable both ARMv7 and ARM64
3. Add scene to scene list
> *  Click Scene List in the Build Profiles window
> *  Remove all scenes (if there are any)
> *  Click "Add Open Scenes"
4. Now you are ready to Build!

# How To Play
1. Go to the location you added to the scene in the real world
2. Open the app
3. Allow GPS and Camera usage
4. Point the phone at the location
5. The Enemy Orb should spawn
6. Tap the virtual objects to fire at them
7. Once the Enemy Orb takes damage, Enemy Drones will spawn and shoot at you
8. Destroy the Enemy Orb before you die to WIN

# Video
https://github.com/user-attachments/assets/106a93ea-8cff-4275-bc49-293b6a1c8e98

<br>

_Sorry for the low fps footage, my old phone couldn't handle recording and playing the game at the same time very well. <br>_
_Also the game is not very optimized yet (no object pooling, etc.)_



















