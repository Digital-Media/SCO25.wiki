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
2. Right click XR Orgin -> Create Empty
3. Name the new Empty "MeshManager"
4. Add ArMeshManager and Lightship Meshing Extension component
5. Create a new Empty and name it MeshChunk
6. Add a Mesh Filter and Mesh Collider component
7. Drag the GameObject to the Asset Window to make it a Prefab
8. Assign the Prefab to Mesh Prefab (in the ArMeshManager component) <br>
<img width="671" height="186" alt="image" src="https://github.com/user-attachments/assets/8ffcf60b-5543-4b9b-a767-a47426eaab40" />

# Player and Shooting Setup
1. Right click Main Camera under XR Orgin > Camera Offset -> Create Empty
2. Name the new Empty "Player"
3. Add Capsule Collider, Health, PlayerGun and Player component
4. Adjust Capsule Collider size, so it touches the ground

`using System;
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
`







