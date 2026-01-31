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

## Quest 3 Room Scan
1. When wearing the headset go to `Settings > Environment Setup > Space Setup`
2. Create a new room and follow the instructions. While scanning the room make sure to scan it very thoroughly, you can keep scanning event after the Quest tells you the scan is finished. 
3. This process can be repeated after game has been created if you feel like the environment is too basic.

# Unity Project Setup
This section will guide you through setting up your Unity project

## Download Unity
1. Download the **Unity Hub** from https://unity.com/de/download
2. In the Hub go to `Installs` and download a new editor (e.g. `6000.3.4f1`)
3. Then go to `Projects` and create a new Unity project using the `Universal 3D template`. 

## Install Required SDKs
1. From Unity Asset Store install:
	- [Meta MR Utility Kit | Integration | Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/meta-mr-utility-kit-272450)
	- [Meta XR Interaction ​SDK | Integration | Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-265014)
2. Go to `Edit > Project Settings > XR Plug-in Management` and install it.
3. When installed, select either `OpenXR` as plug-In provider.
4. Enable the `Meta XR feature group`. 
5. Then go to `Edit > Project Settings > XR Plug-in Management > Project Validation` and fix at least the critical errors that appear there.

## Install Packages
1. Open `Window > Package Management > Package Manager`
2. Select the "+" icon at the top left and then `Install package from git URL`.
3. Install:
	- https://github.com/adammyhre/Unity-Utils.git
	- https://github.com/KyleBanks/scene-ref-attribute.git
4. Make sure the `AI Navigation` package from the `Unity Registry` is installed and up-to-date.

# Unity VR Scene Setup
Create a new scene for the mini game. Everything will be done in here!
Delete the `Main Camera` from the scene hierarchy.

Go to `Meta XR Tools > Building Blocks` and add the following Building Blocks:
- `Camera Rig`
- `Passthrough`
- `Real Hands`
- `Effect Mesh`
- `Occlusion`

<img width="357" height="191" alt="image" src="https://github.com/user-attachments/assets/d495a2c8-da19-4569-acc0-fe74703c4fa0" />

## Passthrough Setup
1. Select the `Camera Rig` and go to the `OVRManager` in the Inspector.
2. Under `Quest Features > General`, select the option `Required` for `Passthrough Support`.
3. Under `Insight Passthrough & Guardian Boundary`, you should enable the option `Enable Passthrough`.
4. Select the Passthrough block and in Inspector, go to the `OVRPassthroughLayer` script.
5. Make sure that the option Placement is set to `Underlay`.

## Effect Mesh Setup
Setting up the `Effect Mesh` with a transparent material, enabling collisions and including all `Labels`.
### Create Transparent Material
1. In the `Project` window, right click, press `Create > Material`.
2. Call it `FullyTransparent`.
3. Select it, go to the inspector and at the top, at the shader dropdown select `Universal Render Pipeline > Unlit`
4. Set `Surface Type` to `Transparent`
5. For the color of the `Base Map` turn the `Alpha` to `0`

### Setup Effect Mesh
1. Select `Effect Mesh` in your scene.
2. In the inspector go to `Effect Mesh`, assign the `FullyTransparent` material to `Mesh Material`
3. Enable  `Colliders`
4. Disable `Cast Shadows`
5. Under `Labels` select `Everthing`

# Implementation
This section details the actual game logic implementation.
## NavMeshBaker
1. In the toolbar select `GameObject > Create Empty` and call it `NavMeshBaker`.
2. In the Inspector press `Add Component` search for `NavMesh Surface` and add it.
3. Go to `Agent Type > Open Agent Settings`.
4. Add a new agent to the list, call it `Enemy` and adjust the following settings:
	- `Radius`: `0.05`
	- `Height`: `0.1`
	- `Step Height`: `0.08`
	- `Max Slope`: `60`
	- `Drop Height`: `10`
5. Go back to the `NavMeshBaker` object.
6. At the top, select `Layer > Add Layer... ` and add `NavMesh` to index `6`
7. In the Inspector, go to `NavMeshSurface` and set the following settings:
	- `Agent Type`: `Enemy`
	- Enable `Generate Links`
	- Set `Object Collection > Include Layers` to `NavMesh`
	- Enable `Advanced > Build Height Mesh`
8. Next press `Add Component` again, enter `NavMeshBaker` and select `New Script > Create and Add`.
9. Open `NavMeshBaker.cs` and add the following:

```csharp
using System.Collections;  
using Meta.XR.MRUtilityKit;  
using Unity.AI.Navigation;  
using UnityEngine;  
using KBCore.Refs;
  
[RequireComponent(typeof(NavMeshSurface))]  
public class NavMeshBaker : ValidatedMonoBehaviour  
{  
	[SerializeField, Self] private NavMeshSurface _surface;
	// Set this to the layer index for the NavMesh  
    [SerializeField] private int _navMeshLayerIndex = 6; 
    
    private NavMeshSurface _surface;
    
    private void Start()  
    {        
        MRUK.Instance.RegisterRoomCreatedCallback(OnRoomCreated);  
    }  
    public void OnRoomCreated(MRUKRoom room)  
    {        
	    StartCoroutine(BakeNavMesh(room));  
    }    
    
    private IEnumerator BakeNavMesh(MRUKRoom room)  
    {        
	    // Wait for 1 second to ensure all objects are initialized
	    yield return new WaitForSeconds(3f);   
  
        foreach (MRUKAnchor anchor in room.Anchors)  
        {            
			anchor.transform.GetChild(0).gameObject.layer = 
				_navMeshLayerIndex;  
        }
                
		_surface.BuildNavMesh();  
    }
}
```

## Enemies
We will create an enemy prefab, script and spawner.
### Download and setup Model
You can use any model and animation here, but I chose the following:
1. Go to [Mixamo](https://www.mixamo.com/#/).
2. In the `Character` selector choose `Doozy`.
3. If prompted select `USE THIS CHARACTER`.
4. Go to the `Animation` tab and search for `floating`.
5. Select the `Floating` animation and press `Download`.
6. Use `FBX for Unity(.fbx)`, `Without Skin`, `30` Frames per second and `none` for Keyframe reduction.
7. Import the downloaded file into Unity.
8. In Unity select the imported file and go to the Inspector.
9. In the `Rig` section: Set `Animation Type` to `Humanoid`, `Avatar Definition` to `Create From This Model`.
10. In the `Animation` section: Go to `Clips` and select the right one (mine was the second one and called "mixamo.com"). Check in the preview if its the right animation.
11. Rename it to `Floating` and enable `Loop Time`.
12. Press `Apply` at the bottom.
13. In the `Materials` section: Press `Extract Textures`.
14. Create a new material in your project and call it `EnemyHumanoid`. 
15. For the shader, at the top of the Inspector, select `EnvironmentDepth > OcclusionLit`.
16. Assign the extracted diffuse texture (`Ch19_1001_Diffuse`) to the `Albedo (RGB)` texture.
17. Back in the model file under `Materials`: Assign the newly created `EnemyHumanoid ` to `Ch19_Body`.

### Create Prefab

1.  Right click into empty space in your `Hierarchy` window and select `GameObject > 3D Object > Capsule`, call the new object `Enemy`.
2. Select the created object and go to the Inspector.
3. Via the `Add Component` button add: `Capsule Colldier` and change the following settings:
	- `Center > Y`: `0.05`
	- `Radius`: `0.05`
	- `Height`: `0.1`
4. Also add the `Rigidbody` component:
	- Disable `Use Gravity`.
	- Enable everything under `Constraints > Freeze Position` and `Freeze Rotation`
5. Add `Nav Mesh Agent`:
	- `Agent Type`: `Enemy`
	- `Speed`: `0.1`
	- `Radius`: `0.05`
	- `Height`: `0.1`
6. Now add a new Script and call it `Enemy`.
7. Open `Enemy.cs` and add the following:

```csharp
using UnityEngine;  
  
public class Enemy : MonoBehaviour  
{  
    public int damage = 5;  
    public int health = 20;  
    public int coinsOnDeath = 10;  
}
```

8. Drag the enemy model inside the `Enemy` object.
9. Scale it to `0.07` on all axes and set the `Position > Y` to `-0.0114`.
10. In your `Project` window select `Create > Animation > Animation Controller` and call it `EnemyAnimationController`.
11. Open it and drag in the `Floating` animation which you can find when expanding the imported model. (This should automatically make the animation the `Default State`).
12. Assign the `EnemyAnimationController` to the `Animator` script to `Controller` of the imported model that within the `Enemy` object in the scene.
13. Disable `Apply Root Motion`.
14. Now drag the `Enemy` object into the `Project` window to create a prefab from it and delete the object in the scene.

<img width="832" height="815" alt="image" src="https://github.com/user-attachments/assets/4f6478de-b2a6-4a0a-a035-71b7883339e4" />
<img width="495" height="200" alt="image" src="https://github.com/user-attachments/assets/ab717867-e2e3-4ac4-b0e5-fb47a533d9e3" />

### Enemy Spawner
1. In the toolbar select `GameObject > Create Empty` and call it `EnemySpawner`.
2. In the Inspector press `Add Component`, enter `EnemySpawner` and select `New Script > Create and Add`.
3. Open `EnemySpawner.cs` and add the following:

```csharp
using System.Collections;  
using Meta.XR.MRUtilityKit;  
using UnityEngine;  
using UnityEngine.AI;  
  
public class EnemySpawner : MonoBehaviour  
{  
    [Header("References")]  
    [SerializeField] private NavMeshAgent _enemyPrefab;  
    [SerializeField] private Transform _containerTransform;  
    [SerializeField] private bool _shouldSpawn = true;  
  
    [Header("Difficulty Progression")]  
    [Tooltip("Time in seconds between difficulty increases.")]  
    [SerializeField] private float _difficultyStepInterval = 10f;  
  
    [Header("Spawn Rate Settings")]  
    [SerializeField] private float _initialSpawnRate = 1f;  
    [SerializeField] private float _maxSpawnRate = 20f;  
    [SerializeField] private float _spawnRateIncrease = 2f;  
  
    [Header("Enemy Stat Settings")]  
    [SerializeField] private int _initialHealth = 20;  
    [SerializeField] private int _healthIncrease = 10;  
    [SerializeField] private int _initialDamage = 5;  
    [SerializeField] private int _damageIncrease = 2;  
  
    [Header("Spawn Range")]  
    [SerializeField] private float _minDistanceFromBase = 1.8f;  
  
    private Vector3 _basePosition = Vector3.zero;  
    private float _currentMinDist;  
    private float _currentMaxDist;  
    private float _currentSpawnRate;  
    private int _currentHealth;  
    private int _currentDamage;  
  
    private Coroutine _spawnCoroutine;  
    private Coroutine _difficultyCoroutine;  
  
    private void OnEnable()  
    {        
	    GameManager.Instance.OnGameStateChanged += OnGameStateChanged;  
    }  
    
    private void OnDisable()  
    {        
	    if (GameManager.HasInstance)  
            GameManager.Instance.OnGameStateChanged -= OnGameStateChanged;  
    } 
     
    private void OnGameStateChanged(GameState gameState)  
    {        
	    if (gameState == GameState.Playing)  
        {            
	        _basePosition = GameManager.Instance.BasePosition;  
            CalculateMinMaxDistanceFromBase();  
            ResetDifficulty();  
  
            if (_spawnCoroutine != null) StopCoroutine(_spawnCoroutine);  
            _spawnCoroutine = StartCoroutine(SpawnRoutine());  
  
			if (_difficultyCoroutine != null)
				StopCoroutine(_difficultyCoroutine);  
            _difficultyCoroutine = StartCoroutine(DifficultyRoutine());  
        }        
        else  
        {  
            StopAllCoroutines();  
        }    
	}
	  
    private void ResetDifficulty()  
    {        
	    _currentSpawnRate = _initialSpawnRate;  
        _currentHealth = _initialHealth;  
        _currentDamage = _initialDamage;  
    }  
    
    private void CalculateMinMaxDistanceFromBase()  
    {        
	    MRUKRoom room = MRUK.Instance.GetCurrentRoom();  
        if (!room) return;  
  
        Bounds roomBounds = room.GetRoomBounds();  
        float roomRadius = Mathf.Max(roomBounds.extents.x, 
	        roomBounds.extents.z);  
  
        _currentMinDist = Mathf.Min(_minDistanceFromBase, 
	        roomRadius * 1.5f);  
        _currentMaxDist = roomRadius * 2f;  
  
        if (_currentMaxDist <= _currentMinDist)  
        {            
	        _currentMaxDist = _currentMinDist + 1.0f;  
        }    
	}
	  
    private IEnumerator SpawnRoutine()  
    {        
	    yield return new WaitForSeconds(1f);  
  
        while (_shouldSpawn)  
        {             
            SpawnEnemy();  
            yield return new WaitForSeconds(1f / _currentSpawnRate);  
        }    
	}
	  
    private IEnumerator DifficultyRoutine()  
    {        
	    while (_shouldSpawn)  
        {            
	        yield return new WaitForSeconds(_difficultyStepInterval);  
            IncreaseDifficulty();  
        }    
	}
	  
    private void IncreaseDifficulty()  
    {        
	    _currentSpawnRate = Mathf.Min(_maxSpawnRate, 
		    _currentSpawnRate + _spawnRateIncrease);  
  
        _currentHealth += _healthIncrease;  
        _currentDamage += _damageIncrease;  
    }  
    
    private void SpawnEnemy()  
    {        
	    if (!_shouldSpawn) return;  
        int agentTypeID = _enemyPrefab.agentTypeID;  
  
        if (RandomPointOnNavMesh(_basePosition, _currentMinDist,
	        _currentMaxDist, agentTypeID, out Vector3 position))  
        {            
	        NavMeshAgent agent = Instantiate(_enemyPrefab, position, 
		        Quaternion.identity, _containerTransform);  
            agent.SetDestination(_basePosition);  
  
            if (agent.TryGetComponent(out Enemy enemy))  
            {   
				enemy.health = _currentHealth;  
                enemy.damage = _currentDamage;  
            }        
		}    
	}    
	
	public static bool RandomPointOnNavMesh(Vector3 center, 
		float minDistance, float maxDistance, 
		int agentTypeID, out Vector3 result)  
    {        
	    NavMeshQueryFilter filter = new ()  
        {            
	        agentTypeID = agentTypeID,  
            areaMask = NavMesh.AllAreas  
        };  
  
        for (int i = 0; i < 30; i++)  
        {            
	        Vector3 randomPoint = center + Random.onUnitSphere * 
		        Random.Range(minDistance, maxDistance);  
            if (NavMesh.SamplePosition(randomPoint, out NavMeshHit hit, 
	            2.0f, filter))  
            {                
	            result = hit.position;  
                return true;  
            }   
		}  
        result = Vector3.zero;  
        return false;  
    }
```

4. In the Inspector under `EnemySpawner` assign: The enemy prefab and for the `Container Transform` assign `[BuildingBlock] Occlusion` from the scene.

## Game Manager
1. In the toolbar select `GameObject > Create Empty` and call it `GameManager`.
2. In the Inspector press `Add Component`, enter `GameManager` and select `New Script > Create and Add`.
3. Open `GameManager.cs` and add the following:
```csharp
using System;  
using UnityEngine;  
using UnityUtils;  
  
public enum GameState  
{  
    PlaceBase,  
    Playing,  
    GameOver  
}  
  
public class GameManager : Singleton<GameManager>  
{  
    public event Action<GameState> OnGameStateChanged;  
  
    public GameState CurrentGameState  
    {  
        get => _currentGameState;  
        private set  
        {  
            if (_currentGameState != value)  
            {                
	            _currentGameState = value;  
                OnGameStateChanged?.Invoke(_currentGameState);  
            }            
        }    
	}  
    private GameState _currentGameState = GameState.PlaceBase;  
  
    public Vector3 BasePosition { get; private set; } = Vector3.zero;  
  
    public int CoinsCollected { get; private set; } = 0;  
  
    [SerializeField] private int _startingCoins = 100;  
  
    protected override void Awake()  
    {        
	    base.Awake();  
        CoinsCollected = _startingCoins;  
    }    
    
    public void BasePlaced(Base baseObj)  
    {        
	    BasePosition = baseObj.transform.position;  
        baseObj.OnBaseHealthDepleted += OnBaseHealthDepleted;  
        CurrentGameState = GameState.Playing;  
    }  
    
    private void OnBaseHealthDepleted()  
    {        
	    CurrentGameState = GameState.GameOver;  
    }  
    
    public void AddCoins(int amount)  
    {        
	    if (amount <= 0) return;  
        CoinsCollected += amount;  
    }   
    
	public bool SpendCoins(int amount)  
    {        
	    if (amount <= 0) return true;  
        if (CoinsCollected >= amount)  
        {            
	        CoinsCollected -= amount;  
            return true;  
        }        
        return false;  
    }
}
```
## Base
For the base we need a model, create a prefab, script and placement script.
### Create prefab
1. Download [Low poly Castle | Fab](https://www.fab.com/listings/e64d9533-c977-4ee5-83df-759ff81c36c0) as `.fbx`.
2. Import into unity.
3. In the scene, create `3D Object > Cube`, call it `Base`.
4. Set `Scale` to `0.25` for all axes.
5. In the Inspector press `Add Component`, enter `Base` and select `New Script > Create and Add`.
6. Open `Base.cs` and add the following:

```csharp
using System;  
using UnityEngine;  
  
[RequireComponent(typeof(Collider))]  
public class Base : MonoBehaviour  
{  
    public event Action OnBaseHealthDepleted;  
	[SerializeField] private int _maxHealth = 1000;  
    private int _currentHealth;  
    
    private void Start()  
    {        
	    _currentHealth = _maxHealth;  
    }  
    
    private void OnCollisionEnter(Collision other)  
    {        
	    if (other.gameObject.TryGetComponent(out Enemy enemy))  
        {            
	        TakeDamage(enemy.damage);  
            GameManager.Instance.AddCoins(enemy.coinsOnDeath);  
            Destroy(other.gameObject);  
        }    
	}
	  
    private void TakeDamage(int damage)  
    {        
	    _currentHealth -= damage;  
        if (_currentHealth <= 0)  
        {            
	        OnBaseHealthDepleted?.Invoke();  
        }    
	}
}
```

7. Drag the `CastleRuins` model into the `Base` object so it becomes a child.
8. Set `Position > X`: `0.231` and `Y`: `-0.461`.
9. Set the `Scale` to `0.07` for all axes.
10. In the model, delete the surrounding planes, rocks, flowers and plants.
11. Drag the `Base` object into the `Project` window to create a prefab and delete the scene version of it.
12. If you want the castle to also be occluded you need to create a custom material for all the objects with the `OcclusionLit` shader.

<img width="873" height="755" alt="image" src="https://github.com/user-attachments/assets/37080c9c-7bee-4a5e-8287-9f5e1f2e5961" />

### Placement
1. In the toolbar select `GameObject > Create Empty` and call it `ManualBasePlacement`.
2. In the Inspector press `Add Component`, enter `ManualBasePlacement` and select `New Script > Create and Add`.
3. Open `ManualBasePlacement.cs` and add the following:

```csharp
using UnityEngine;  
using Meta.XR.MRUtilityKit;  
using UnityUtils;
  
public class ManualBasePlacement : MonoBehaviour  
{  
    [SerializeField] private Base _basePrefab;  
    [SerializeField] private GameObject _ghostPrefab;  
    [SerializeField] private LayerMask _placementLayers;  
    [SerializeField] private OVRHand _rightHand;  
    [SerializeField] private float _maxReachDistance = 2f;  
    [SerializeField] private float _baseHeightOffset = 0.125f;  
  
    private GameObject _activeGhost;  
    private bool _wasPinching;  
    private bool _hasPlaced;  
  
    private void Start()  
    {        
	    if (_ghostPrefab)  
        {            
	        _activeGhost = Instantiate(_ghostPrefab);  
            foreach (Collider c in 
				_activeGhost.GetComponentsInChildren<Collider>()) 
				{
					c.enabled = false;  
				}
	            _activeGhost.SetActive(false);  
        }    
	}  
	
    private void Update()  
    {        
	    if (_hasPlaced || !_rightHand || !_rightHand.IsTracked)   
        {  
            if (_activeGhost) _activeGhost.SetActive(false);  
            return;  
        }
          
        Vector3 rayOrigin = _rightHand.PointerPose.position + 
	        (Vector3.up * 0.05f);  
        if (Physics.Raycast(rayOrigin, Vector3.down, out RaycastHit hit, 
	        _maxReachDistance, _placementLayers))  
        {            
	        MRUKAnchor anchor = 
		        hit.collider.GetComponentInParent<MRUKAnchor>();  
  
            if (anchor && anchor.Label == MRUKAnchor.SceneLabels.FLOOR)  
            {                
	            ShowGhost(hit.point);  
  
                bool isPinching = 
	            _rightHand.GetFingerIsPinching(OVRHand.HandFinger.Index);  
                if (isPinching && !_wasPinching)  
                {                    
	                PlaceBase(hit.point);  
                }                
                _wasPinching = isPinching;  
            }            
            else  
            {  
                if (_activeGhost) _activeGhost.SetActive(false);  
			}        
		}        
		else  
        {  
            if (_activeGhost) _activeGhost.SetActive(false);  
        }    
	}
	  
    private void ShowGhost(Vector3 position)  
    {        
	    if (_activeGhost)  
        {            
	        _activeGhost.SetActive(true);  
            _activeGhost.transform.position = 
	            position.Add(y: _baseHeightOffset);  
            _activeGhost.transform.rotation = Quaternion.identity;  
        }    
	}  
    
    private void PlaceBase(Vector3 position)  
    {        
    
	    Base spawnedBase = Instantiate(_basePrefab, 
		    position.Add(y: _baseHeightOffset), Quaternion.identity);  
        _hasPlaced = true;  
        if (_activeGhost) Destroy(_activeGhost);  
        enabled = false;  
        GameManager.Instance.BasePlaced(spawnedBase);  
    }
}
```

4. Back in the Inspector, assign the `Base` prefab to `Base Prefab` and `Ghost Prefab`.
5. Select `NavMesh` for `Placement Layers`.
6. For the `Right Hand` select the circle on the right of the field and pick `OVRRightHandDataSource`.

## Tower
The towers also need a prefab, model, script and placement logic.
### Create Prefab
1. Download [archer tower | Fab](https://www.fab.com/listings/cfad0135-4152-4879-93f9-9f21a7c6ad85) as `.fbx`.
2. Import into unity.
3. In the scene, create `3D Object > Cube`, call it `Tower`.
4. Go to the Inspector and under `Box Collider` change the following settings:
	- `Center > Y`: `0.125`
	- `Size`: `X` and `Z` to `0.1` and `Y` to `0.25`
5. Press `Add Component`, enter `Tower` and select `New Script > Create and Add`.
6. Open `Tower.cs` and add the following:

```csharp
using UnityEngine;  
  
public class Tower : MonoBehaviour  
{  
    public int cost = 100;  
  
    [SerializeField] private Rigidbody _projectilePrefab;  
    [SerializeField] private float _range = 1f;  
    [SerializeField] private float _fireRate = 1f;  
    [SerializeField] private int _damage = 10;  
    [SerializeField] private float _projectileSpeed = 10f;  
    [SerializeField] private Transform _firePoint;  
    [SerializeField] private LayerMask _enemyLayer;  
  
    private Collider[] _hitColliders = new Collider[10];  
  
    private void Start()  
    {        
	    InvokeRepeating(nameof(FireAtEnemies), 0f, 1f / _fireRate);  
    }  
    
    private void FireAtEnemies()  
    {        
	    int size = Physics.OverlapSphereNonAlloc(transform.position, 
		    _range, _hitColliders, _enemyLayer);  
  
        for (int i = 0; i < size; i++)  
        {            
	        if (_hitColliders[i].TryGetComponent(out Enemy enemy))  
            {                
	            if (Physics.Raycast(_firePoint.position,  
                        (enemy.transform.position + Vector3.up * 0.05f - 
						_firePoint.position).normalized,  
                        out RaycastHit hitInfo, _range, 
						~LayerMask.GetMask("Tower")))  
                {                    
	                if (hitInfo.collider != 
		                enemy.GetComponent<Collider>())  
                    {                        
	                    continue;  
                    }   
                                 }  
                ShootProjectileAt(enemy);  
                break;  
            }        
		}    
	}
	  
    private void ShootProjectileAt(Enemy enemy)  
    {        
	    if (_projectilePrefab && _firePoint)  
        {            
	        Rigidbody projectileInstance = Instantiate(_projectilePrefab, 
		        _firePoint.position, Quaternion.identity);  
            Vector3 direction = (enemy.transform.position + 
	            Vector3.up * 0.05f - _firePoint.position).normalized;  
            projectileInstance.linearVelocity = direction * 
	            _projectileSpeed;  
            if (projectileInstance
	            .TryGetComponent(out Projectile projectile))  
            {                
	            projectile.damage = _damage;  
            }   
		 }
	 }
 }
```

7. Duplicate your `EnemyHumnoid` material and call it `Tower`.
8. Remove the texture and change the color to `#7B7B7B`
9. Drag the `tower` model into the `Tower` object so it becomes a child.
10. Set `Scale` to `2` for all axes and rotate it `-90` on `X` if necessary (It was for me).
11. Right click on the `Tower` object and select `Create Empty` and call it `Fire Point`.
12. Set its `Position > Y` to `0.22`.
13. Select the `Tower` object go to the Inspector.
14. Assign the `Fire Point` object to the `Fire Point` field.
15. At the top, select `Layer > Add Layer... ` and add `Enemy`
16. Assign this layer for the `Enemy Layer` field for the `Tower` script.
17. Drag the `Tower` object into the `Project` window to create a prefab and delete the scene version of it.

<img width="600" height="808" alt="image" src="https://github.com/user-attachments/assets/6e0fbd9c-4f4a-4caf-8cfb-f7ebf7bd0f1f" />

### Placement
1. In the toolbar select `GameObject > Create Empty` and call it `TowerPlacement`.
2. In the Inspector press `Add Component`, enter `TowerPlacement` and select `New Script > Create and Add`.
3. Open `TowerPlacement.cs` and add the following:

```csharp
using UnityEngine;  
  
public class TowerPlacement : MonoBehaviour  
{  
    [SerializeField] private Tower _towerPrefab;  
    [SerializeField] private float _detectionRadius = 0.15f;   
    [SerializeField] private LayerMask _placementLayer;  
    [SerializeField] private OVRHand _rightHand;  
  
    private bool _wasPinching = false;  
  
    private void Update()  
    {        
		if (GameManager.Instance.CoinsCollected < _towerPrefab.cost) 
			return;  
        if (!_rightHand || !_rightHand.IsTracked) return;  
  
		bool isPinching = 
			_rightHand.GetFingerIsPinching(OVRHand.HandFinger.Index);  
  
        if (isPinching && !_wasPinching)  
        {            
	        TryPlaceObject();  
        }  
        _wasPinching = isPinching;  
    }  
    
    private void TryPlaceObject()  
    {        
	    Vector3 pinchPosition = _rightHand.PointerPose ? 
		    _rightHand.PointerPose.position : 
			_rightHand.transform.position;  
        Vector3 rayStart = pinchPosition + Vector3.up * 0.1f;  
        float maxDist = 0.1f + _detectionRadius;  
  
        if (Physics.Raycast(rayStart, Vector3.down, out RaycastHit hit, 
	        maxDist, _placementLayer))  
        {            
	        SpawnObject(hit.point, hit.normal);  
        }        
        else  
        {  
            Collider[] colliders = Physics.OverlapSphere(pinchPosition, 
	            _detectionRadius, _placementLayer);  
            if (colliders.Length > 0)  
            {                
	            Vector3 closestPoint = 
		            colliders[0].ClosestPoint(pinchPosition);  
                SpawnObject(closestPoint, Vector3.up);  
            }        
		}    
	}
	  
    private void SpawnObject(Vector3 position, Vector3 normal)  
    {        
	    Tower obj = Instantiate(_towerPrefab, position, 
		    Quaternion.identity);  
        obj.transform.up = normal;  
        GameManager.Instance.SpendCoins(obj.cost); 
    }
}
```

4. Back in the Inspector, assign the `Tower` prefab to `Tower Prefab`.
5. Select `NavMesh` for `Placement Layers`.
6. For the `Right Hand` select the circle on the right of the field and pick `OVRRightHandDataSource`.
### Projectile
1. In the scene, create `3D Object > Sphere`, call it `Projectile`.
2. Go to the Inspector and under `Sphere Collider` change the following settings:
	- `Include Layers`: `Enemy`
	- `Exclude Layers`: `Tower`
3. Press `Add Component`, add a `Rigidbody` and change the following settings:
	- Disable `Use Gravity`.
	- Set `Collision Detection` to `Continuous Dynamic`.
	- `Include Layers`: `Enemy`
	- `Exclude Layers`: `Tower`
4. Press `Add Component` again, enter `Projectile` and select `New Script > Create and Add`.
5. Open `Projectile.cs` and add the following:

```csharp
using UnityEngine;  
  
public class Projectile : MonoBehaviour  
{  
    [HideInInspector] public int damage = 10;  
    
    private void OnCollisionEnter(Collision other)  
    {        
	    if (other.gameObject.TryGetComponent(out Enemy enemy))  
        {            
	        enemy.health -= damage;  
            if (enemy.health <= 0)  
			{                
				GameManager.Instance.AddCoins(enemy.coinsOnDeath);  
                Destroy(enemy.gameObject);  
            }            
        }        
        Destroy(gameObject);  
    }
}
```

6. Drag the `Projectile` object into the `Project` window to create a prefab and delete the scene version of it.
7. Go to the `Tower` prefab and assign the new `Projectile` prefab to its corresponding field.

# Demo
If you have followed all the steps you should be able to play it!
When it starts, you must first place your Base somewhere on the floor. Simply pinch your thumb and index finger on your right hand.
Think about the surroundings, if they are beneficial to tower placement or maybe even a detriment. Once the base is placed the enemies will start spawning. You need to place your first tower by again pinching with your right hand near the place you want the tower to be. One tower costs 100 coins. Killing enemies will earn you more coins.
The enemies will increase in difficulty and more will come over time.

Also try different rooms!


https://github.com/user-attachments/assets/3f6d2bab-28f5-4b96-82ca-eae4118f328f


