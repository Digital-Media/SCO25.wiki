
https://github.com/user-attachments/assets/75175554-2028-4789-91f0-d4b268c5ba58

# Ingredients
**Software:** WebAR, Adobe Photoshop (Version with Generative Fill) <br>
**Hardware:** Smartphone, Laptop/PC, printed art (+ digital version)


# Project

### 1. Find Assets (3D Frame + Artwork)
1. Download a 3D picture frame model (glTF): <br>
Sketchfab model: https://sketchfab.com/3d-models/picture-frame-399097c01e8f4da88499e63f2dc59b65 <br>
Export/download it as .gltf (or .glb if available).
2. Download an artwork image, e.g.
“Las Meninas – Diego Velázquez” (or any artwork you like).

<hr>

### 2. Prepare the Picture Frame (Blender + Compression)

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/d8ff4144-45d1-4ff1-98cf-27b2cc2baadf"/> <p align= "center">Blender</p></td>
    <td><img src="https://github.com/user-attachments/assets/4b0aef48-0e09-48d5-b14a-f8fff12bb31f" /> <p align= "center">Export</p></td>
    <td><img src="https://github.com/user-attachments/assets/5b70389a-cdc4-4864-9121-1a6e448175ef" /> <p align= "center">gltf.report</p></td>
  </tr>
</table>

1. Open the frame model in Blender. <br> Remove everything you don’t need (unused meshes, extra objects, lights, cameras, etc.). <br> Export the cleaned model as glTF 2.0 (.glb or .gltf).
2. Open the exported model in gltf.report (https://gltf.report). <br> Change resize in the script: [1024, 1024] → resize: [521, 521]
<br> Export again with Draco compression enabled.

Result: a lighter, WebAR-friendly 3D frame model. 

<hr>

### 3. Prepare the Artwork (Photoshop: extend + split into depth layers)
#### 3.1 Extend the background (Generative Expand)
<table>
  <tr>
    <td> <img src="https://github.com/user-attachments/assets/96243777-dcc0-4458-90af-83c8ae3c26c9" />
<p align= "center">Crop Tool</p></td>
    <td> <img src="https://github.com/user-attachments/assets/7f3ca00c-061e-4357-8d03-a6a6af97c66a" />
 <p align= "center">Generative Expand</p></td>
    <td> <img src="https://github.com/user-attachments/assets/2f399962-a2ac-4527-a3f3-4a67b9f6d49f" />
 <p align= "center"> Merge Layers</p></td>
  </tr>
</table>

1. Open the artwork in Photoshop. <br> Use the 'Crop Tool' to extend the canvas (make the frame area larger). 
2. Apply 'Generative Expand' and pick a variation that fits best.
3. Merge the generated layer(s) with the background (recommended workflow):
* Duplicate the layer first and hide the duplicate as a backup
* Then merge with Cmd + E (Mac) / Ctrl + E (Windows)

#### 3.2 Separate Foreground Elements into individual Layers (for depth)
<table>
  <tr>
    <td> <img src="https://github.com/user-attachments/assets/486d1870-ac92-4a29-950c-e38f89976a1c" /> <p align= "center"> Magnetic Lasso</p></td>
    <td> <img src="https://github.com/user-attachments/assets/0b1c8d30-222c-48ca-9ee4-d996c4782a9b" />
 <p align= "center">Paths</p></td>
    <td>  <img src="https://github.com/user-attachments/assets/832ffcf6-1d12-4eef-b7fa-b660e44a22e5" /> <p align= "center"> Cut and Paste the Object</p></td>
  </tr>
</table>

**For each object/element:**
1. Select the object using Magnetic Lasso (or any selection tool you prefer).
2. Convert the selection into a Path:
  * Go to Paths, click "Make Work Path from Selection"
  * Rename the Work Path (important: otherwise you’ll overwrite it and can’t create multiple saved paths)
3. Cut and paste the object into its own layer:
  * Cmd + X (cut), Cmd + Shift + V (paste in place)
4. Recreate the missing background:
  * Load the selection again from the saved Path as a Selection
  * Select the background layer
  * Use "Generative Fill" to fill the empty area behind the object
  * Merge the generated fill layer back into the background (Cmd + E) to keep the background clean

➡ Repeat this for all relevant objects

**Final Layer Check (important):**
<table>
  <tr>
    <td> <img src="https://github.com/user-attachments/assets/567baecf-7d9a-480e-b1d5-de6d428b8abd"/><p align= "center">Multiple Object Layers </p></td>
    <td>  <img src="https://github.com/user-attachments/assets/185d002c-4fa0-4d62-8017-cc35df1e72f7" />
<p align= "center">Image Resolution</p></td>
    <td><img src="https://github.com/user-attachments/assets/d3da10f7-018d-47dd-ad14-fd70da86ff38" /><p align= "center">Export</p>
 </td>
  </tr>
</table>
 
You should end up with:
  * multiple object layers (each object isolated)
  * 1 background layer

Toggle visibility on/off to verify that everything aligns and no holes remain
Delete any unused/temporary layers.

<br>

**Optional Export Optimization:**
  * Set image resolution for screens to 72 dpi (Image → Image Size)
  * Adjust width/height if needed

**Export Layers as Separate Files:**
  * File → Export → Layers to Files… <br>
 ⟹ This will export each visible layer as an individual image into a folder.

<hr>

### 4. Implementation in WebAR (trigger + frame + layered depth)
<table>
  <tr>
    <td> <img src="https://github.com/user-attachments/assets/738331f5-f8f4-4d14-bad9-9b3a8d63112e" /> <p align= "center">Trigger Image</p></td>
    <td> <img src="https://github.com/user-attachments/assets/220e8d33-605a-433c-bf29-9ac8a6f73210" /><p align= "center">Frame Postion</p></td>
    <td> <img src="https://github.com/user-attachments/assets/452a11f7-84ef-4386-b170-f5fff4245389" />
 <p align= "center">Layer Depth</p></td>
  </tr>
</table>
 
1. Open your WebAR editor and create a new project (no template).
2. Set the original artwork image as the trigger image.
3. Import the 3D picture frame (your optimized Draco glTF).
4. Position the frame so that it sits in front of the trigger image:
  * Scale it large enough & leave a bit more distance between trigger plane and frame
  * Place the background image layer directly on the trigger image and scale it to fit.
5. Place each exported object layer and “build depth”:
  * Foreground objects closer to the camera & background objects farther back <br> This creates visible layering/parallax in AR.
6. Click 'Save' and 'Publish', then show the project via View QR.

<hr>

### 5. Test & Refine:
  * Open the artwork digitally (or print it)
  * Scan the QR code with your phone & point the camera at the image

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/58c80413-d986-483c-b028-209d30c9f31e" width="320" ></td>
    <td><img src="https://github.com/user-attachments/assets/9bf70c42-243d-4903-a9f1-4caa244a8c33" width="320" ></td>
  </tr>
</table>
 

## **_The painting comes to life_** ✨
