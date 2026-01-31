# How to become a wizard (fast) in VR

## Setup in Unity
- Create an empty 3D URP scene with Unity Hub (use Unity Version 6000.2.XXXX or higher
- Install following packages to run it on Meta Quest
* > [Meta XR Core SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169)
* > [Meta XR Interaction SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-264559)
* > [Meta XR Interaction SDK OVR Integration](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-ovr-integration-265014)
* > You need to become a Meta Developer to access developer features. Follow these [instructions](https://developers.meta.com/horizon/documentation/unity/ts-mqdh/)

### Create VR Playable Character with Handtracking
To create the player within a few clicks we use the Meta XR Tools!
<img width="537" height="753" alt="metamenu" src="https://github.com/user-attachments/assets/6c5d8753-1b1d-4acd-8621-e1d1989629c1" />


Click onto the Building Blocks section which opens a new window where you search for the Camera Rig and Hand Tracking.
Simply drag the Camera Rig into the Hierarchy and then drag the Hand Tracking Building block directly on the Camera Rig.


<img width="975" height="762" alt="camerarig" src="https://github.com/user-attachments/assets/138a53a6-106b-46cb-8689-a193f431b815" />


If you hit play you should see your hands as a virtual representation:
<img width="1846" height="898" alt="hands" src="https://github.com/user-attachments/assets/f913c8bd-2691-4a90-b023-26cba01ea54b" />

## Game Design Core Idea
You are a wizard and and in front of you enemies are spawning infinitely in front of you. They can shoot at you and of course the wizard has to defend himself. So the wizard has 2 options. The first is to spawn temporary walls to block the enemies of getting closer and protect you from incoming projectiles and the second option is a shield which you can create out of thin air that can reflect projectiles to kill enemies with their own weapon.

### The wall
<img width="1895" height="1001" alt="walls" src="https://github.com/user-attachments/assets/2a9bb7bb-4590-42e4-b385-215b0740552a" />

Walls can be spawned by moving either the left or right hand up. After moving it 10 cm an indicator shows up and moving even further creates the wall and scales based on how far up you move your hand.

Below you find the Wall Script on how the wall behaves, allowing to add custom destroy effects, spawn and destroy sound.
For the wall itself I used a simple 3D cube, added a transparent material and this script.

```
public class Wall : MonoBehaviour
{
    [Header("Wall Properties")]
    [SerializeField] private float lifetime = 5f;
    [SerializeField] private bool isIndestructible = false;
    
    [Header("Visual Effects")]
    [SerializeField] private GameObject destroyEffectPrefab;
    [SerializeField] private bool fadeOut = true;
    [SerializeField] private float fadeStartTime = 1f; // Start fading X seconds before destruction
    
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
        meshRenderer = GetComponent<MeshRenderer>();
        
        // Create material instance to avoid modifying the shared material
        if (meshRenderer != null && meshRenderer.material != null)
        {
            materialInstance = new Material(meshRenderer.material);
            meshRenderer.material = materialInstance;
            
            if (materialInstance.HasProperty("_Color"))
            {
                originalColor = materialInstance.color;
            }
        }

        // Setup audio
        audioSource = GetComponent<AudioSource>();
        if (audioSource == null)
        {
            audioSource = gameObject.AddComponent<AudioSource>();
            audioSource.spatialBlend = 1f;
            audioSource.playOnAwake = false;
        }

        if (spawnSound != null && audioSource != null)
        {
            audioSource.PlayOneShot(spawnSound);
        }
    }

    public void Initialize(float wallLifetime)
    {
        lifetime = wallLifetime;
        initialized = true;
        timer = 0f;
    }

    private void Update()
    {
        if (!initialized) return;
        if (isIndestructible) return;

        timer += Time.deltaTime;

        // Handle fade out
        if (fadeOut && materialInstance != null && materialInstance.HasProperty("_Color"))
        {
            float timeUntilDestruction = lifetime - timer;
            
            if (timeUntilDestruction <= fadeStartTime)
            {
                float fadeProgress = 1f - (timeUntilDestruction / fadeStartTime);
                Color fadedColor = originalColor;
                fadedColor.a = Mathf.Lerp(originalColor.a, 0f, fadeProgress);
                materialInstance.color = fadedColor;
            }
        }

        // Destroy after lifetime
        if (timer >= lifetime)
        {
            DestroyWall();
        }
    }

    public void DestroyWall()
    {
        // Play destroy sound
        if (destroySound != null && audioSource != null)
        {
            audioSource.PlayOneShot(destroySound);
        }

        // Spawn destroy effect
        if (destroyEffectPrefab != null)
        {
            Instantiate(destroyEffectPrefab, transform.position, Quaternion.identity);
        }

        Destroy(gameObject, destroySound != null ? destroySound.length : 0f);
    }

    // Optional: Allow walls to be destroyed by damage
    public void TakeDamage(float damage)
    {
        if (!isIndestructible)
        {
            DestroyWall();
        }
    }
}
```

### The Reflecting Shield


