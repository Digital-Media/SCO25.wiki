# Ingredients
Software: Unity 6000.2.10f1<br>
Hardware: Android Smartphone (compatible with Google Play Services for AR), PC/Laptop for Unity

# Project Setup
1. Create a Niantic Lightship dev account: (https://lightship.dev/signin/create-account)
2. Create a new Project: (https://lightship.dev/account/projects)
3. Create a new Unity Project:
* > Version 6000.2.10f1
* > Universal 3D
4. Install the Niantic SDK Packages:
* > Click Window (in the top menu) > Package Management > Package Manager
* > Click + > Add package from git URL [Package](https://github.com/niantic-lightship/ardk-upm.git)
5. Authenicate Niantic SDK in Unity
* > Click Lightship (in the top menu) > Settings
* > Click Get API Key or open your created Lightship project: [Projects](https://lightship.dev/account/projects)
* > Copy the API Key from your Lightship project and paste it in the API Key field <br> <br>
<img width="670" height="207" alt="image" src="https://github.com/user-attachments/assets/e351acd1-1dc0-4918-9b5d-7d947fa1f2f4" /> <br>
6. Activate the XR Loader for Android
* > Click Lightship (in the top menu) > XR Plug-in Management
* > Select the Android tab > check Niantic Lightship SDK + Google ARCore

# Scene Setup
1. Create a new Unity Scene
2. Delete the Main Camera (in the hierarchy)
3. Add ARSession
* > Right Click in the hierarchy > Game Object > XR > AR Session
4. Add XR Origin
* > Right click in the hierarchy > Game Object > XR > XR Origin (Mobile AR)
5. Add ARLocationManager component to XR Orgin

# Add a real world location
1. Download a VPS activated location from the the [Geospatial Browser](https://lightship.dev/account/geospatial-browser)
* > Location should be near you
* > You should be able to move 360 degrees around the real world location
* > VPS Status : active
2. Drag ZIP-Archive into the Project (don't unzip it)
3. In the ARLocationManager component click "Add AR Location" <br> <br>
<img width="654" height="78" alt="image" src="https://github.com/user-attachments/assets/81618453-a128-49bd-89a4-3ca95fe78fa2" /> <br>

# Occlusion and Meshing Setup
1. To the Main Camera under XR Orgin > Camera Offset add the ArOcclusionManager component
* > Settings: <br> <br> <img width="664" height="165" alt="image" src="https://github.com/user-attachments/assets/9770ff39-475b-4bf3-a068-7df50683ee6c" />
2. Create MeshManager
* > Right click XR Orgin -> Create Empty
* > Name the new Empty "MeshManager"
* > Add ArMeshManager and Lightship Meshing Extension component
3. Create MeshChunk
* > Create a new Empty
* > Name it MeshChunk
* > Add a Mesh Filter and Mesh Collider component
* > Drag the GameObject to the Asset Window to make it a Prefab
4. Assign the Prefab to Mesh Prefab (in the ArMeshManager component) <br>
<img width="671" height="186" alt="image" src="https://github.com/user-attachments/assets/8ffcf60b-5543-4b9b-a767-a47426eaab40" />

# Player and Shooting Setup
1. Create Player
* > Right click Main Camera under XR Orgin > Camera Offset -> Create Empty
* > Name the new Empty "Player"
* > Add Capsule Collider. Player Input, Health (script), PlayerGun (script) and Player (script) component
* > Adjust Capsule Collider size, so it touches the ground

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
2. Setup Player Input
* > Add Player Input component to Player GameObject
* > Create a new Input Action Asset
* > Add Point Action: <br> <img width="276" height="37" alt="image" src="https://github.com/user-attachments/assets/aecf1bf4-70ef-4c55-a81c-1e800d14d991" /> <br> 
<img width="362" height="221" alt="image" src="https://github.com/user-attachments/assets/2ab167f2-7010-415d-a81f-340fd2a52dec" /> <br> <img width="362" height="186" alt="image" src="https://github.com/user-attachments/assets/bf487b89-25ec-4e00-9fdd-05cfede6e178" /> <br>
* > Add Touch Action: <br> <img width="275" height="40" alt="image" src="https://github.com/user-attachments/assets/696ebaa4-82b1-4389-b606-3a30d630f501"  /> <br> 
<img width="363" height="201" alt="image" src="https://github.com/user-attachments/assets/0c027e5d-aedd-445e-8cbe-1446a2470aa8" /> <br> <img width="361" height="180" alt="image" src="https://github.com/user-attachments/assets/80531ca9-b44c-4cfc-8447-b9c128218cdc" /> <br>
* > Click Save Asset
* > Assign it in the Player Input component
* > In the Player Input component set Behavior to "Invoke Unity Events"
* > Setup the Events: <br> <br> <img width="662" height="836" alt="image" src="https://github.com/user-attachments/assets/18001622-9c05-4465-93cf-87846f12fe66" />
3. Create a Projectile
* > Create a new Empty
* > Name it PlayerProjectile
* > Add a Sphere Collider, Rigidbody and Projectile (script) component
* > Set the Radius of the Sphere Collider to 0.2 <br>
* > Projectile Settings: <br> <br> <img width="673" height="233" alt="image" src="https://github.com/user-attachments/assets/145ee59c-3546-4df3-b2cd-e040fd0ee470" />
* > Create a visual effect for the Projectile
* > Create a Particle System Prefab and assign it to Impact VFX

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

        if (impactVfx != null) Instantiate(impactVfx, collision.GetContact(0).point, Quaternion.Euler(collision.GetContact(0).normal));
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
* > Drag the GameObject to the Asset Window to make it a Prefab
* > Assign the Projectile Prefab to the PlayerGun (script) component














